#!/usr/bin/env python3
"""USB-Tray : liste les stockages USB dans la barre de menu et les retire sans risque."""
import os, shutil, subprocess, sys, threading, time
from pathlib import Path
import gi
gi.require_version("Gtk", "3.0")
gi.require_version("AyatanaAppIndicator3", "0.1")
from gi.repository import Gtk, Gio, GLib, AyatanaAppIndicator3 as Indicator

UD = "org.freedesktop.UDisks2"
DRIVE, BLOCK, FS = UD + ".Drive", UD + ".Block", UD + ".Filesystem"
CRYPT, SWAP = UD + ".Encrypted", UD + ".Swapspace"
SYSTEM_MOUNTS = {"/", "/boot", "/boot/efi", "/home", "/usr", "/var"}

HOME_CONF = Path(os.environ.get("XDG_CONFIG_HOME") or Path.home() / ".config")
# ce fichier personnel masque le démarrage automatique installé dans /etc/xdg
NOAUTO = HOME_CONF / "autostart/usb-tray.desktop"

def set_autostart(on):
    if on:
        NOAUTO.unlink(missing_ok=True)
    else:
        NOAUTO.parent.mkdir(parents=True, exist_ok=True)
        NOAUTO.write_text("[Desktop Entry]\nType=Application\nName=USB-Tray\nHidden=true\n")

def text(raw):
    return bytes(raw).rstrip(b"\0").decode(errors="replace")

def size(n):
    for unit in ("o", "Ko", "Mo", "Go"):
        if n < 1000:
            return f"{n:.0f} {unit}"
        n /= 1000
    return f"{n:.1f} To"

def usb_drives(objects):
    """{chemin: infos} des stockages USB présents. Les disques réseau n'ont pas de bus USB."""
    found = {}
    for path, ifaces in objects.items():
        d = ifaces.get(DRIVE)
        if not d or d.get("ConnectionBus") != "usb" or not d.get("Size") or not d.get("MediaAvailable", True):
            continue
        name = f"{d.get('Vendor', '')} {d.get('Model', '')}".strip() or "Périphérique USB"
        found[path] = {"name": f"{name} ({size(d['Size'])})", "mounts": [], "labels": [],
                       "filesystems": [], "unmounted": [], "locks": [], "system": False,
                       "poweroff": d.get("CanPowerOff", False), "eject": d.get("Ejectable", False),
                       "sibling": d.get("SiblingId", ""),
                       # identifie la même clé même si le système la redétecte
                       "id": (d.get("Serial", ""), name, d["Size"])}
    for path, ifaces in objects.items():
        block = ifaces.get(BLOCK)
        if not block:
            continue
        drive, clear = block.get("Drive"), block.get("CryptoBackingDevice", "/")
        if clear != "/" and clear in objects:  # volume chiffré déverrouillé
            drive = objects[clear][BLOCK].get("Drive")
        info = found.get(drive)
        if not info:
            continue
        if SWAP in ifaces and ifaces[SWAP].get("Active"):
            info["system"] = True
        if CRYPT in ifaces and ifaces[CRYPT].get("CleartextDevice", "/") != "/":
            info["locks"].append(path)
        mounts = [text(m) for m in ifaces.get(FS, {}).get("MountPoints", [])]
        if mounts:
            info["filesystems"].append(path)
            info["mounts"] += mounts
            info["labels"].append(block.get("IdLabel") or mounts[0].rsplit("/", 1)[-1])
            info["system"] |= bool(SYSTEM_MOUNTS & set(mounts))
        elif FS in ifaces:
            info["unmounted"].append(path)
    return found

def call(path, iface, method, signature="(a{sv})", args=({},)):
    bus = Gio.bus_get_sync(Gio.BusType.SYSTEM, None)
    return bus.call_sync(UD, path, iface, method, GLib.Variant(signature, args), None,
                         Gio.DBusCallFlags.ALLOW_INTERACTIVE_AUTHORIZATION, GLib.MAXINT, None)

def managed_objects():
    return call("/org/freedesktop/UDisks2", "org.freedesktop.DBus.ObjectManager",
                "GetManagedObjects", "()", ()).unpack()[0]

def remove_safely(path):
    """Démonte (sans jamais forcer), verrouille puis coupe le périphérique."""
    drives = usb_drives(managed_objects())
    info = drives[path]
    # un lecteur à plusieurs logements partage la même alimentation
    group = [i for p, i in drives.items() if p == path or (info["sibling"] and i["sibling"] == info["sibling"])]
    if any(i["system"] for i in group):
        raise RuntimeError("ce disque est utilisé par le système")
    for i in group:
        for fs in i["filesystems"]:
            call(fs, FS, "Unmount")
        for crypt in i["locks"]:
            call(crypt, CRYPT, "Lock")
    if info["poweroff"]:
        call(path, DRIVE, "PowerOff")
    elif info["eject"]:
        call(path, DRIVE, "Eject")

class App(Gtk.Application):
    def __init__(self):
        super().__init__(application_id="local.usbtray")
        self.drives, self.ind, self.busy, self.safe, self.timer = {}, None, set(), set(), 0
        self.win = None
        self.gone, self.known, self.quiet = {}, set(), 0

    def do_activate(self):
        if self.ind:  # relancée depuis les applications : icône cachée ou non
            return self.configure()
        self.hold()
        self.ind = Indicator.Indicator.new("usb-tray", "usb-tray-symbolic", Indicator.IndicatorCategory.HARDWARE)
        self.bus = Gio.bus_get_sync(Gio.BusType.SYSTEM, None)
        self.bus.signal_subscribe(UD, None, None, None, None, Gio.DBusSignalFlags.NONE, self.changed)
        self.drives = usb_drives(managed_objects())  # déjà branchés : pas de notification
        self.draw()
        if "--background" not in sys.argv:
            self.configure()

    def changed(self, *_):
        if not self.timer:  # un branchement émet une rafale de signaux
            self.timer = GLib.timeout_add(700, self.update)

    def update(self):
        if self.timer:
            GLib.source_remove(self.timer)
            self.timer = 0
        new = usb_drives(managed_objects())
        now = time.monotonic()
        for path in self.drives.keys() - new.keys():  # aucune notification au débranchement
            self.gone[self.drives[path]["id"]] = now
        for path in new.keys() - self.drives.keys():
            ident = new[path]["id"]
            # une clé redétectée pendant un retrait n'est pas une nouvelle clé
            again = now - self.gone.get(ident, -99) < 5 or (ident in self.known and now < self.quiet)
            if not again:
                self.notify("Périphérique USB connecté", new[path]["name"])
        self.drives = new
        self.safe &= new.keys()
        self.draw()
        return False

    def configure(self, *_):
        if self.win:
            return self.win.present()
        self.win = Gtk.ApplicationWindow(application=self, title="Configuration — USB-Tray",
                                         resizable=False, icon_name="usb-tray")
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=8, margin=16)
        self.win.add(box)
        def check(label, active, changed):
            button = Gtk.CheckButton(label=label)
            button.set_active(active)
            button.connect("toggled", lambda w: changed(w.get_active()))
            box.add(button)
        check("Lancer au démarrage du PC", not NOAUTO.exists(), set_autostart)
        remove = Gtk.Button(label="Désinstaller l’application", margin_top=12)
        remove.connect("clicked", lambda *_: self.uninstall())
        box.add(remove)
        box.add(Gtk.Label(label="© 2026 Philippe LEVEQUE — Licence MIT\nCréé avec l’aide de Claude AI",
                          justify=Gtk.Justification.CENTER, margin_top=12))
        self.win.connect("destroy", lambda *_: setattr(self, "win", None))
        self.win.show_all()

    def message(self, text, question=False):
        dialog = Gtk.MessageDialog(transient_for=self.win, modal=True, text=text,
                                   message_type=Gtk.MessageType.QUESTION if question else Gtk.MessageType.INFO,
                                   buttons=Gtk.ButtonsType.OK_CANCEL if question else Gtk.ButtonsType.OK)
        answer = dialog.run()
        dialog.destroy()
        return answer == Gtk.ResponseType.OK

    def uninstall(self):
        if self.busy:
            return self.message("Une déconnexion est en cours : attendez la fin.")
        if not self.message("Désinstaller USB-Tray ?\n\nLe mot de passe administrateur sera demandé. "
                            "Vos clés et leurs fichiers ne sont pas modifiés.", True):
            return
        self.win.set_sensitive(False)
        def work():
            try:
                code = subprocess.run(["pkexec", "/usr/bin/apt-get", "purge", "-y", "usb-tray"],
                                      capture_output=True).returncode
            except OSError:
                code = 1
            GLib.idle_add(done, code)
        def done(code):
            if code != 0:
                if self.win:
                    self.win.set_sensitive(True)
                self.message("Désinstallation annulée ou échouée : rien n’a été supprimé.")
                return False
            NOAUTO.unlink(missing_ok=True)
            shutil.rmtree(HOME_CONF / "usb-tray", ignore_errors=True)
            self.message("USB-Tray est désinstallé.")
            self.quit()
            return False
        threading.Thread(target=work, daemon=True).start()

    def open(self, path):
        def launch(mount):
            Gio.AppInfo.launch_default_for_uri(GLib.filename_to_uri(mount), None)
        info = self.drives.get(path)
        if not info:
            return
        try:
            mounts = info["mounts"] or [call(fs, FS, "Mount").unpack()[0] for fs in info["unmounted"]]
            self.safe.discard(path)
            for mount in mounts:
                launch(mount)
        except GLib.Error as error:
            self.notify("Ouverture impossible", str(error))

    def notify(self, title, body):
        try:
            Gio.bus_get_sync(Gio.BusType.SESSION, None).call(
                "org.freedesktop.Notifications", "/org/freedesktop/Notifications",
                "org.freedesktop.Notifications", "Notify",
                GLib.Variant("(susssasa{sv}i)", ("USB-Tray", 0, "usb-tray", title, body, [], {}, -1)),
                None, Gio.DBusCallFlags.NONE, -1, None, None)
        except GLib.Error:
            pass

    def item(self, menu, label, icon=None, action=None, submenu=None):
        entry = Gtk.ImageMenuItem(label=label) if icon else Gtk.MenuItem(label=label)
        if icon:
            entry.set_image(Gtk.Image.new_from_icon_name(icon, Gtk.IconSize.MENU))
            entry.set_always_show_image(True)
        if submenu:
            entry.set_submenu(submenu)
        elif action:
            entry.connect("activate", action)
        else:
            entry.set_sensitive(False)
        menu.append(entry)

    def draw(self):
        menu = Gtk.Menu()
        if not self.drives:
            self.item(menu, "Aucun périphérique USB")
        for path, info in sorted(self.drives.items(), key=lambda p: p[1]["name"]):
            title = (", ".join(info["labels"]) + " — " if info["labels"] else "") + info["name"]
            sub = Gtk.Menu()
            usable = path not in self.busy and bool(info["mounts"] or info["unmounted"])
            self.item(sub, "Ouvrir", "folder", (lambda _, p=path: self.open(p)) if usable else None)
            if path in self.busy:
                self.item(sub, "Déconnexion en cours, ne débranchez pas…")
            elif path in self.safe:
                self.item(sub, "Vous pouvez débrancher")
            else:
                self.item(sub, "Déconnecter", "usb-tray-eject",
                          None if info["system"] else lambda _, p=path: self.remove(p))
            self.item(menu, title, "usb-tray", submenu=sub)
        menu.append(Gtk.SeparatorMenuItem())
        self.item(menu, "Configuration", "preferences-system", self.configure)
        self.item(menu, "Quitter", "application-exit", lambda _: self.quit())
        menu.show_all()
        self.ind.set_menu(menu)
        # sans clé branchée, pas d'icône dans la barre de menu
        self.ind.set_status(Indicator.IndicatorStatus.ACTIVE if self.drives
                            else Indicator.IndicatorStatus.PASSIVE)
        self.ind.set_icon_full("usb-tray-actif" if self.drives else "usb-tray-symbolic", "USB-Tray")

    def remove(self, path):
        if path in self.busy:
            return
        self.busy.add(path)
        self.known = {d["id"] for d in self.drives.values()}
        self.quiet = float("inf")
        name = self.drives[path]["name"]
        self.draw()
        def work():
            try:
                remove_safely(path)
                error = None
            except (GLib.Error, RuntimeError, KeyError) as e:
                error = str(e)
            GLib.idle_add(done, error)
        def done(error):
            self.busy.discard(path)
            self.quiet = time.monotonic() + 10
            if error:
                busy = "busy" in error.lower()
                self.notify("Ne débranchez pas", f"{name} : " + (
                    "des fichiers sont encore ouverts. Fermez-les puis réessayez." if busy else error))
            else:
                self.safe.add(path)
                self.notify("Vous pouvez débrancher", name)
            self.update()
            return False
        threading.Thread(target=work, daemon=True).start()

if __name__ == "__main__":
    GLib.set_prgname("usb-tray")
    App().run()
