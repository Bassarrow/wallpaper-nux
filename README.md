# Wallpaper-Nux

**Animated wallpapers for Linux — video, Steam Workshop scenes and web wallpapers, with a focus on performance.**

[English](#english) · [Français](#français)

> **Version 1.5 | GNOME / Wayland | Bazzite**
>
> Wallpaper-Nux was previously called Bazzite Motion. Version 1.5 still uses the executable `bazzite-motion`, the menu entry **Bazzite Motion**, and the existing configuration directories. The project name has changed; these commands have not.

## English

### Features

- Native GTK4 desktop interface; no Electron application running in the background.
- Import local video files or supported direct HTTP(S) video URLs.
- Discover Steam Workshop items from Wallpaper Engine, including secondary Steam libraries.
- Optional synchronization of Steam subscriptions and missing downloads through the local Steam client.
- Video playback through Hanabi, scene rendering through linux-wallpaperengine, and HTML/CSS/JavaScript rendering through WebKitGTK.
- Five performance profiles, including Minimum (10 FPS).
- On-demand previews, optional local video optimization, and a gaming pause that stops the active renderer.

### Compatibility

| Environment | Support |
| --- | --- |
| Bazzite GNOME / Wayland | Main target; tested on a GNOME 51.2 NVIDIA setup |
| AMD Radeon / Intel graphics | Intended to work with the standard Mesa stack; not yet validated on physical AMD/Intel hardware |
| NVIDIA | Tested on Bazzite GNOME with an NVIDIA driver and Distrobox integration |
| Other GNOME distributions | Experimental; dependencies and extension versions may differ |
| KDE Plasma, Gaming Mode / Gamescope | Not supported by this GNOME integration |

The correct Bazzite GNOME image should already be installed for your GPU. Consult the [Bazzite image list](https://docs.bazzite.gg/General/FAQ/) if unsure. No GPU driver replacement is required by Wallpaper-Nux.

**Steam Workshop:** the account must own Wallpaper Engine and have its Steam files installed for scene rendering. Wallpaper-Nux is independent of Valve and Wallpaper Engine and does not provide their proprietary assets.

### 1. Get the files

Download the repository or release ZIP from GitHub, extract it, and open a terminal in the folder containing `install.sh`. Alternatively, copy the HTTPS clone URL from GitHub and replace the placeholder below:

```bash
git clone "https://github.com/Bassarrow/wallpaper-nux" wallpaper-nux
cd wallpaper-nux
```

If the downloaded project contains a nested `Bazzite-Motion` directory, enter that directory instead.

### 2. Check the host system

Run the following on the **host**, as your normal user, in the GNOME desktop session:

```bash
gnome-shell --version
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
rpm-ostree status
lspci | grep -Ei 'VGA|3D|Display'
```

Check the basic tools and optional components:

```bash
for cmd in gjs python3 gsettings gnome-extensions git; do
    command -v "$cmd" || echo "Missing: $cmd"
done

gjs -c 'imports.gi.versions.Gtk = "4.0"; print(imports.gi.Gtk.get_major_version())'
gjs -c 'imports.gi.versions.WebKit = "6.0"; print(imports.gi.WebKit.get_major_version())'

gst-inspect-1.0 gtk4paintablesink
gst-inspect-1.0 avdec_h264

command -v ffmpeg
command -v node
command -v npm
command -v wmctrl
```

- GTK4/GJS/Python and GNOME tools are required for the application.
- WebKitGTK 6.0 and optionally `wmctrl` are needed for the native Web rendering and XWayland window hiding.
- Hanabi needs usable GStreamer codecs and the GTK4 sink.
- FFmpeg is optional for generating optimized videos; Original mode needs no conversion.
- Node.js/npm are optional for account synchronization, and may also be required by the Hanabi installer.

On Bazzite, install **only missing host packages**. The following are Fedora package examples, not mandatory steps:

```bash
# Example: GTK4 video sink is missing
sudo rpm-ostree install --idempotent gstreamer1-plugin-gtk4

# Example: WebKitGTK or the X11 window tool is missing
sudo rpm-ostree install --idempotent webkitgtk6.0 wmctrl

# Example: Hanabi build tools / optional Steam bridge are missing
sudo rpm-ostree install --idempotent git make meson ninja-build nodejs nodejs-npm
```

Check the proposed transaction before confirming. Reboot after successful host package layering, then repeat the checks. Do not run `dnf install` on the atomic Bazzite host. See [Bazzite package layering](https://docs.bazzite.gg/Installing_and_Managing_Software/rpm-ostree/).

### 3. Install Wallpaper-Nux

From the repository folder:

```bash
bash install.sh
```

This installs the interface, launcher and desktop entry into your home directory. It does not install all third-party renderers automatically.

Start the application:

```bash
~/.local/bin/bazzite-motion
```

You can also open **Bazzite Motion** from the GNOME application menu. To run directly from the source directory without installing:

```bash
bash run.sh
```

### 4. Install the video engine (Hanabi)

Skip this step if Hanabi already works.

```bash
bash install-hanabi.sh
```

Confirm with `o` when prompted. The script downloads the appropriate Hanabi branch and runs its installation procedure. GNOME 51 uses a community fork in this version, not an official upstream compatibility guarantee.

Log out of GNOME and log back in after installing the extension. Then verify:

```bash
gnome-extensions info hanabi-extension@jeffshee.github.io
gst-inspect-1.0 gtk4paintablesink
gst-inspect-1.0 avdec_h264
```

If the extension exists but its settings schema is missing, inspect the installed schema directory:

```bash
EXT="$HOME/.local/share/gnome-shell/extensions/hanabi-extension@jeffshee.github.io"
find "$EXT" -maxdepth 3 -name '*.gschema.xml' -print
```

If XML schema files are actually present in `$EXT/schemas`, compile them:

```bash
glib-compile-schemas "$EXT/schemas"
```

If the directory or XML files do not exist, the extension installation is incomplete. Consult the [Hanabi project](https://github.com/jeffshee/gnome-ext-hanabi) or [GNOME 51 community fork](https://github.com/SkySlider/gnome-ext-hanabi), rather than generating an unrelated schema.

### 5. Install the scene engine (Steam scenes)

Skip this step if your existing `wwe` engine works.

The provided script downloads the open-source Wayland Wallpaper Engine project:

```bash
bash install-scene.sh
```

On a conventional Fedora system, you may choose to run its upstream installer. On atomic Bazzite, using a rootless Fedora Distrobox for the build avoids layering many compiler and graphics development packages onto the host.

#### 5.1. Bazzite: prepare a rootless Distrobox

When `install-scene.sh` asks whether to run the upstream installer, answer `N` to keep only the downloaded source.

Check existing containers:

```bash
distrobox list
```

Create **one** container. The example uses Fedora 45, matching the tested Bazzite generation. Adjust the image version to match your installed host release. Do not recreate an existing working container.

**AMD Radeon / Intel (Mesa):**

```bash
distrobox create --name motion-renderer --image registry.fedoraproject.org/fedora:45
```

**NVIDIA:**

```bash
distrobox create --name motion-renderer --image registry.fedoraproject.org/fedora:45 --nvidia
```

Distrobox normally integrates AMD/Intel Mesa drivers without the NVIDIA flag. See [GPU acceleration in Distrobox](https://distrobox.it/compatibility/#gpu-acceleration-support). Use the correct GPU procedure for your system, especially on hybrid-GPU laptops.

#### 5.2. Build the renderer inside the container

```bash
distrobox enter motion-renderer
```

The following commands are **inside the container**, not on the Bazzite host. Install the build dependencies required by the upstream renderer. This example reflects a Fedora 45 build; package names or requirements may change. Review the current upstream dependency helper if a package is unavailable.

```bash
cd "${XDG_DATA_HOME:-$HOME/.local/share}/bazzite-motion-renderer-source"

# Check the upstream dependency list, when available
bash -c 'source scripts/deps.sh; deps_missing runtime; deps_missing build'

# Install build dependencies only in the container
if [ -f /run/.containerenv ] || [ -f /.dockerenv ]; then
    sudo dnf install git make cmake gcc-c++ pkgconf-pkg-config patch curl unzip \
        dbus-devel ffmpeg-free-devel fftw-devel freeglut-devel freetype-devel \
        glew-devel glfw-devel glm-devel libXcursor-devel libXi-devel \
        libXinerama-devel libxkbcommon-devel libXrandr-devel libXxf86vm-devel \
        lz4-devel mesa-libEGL-devel mesa-libGL-devel mpv mpv-devel \
        pulseaudio-libs-devel SDL2-devel wayland-devel wayland-protocols-devel gmp-devel
else
    echo "Not inside a container. Do not run DNF on Bazzite."
fi
```

If compilation reports `gmpxx.h: No such file or directory`, install `gmp-devel` in the container before rebuilding.

```bash
bash scripts/build-engine.sh
ls -lh "$HOME/.local/opt/linux-wallpaperengine/linux-wallpaperengine"
exit
```

The renderer build can take considerable time and disk space. Do not continue with host integration if the binary is missing or compilation failed. The complete upstream build and its dependencies are outside Wallpaper-Nux; later revisions may require additional steps.

#### 5.3. Integrate the renderer with the host GNOME session

Run these commands **back on the host** after a successful new container build. Skip this whole section if your existing service and extension already work.

```bash
SRC="${XDG_DATA_HOME:-$HOME/.local/share}/bazzite-motion-renderer-source"
UUID="wayland-wallpaperengine@bhuwanjoshi-01.github.io"
CONF="${XDG_CONFIG_HOME:-$HOME/.config}"
DATA="${XDG_DATA_HOME:-$HOME/.local/share}"
DBX="$(command -v distrobox)"

mkdir -p "$HOME/.local/bin" "$DATA/gnome-shell/extensions/$UUID"
mkdir -p "$CONF/systemd/user/wwe.service.d"

install -m 755 "$SRC/bin/wwe" "$HOME/.local/bin/wwe"
cp -a "$SRC/extension/$UUID/." "$DATA/gnome-shell/extensions/$UUID/"
install -m 644 "$SRC/systemd/wwe.service" "$CONF/systemd/user/wwe.service"

cat > "$CONF/systemd/user/wwe.service.d/distrobox.conf" <<SERVICE
[Service]
ExecStart=
ExecStart=$DBX enter --name motion-renderer --no-tty -- %h/.local/bin/wwe run
ExecStopPost=-$DBX stop --yes motion-renderer
TimeoutStopSec=45
SERVICE

systemctl --user daemon-reload
systemctl --user disable --now wwe.service
```

This keeps the compiler/runtime dependencies in the container and the GNOME extension and service on the host. It does not alter graphics driver packages on the host.

Log out and back into GNOME once. Verify the setup:

```bash
ls -lh ~/.local/opt/linux-wallpaperengine/linux-wallpaperengine
gnome-extensions info wayland-wallpaperengine@bhuwanjoshi-01.github.io
~/.local/bin/wwe doctor
systemctl --user status wwe.service --no-pager
```

A host doctor check may report missing host mpv even if mpv is installed inside the renderer container. Check the container's runtime separately if necessary:

```bash
distrobox enter --name motion-renderer --no-tty -- "$HOME/.local/bin/wwe" doctor
```

Optional GPU check for AMD/Intel (and for Mesa-based rendering in general):

```bash
ls -l /dev/dri
distrobox enter --name motion-renderer --no-tty -- bash -lc 'ls -l /dev/dri; if command -v glxinfo >/dev/null; then glxinfo -B; fi'
```

If `glxinfo` is available, check the OpenGL renderer name. A software renderer such as llvmpipe indicates that the hardware acceleration path needs investigation. NVIDIA users may additionally check `nvidia-smi` on the host. Do not install NVIDIA drivers on an AMD-only system.

An inactive service before selecting a wallpaper is normal. If GNOME reports an incompatible or missing extension after reconnecting, resolve that issue before applying scenes. Do not blindly disable GNOME version checks.

### 6. Enable the Web engine

First ensure that the scene engine's GNOME extension and `wwe.service` exist. On the host, from the Wallpaper-Nux repository:

```bash
bash install-webkit.sh
```

The script verifies WebKitGTK 6.0 and adds a user-systemd override. It preserves the original scene command, including the supported Distrobox launch above. Local HTML projects use native WebKit; scene projects continue using the original renderer.

For systems with XWayland available, the bundled renderer selects X11 for WebKit to avoid the focus-related freezing observed on the tested NVIDIA system. This is not a NVIDIA-only setting. AMD/Intel can use the same path.

If a particular AMD/Intel system needs native Wayland instead, you can explicitly select it (optional troubleshooting, not the default):

```bash
CONF="${XDG_CONFIG_HOME:-$HOME/.config}"
mkdir -p "$CONF/systemd/user/wwe.service.d"
printf '[Service]\nEnvironment=MOTION_WEB_BACKEND=wayland\n' > "$CONF/systemd/user/wwe.service.d/zz-wallpaper-nux-web-backend.conf"
systemctl --user daemon-reload
systemctl --user restart wwe.service
```

To return to automatic backend selection:

```bash
rm -f "${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user/wwe.service.d/zz-wallpaper-nux-web-backend.conf"
systemctl --user daemon-reload
systemctl --user restart wwe.service
```

Only restart when a scene/Web wallpaper is selected. If native Wayland freezes when a window gains focus, return to automatic selection.

### 7. Steam Workshop integration

Local Workshop detection works without the Steam SDK bridge. The application locates Steam libraries, including secondary drives where possible, and reads Wallpaper Engine's Workshop metadata:

```text
~/.local/share/Steam/steamapps/workshop/content/431960/
~/.local/share/Steam/steamapps/common/wallpaper_engine/assets/
```

These are common native Steam paths; custom and Flatpak Steam libraries may use different directories.

To synchronize the subscribed items of your Steam account:

```bash
bash install-steam-sync.sh
```

1. Launch the Steam client, sign in, and make sure Wallpaper Engine is owned and installed.
2. Open **Steam Workshop** in Wallpaper-Nux.
3. Click **Synchronize account / Synchroniser le compte**.
4. Select **Download / Télécharger** or **Download missing items / Télécharger les manquants**.
5. Check the Steam Downloads page, then click **Refresh / Actualiser**.

The official Steam client downloads subscribed content. The optional bridge uses `steamworks.js`, not a password or API key. Steam may temporarily report Wallpaper Engine as running while the bridge communicates with the SDK. If requested downloads stall, review Steam's Downloads settings, including downloads during gameplay. Native Steam is recommended if the bridge cannot reach Flatpak Steam's session.

### 8. Using the application

| Type | Rendering engine |
| --- | --- |
| Video (MP4, WebM, MKV, MOV, M4V, AVI, OGV; codec support varies) | Hanabi / GStreamer |
| Scene (`.pkg` or scene JSON) | linux-wallpaperengine via WWE |
| Web (HTML/CSS/JS) | Native WebKitGTK + WWE GNOME extension |
| Windows executable (`.exe`) | Not supported |

- **Library:** import a local video, select it, choose a performance profile, and apply it.
- **Explore & import:** paste a supported direct video URL or scan a public HTML page for video links. Sites requiring login, scripts or protected downloads may not work.
- **Steam Workshop:** filter by type and choose a downloaded item.
- **Apply to desktop:** the correct renderer starts automatically. Do not run conflicting renderers simultaneously.
- **Video only (without effects):** when a Web project explicitly references one identifiable local video, the optional button plays that video through Hanabi instead of launching WebKit. HTML overlays, effects, interactions and separate audio are omitted.
- **Gaming pause:** stops the active engine to free its resources. Click Resume afterwards.
- Close the graphical application once a wallpaper is set; the active renderer continues separately.

### 9. Performance profiles

| Profile | Video output (maximum) | Scene FPS | Web JS target |
| --- | --- | --- | --- |
| Original | Source quality | 60 | Native, no added limiter |
| Balanced (`balanced`) | 1080p / 30 | 30 | 30 |
| Eco (`eco`) | 720p / 24 | 24 | 24 |
| Ultra Eco (`ultra`) | 540p / 15 | 15 | 15 |
| Minimum (`minimal`) | 480p / 10 | 10 | 10 |

Optimized videos require FFmpeg, create a silent cached copy, and leave the original intact. Web targets apply to JavaScript `requestAnimationFrame` callbacks in the main document, not all CSS animations, videos, iframes or timers. Minimum additionally requests WebKit memory cleanup when its API is available. It does not impose a guaranteed hard RAM limit or kill the renderer. Actual resource savings depend on the wallpaper and hardware.

Select Original if a complex Web project behaves incorrectly. Scene profiles can pause when the desktop loses focus; Web profiles deliberately keep `pause=never` to avoid the previous freeze on focus changes.

### 10. Command reference

These commands work after installation. Define the backend path once in your terminal:

```bash
CORE="${XDG_DATA_HOME:-$HOME/.local/share}/bazzite-motion-app/src/motion_core.py"
python3 "$CORE" --help
```

Replace example file paths, URLs, IDs and property names before executing. The CLI returns JSON.

| Command (after `python3 "$CORE"`) | Purpose |
| --- | --- |
| `list` | List personal wallpapers and current state |
| `status` | Check renderer readiness and active wallpaper |
| `import "/path/to/video.mp4" --title "My wallpaper"` | Import a local video (up to 1 GiB) |
| `scan "https://example.com/wallpapers"` | Find supported video links on a public page |
| `download "https://example.com/clip.mp4" --title "My wallpaper"` | Import a permitted direct video URL; optional `--referer URL` |
| `rename "PERSONAL_ID" "New title"` | Rename a personal wallpaper |
| `remove "PERSONAL_ID"` | Remove the imported personal copy, not the original file |
| `steam-scan` | Scan locally installed Workshop projects |
| `steam-root "/path/to/SteamLibrary"` | Add a custom Steam library |
| `steam-sync` | Synchronize Steam subscriptions |
| `steam-download 123456789` | Ask Steam to download one subscribed Workshop item |
| `steam-download all` | Ask Steam to download missing subscribed items |
| `apply "steam-123456789"` | Apply an item without optimization |
| `apply-profile "steam-123456789" minimal` | Apply using an optimization profile |
| `apply-video-only "steam-123456789" minimal` | Optional local-video path for eligible Web items |
| `scene-properties` | List editable properties of the current scene |
| `scene-property "PROPERTY_NAME" "VALUE"` | Change a supported scene property |
| `mute true` | Mute the wallpaper (use `false` to unmute) |
| `scene-audio true` | Enable supported scene audio processing (use `false` to disable) |
| `game-toggle` | Toggle gaming pause/resume |
| `memory` | Show approximate renderer/process memory |
| `clear-cache` | Remove unused optimized video copies; protect current wallpaper |
| `stop` | Stop the active wallpaper |
| `diagnostics` | Collect engine, Steam and codec diagnostics |

Example: apply an installed Steam project in Minimum mode:

```bash
python3 "$CORE" steam-scan
python3 "$CORE" apply-profile "steam-123456789" minimal
```

The numeric ID is an example. Use an ID returned by `steam-scan`. Profiles accepted by the CLI are `original`, `balanced`, `eco`, `ultra`, and `minimal`.

### 11. Troubleshooting and monitoring

If you launched the GUI from a terminal, open a **second terminal** to run diagnostics.

```bash
gnome-shell --version
gnome-extensions info hanabi-extension@jeffshee.github.io
gnome-extensions info wayland-wallpaperengine@bhuwanjoshi-01.github.io
~/.local/bin/wwe doctor
python3 "$CORE" status
python3 "$CORE" diagnostics

systemctl --user status wwe.service --no-pager
journalctl --user -u wwe.service -b -n 60 --no-pager
```

When a Web or scene wallpaper is active:

```bash
systemctl --user show wwe.service -p ActiveState -p SubState -p ExecStart
systemctl --user show wwe.service -p MemoryCurrent -p MemoryPeak -p CPUUsageNSec
ps -eo pid,stat,comm | grep -Ei 'webkit|gjs|wallpaperengine|wwe'
```

For an active Web project, the following file indicates whether WebKit finished loading:

```bash
cat "${XDG_RUNTIME_DIR}/bazzite-motion/webkit-ready.json"
```

A ready document does not prove that the GPU actually painted it. If the wallpaper is black or frozen, try Original, check the extension and journals, and report the GPU, GNOME version and project type. Do not randomly rebuild a working scene engine.

To hide the native Web renderer from the dock and task switcher on XWayland, the app already attempts this automatically. A manual fallback is:

```bash
wmctrl -F -r wallpaperengine -b add,skip_taskbar,skip_pager
```

Do not manually minimize the render window. A service restart reloads the currently configured scene/Web item:

```bash
systemctl --user restart wwe.service
```

### 12. Updating, storage and uninstalling

Close the GUI, download/extract the new version and run:

```bash
bash install.sh
```

Existing wallpapers, Steam subscriptions and third-party engines are preserved. Reapply the wallpaper from the updated interface. If the scene and Web engines already work, do not reinstall them.

| File / directory | Purpose |
| --- | --- |
| `~/.local/bin/bazzite-motion` | Application launcher |
| `~/.local/share/bazzite-motion-app/` | Installed application |
| `~/.local/share/bazzite-motion/library.json` | Library and settings |
| `~/.local/share/bazzite-motion/wallpapers/` | Imported personal videos |
| `~/.local/share/bazzite-motion/optimized/` | Cached optimized video copies |
| `~/.local/share/bazzite-motion-steam/` | Optional Steam bridge |
| `~/.local/share/bazzite-motion-renderer-source/` | Third-party scene engine source |
| `~/.local/opt/linux-wallpaperengine/` | Compiled scene renderer |
| `~/.config/wwe/config.json` | WWE settings |

XDG custom directories are respected where applicable.

To remove Wallpaper-Nux, first stop the wallpaper in the application, then run from the project directory:

```bash
bash uninstall.sh
```

The script preserves personal videos and Steam content. Third-party engines and container dependencies are not automatically removed. To remove only Wallpaper-Nux's WebKit service override, stop the wallpaper and run:

```bash
python3 "${XDG_DATA_HOME:-$HOME/.local/share}/bazzite-motion-app/src/renderer_dispatch.py" --uninstall
```

### 13. Architecture and development

```text
Wallpaper-Nux/
├── install.sh                  # User-local application installation
├── install-hanabi.sh           # Optional video engine
├── install-scene.sh            # Optional scene engine
├── install-webkit.sh           # Native Web renderer routing
├── install-steam-sync.sh       # Optional Steam account bridge
├── run.sh
├── uninstall.sh
├── assets/
├── src/
│   ├── app.js                  # GTK4 / GJS interface
│   ├── style.css
│   ├── motion_core.py          # CLI, library, engine selection
│   ├── optimizer.py            # FFmpeg profiles and cache
│   ├── steam_library.py        # Workshop discovery
│   ├── steam_account.py        # Steam subscription metadata
│   ├── steam_bridge.cjs        # Steamworks SDK integration
│   ├── scene_engine.py         # Scene service configuration
│   ├── renderer_dispatch.py    # WebKit / scene routing
│   ├── web_renderer.js        # GTK4 WebKit renderer
│   └── web_fps.js             # Optional JS frame limiter
└── tests/
```

The GTK4 interface calls a short-lived Python backend. Videos go to Hanabi. Scene and HTML projects share the WWE GNOME integration and user systemd service. HTML uses a local HTTP server bound to loopback and restricted to the selected project, plus a native WebKit window. The application stops conflicting engines and does not automatically play every preview.

Run the automated tests from the project root:

```bash
python3 -m unittest discover -s tests -v
node tests/test_steam_bridge.cjs
node tests/test_web_fps.cjs
```

Version 1.5 passed 39 Python tests and the JavaScript tests during development, including a real FFmpeg conversion and simulated JavaScript frame pacing. End-to-end GPU rendering, AMD/Intel compatibility and each Workshop shader still need hardware testing.

---

## Français

### Présentation

**Wallpaper-Nux** est un gestionnaire indépendant de fonds d'écran animés pour Linux, principalement Bazzite GNOME sous Wayland. Il prend en charge les vidéos locales, les scènes Steam Workshop et les projets Web HTML/CSS/JS compatibles. Il privilégie les performances, propose cinq profils de qualité et un mode gaming qui arrête le moteur actif.

> Le projet s'appelait Bazzite Motion. Dans la version 1.5, le nom du projet devient Wallpaper-Nux, mais la commande `bazzite-motion`, l'entrée du menu **Bazzite Motion** et les dossiers de configuration restent inchangés.

### Compatibilité matérielle

| Configuration | État |
| --- | --- |
| Bazzite GNOME / Wayland | Cible principale, testée sur GNOME 51.2 NVIDIA |
| AMD Radeon / Intel | Compatibilité prévue avec Mesa ; test réel sur ces GPU encore nécessaire |
| NVIDIA | Fonctionnement confirmé sur une configuration Bazzite GNOME avec Distrobox |
| Autres distributions GNOME | Expérimental selon les versions et dépendances |
| KDE Plasma / Gaming Mode | Non pris en charge par cette intégration GNOME |

Utilise l'image Bazzite GNOME adaptée à ta carte graphique. Les pilotes AMD/Intel (Mesa) et NVIDIA sont gérés par Bazzite, pas par Wallpaper-Nux. Consulte la [liste officielle des images](https://docs.bazzite.gg/General/FAQ/).

Pour les scènes du Workshop, tu dois posséder Wallpaper Engine sur Steam et avoir installé ses fichiers. Le logiciel est indépendant de Valve et de l'éditeur de Wallpaper Engine.

### 1. Télécharger le projet

Télécharge le ZIP de la release ou du dépôt GitHub, extrais-le et ouvre un terminal dans le dossier contenant `install.sh`. Sinon, copie l'URL HTTPS du dépôt via GitHub et remplace le texte ci-dessous :

```bash
git clone "https://github.com/Bassarrow/wallpaper-nux" wallpaper-nux
cd wallpaper-nux
```

Si le dossier contient un sous-dossier `Bazzite-Motion`, entre dedans.

### 2. Vérifier les prérequis

Lance ces commandes sur ton système Bazzite **hôte**, dans ta session GNOME, sans sudo :

```bash
gnome-shell --version
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
rpm-ostree status
lspci | grep -Ei 'VGA|3D|Display'

for cmd in gjs python3 gsettings gnome-extensions git; do
    command -v "$cmd" || echo "Manquant : $cmd"
done

gjs -c 'imports.gi.versions.Gtk = "4.0"; print(imports.gi.Gtk.get_major_version())'
gjs -c 'imports.gi.versions.WebKit = "6.0"; print(imports.gi.WebKit.get_major_version())'

gst-inspect-1.0 gtk4paintablesink
gst-inspect-1.0 avdec_h264

command -v ffmpeg
command -v node
command -v npm
command -v wmctrl
```

- GTK4, GJS, Python et les outils GNOME : interface principale.
- GStreamer : lecture vidéo avec Hanabi.
- WebKitGTK 6.0 : lecture des fonds Web ; wmctrl : masquage de la fenêtre XWayland.
- FFmpeg : conversion facultative des vidéos en profils optimisés.
- Node.js/npm : synchronisation facultative Steam et éventuellement installation Hanabi.

Sur Bazzite, installe uniquement les outils réellement absents. Exemples de paquets Fedora à utiliser selon les résultats :

```bash
# Si le plugin GTK4 de GStreamer manque
sudo rpm-ostree install --idempotent gstreamer1-plugin-gtk4

# Si WebKitGTK ou wmctrl manque
sudo rpm-ostree install --idempotent webkitgtk6.0 wmctrl

# Si les outils de compilation de Hanabi / le pont Steam manquent
sudo rpm-ostree install --idempotent git make meson ninja-build nodejs nodejs-npm
```

Vérifie les transactions proposées et redémarre si tu as ajouté des paquets à l'hôte. N'utilise pas DNF directement sur le système atomique Bazzite ; il sera utilisé seulement dans le conteneur Distrobox. Voir [la documentation rpm-ostree de Bazzite](https://docs.bazzite.gg/Installing_and_Managing_Software/rpm-ostree/).

### 3. Installer l'application

```bash
bash install.sh
```

Cette commande installe l'interface et le raccourci dans ton dossier utilisateur. Elle ne compile pas automatiquement tous les moteurs.

Pour lancer :

```bash
~/.local/bin/bazzite-motion
```

Tu peux aussi passer par le menu des applications GNOME. Pour lancer directement depuis les sources :

```bash
bash run.sh
```

### 4. Installer le moteur vidéo Hanabi

Si Hanabi fonctionne déjà, ne le réinstalle pas.

```bash
bash install-hanabi.sh
```

Réponds `o` à la confirmation. Le script sélectionne une branche selon la version GNOME. Pour GNOME 51, cette version utilise un correctif communautaire non officiel.

Déconnecte-toi de GNOME puis reconnecte-toi une fois. Vérifie ensuite :

```bash
gnome-extensions info hanabi-extension@jeffshee.github.io
gst-inspect-1.0 gtk4paintablesink
gst-inspect-1.0 avdec_h264
```

Si le schéma Hanabi est introuvable :

```bash
EXT="$HOME/.local/share/gnome-shell/extensions/hanabi-extension@jeffshee.github.io"
find "$EXT" -maxdepth 3 -name '*.gschema.xml' -print
```

Si les fichiers XML du schéma existent dans `$EXT/schemas` :

```bash
glib-compile-schemas "$EXT/schemas"
```

Si les sources du schéma sont absentes, l'installation est incomplète. Consulte le [projet Hanabi](https://github.com/jeffshee/gnome-ext-hanabi) ou son [fork GNOME 51](https://github.com/SkySlider/gnome-ext-hanabi).

### 5. Installer le moteur des scènes Steam (AMD ou NVIDIA)

Si le moteur fonctionne déjà, passe directement au WebKit ou à la synchronisation Steam.

```bash
bash install-scene.sh
```

Sur Bazzite, réponds `N` lorsqu'il demande de lancer l'installateur amont. Cela conserve seulement les sources téléchargées. La compilation dans Distrobox évite de modifier tous les paquets graphiques et de développement de l'hôte. Sur Fedora classique, l'installation amont est également possible.

#### 5.1. Créer le conteneur

```bash
distrobox list
```

Ne crée qu'un seul conteneur portant ce nom. Exemple Fedora 45, à adapter si ta génération Bazzite est différente.

**AMD Radeon et Intel :**

```bash
distrobox create --name motion-renderer --image registry.fedoraproject.org/fedora:45
```

**NVIDIA :**

```bash
distrobox create --name motion-renderer --image registry.fedoraproject.org/fedora:45 --nvidia
```

La procédure AMD/Intel utilise l'intégration Mesa prévue par Distrobox, sans le paramètre NVIDIA. Sur un PC hybride, vérifie quel GPU est utilisé. Voir [l'accélération GPU de Distrobox](https://distrobox.it/compatibility/#gpu-acceleration-support).

#### 5.2. Compiler dans Distrobox

```bash
distrobox enter motion-renderer
```

Le terminal doit maintenant être **dans le conteneur**, et non dans Bazzite. La liste suivante correspond aux dépendances d'une compilation Fedora 45 ; les versions amont peuvent demander d'autres paquets.

```bash
cd "${XDG_DATA_HOME:-$HOME/.local/share}/bazzite-motion-renderer-source"

# Contrôler les dépendances indiquées par le moteur
bash -c 'source scripts/deps.sh; deps_missing runtime; deps_missing build'

# Installer seulement dans le conteneur
if [ -f /run/.containerenv ] || [ -f /.dockerenv ]; then
    sudo dnf install git make cmake gcc-c++ pkgconf-pkg-config patch curl unzip \
        dbus-devel ffmpeg-free-devel fftw-devel freeglut-devel freetype-devel \
        glew-devel glfw-devel glm-devel libXcursor-devel libXi-devel \
        libXinerama-devel libxkbcommon-devel libXrandr-devel libXxf86vm-devel \
        lz4-devel mesa-libEGL-devel mesa-libGL-devel mpv mpv-devel \
        pulseaudio-libs-devel SDL2-devel wayland-devel wayland-protocols-devel gmp-devel
else
    echo "Tu n'es pas dans le conteneur. Ne lance pas DNF sur Bazzite."
fi
```

Le paquet `gmp-devel` fournit notamment l'en-tête `gmpxx.h` nécessaire si cette erreur de compilation apparaît.

```bash
bash scripts/build-engine.sh
ls -lh "$HOME/.local/opt/linux-wallpaperengine/linux-wallpaperengine"
exit
```

La compilation peut être longue et prendre beaucoup d'espace. Si elle échoue, ne continue pas l'installation hôte avant d'avoir corrigé l'erreur. Le moteur tiers est maintenu indépendamment.

#### 5.3. Installer l'extension et le service sur l'hôte

Reviens dans le terminal Bazzite après `exit`. Effectue cette intégration uniquement pour une nouvelle installation après compilation réussie, pas pour un moteur déjà fonctionnel.

```bash
SRC="${XDG_DATA_HOME:-$HOME/.local/share}/bazzite-motion-renderer-source"
UUID="wayland-wallpaperengine@bhuwanjoshi-01.github.io"
CONF="${XDG_CONFIG_HOME:-$HOME/.config}"
DATA="${XDG_DATA_HOME:-$HOME/.local/share}"
DBX="$(command -v distrobox)"

mkdir -p "$HOME/.local/bin" "$DATA/gnome-shell/extensions/$UUID"
mkdir -p "$CONF/systemd/user/wwe.service.d"

install -m 755 "$SRC/bin/wwe" "$HOME/.local/bin/wwe"
cp -a "$SRC/extension/$UUID/." "$DATA/gnome-shell/extensions/$UUID/"
install -m 644 "$SRC/systemd/wwe.service" "$CONF/systemd/user/wwe.service"

cat > "$CONF/systemd/user/wwe.service.d/distrobox.conf" <<SERVICE
[Service]
ExecStart=
ExecStart=$DBX enter --name motion-renderer --no-tty -- %h/.local/bin/wwe run
ExecStopPost=-$DBX stop --yes motion-renderer
TimeoutStopSec=45
SERVICE

systemctl --user daemon-reload
systemctl --user disable --now wwe.service
```

Ce service lance le moteur compilé dans Distrobox. L'extension GNOME reste sur l'hôte pour afficher le rendu derrière les fenêtres.

Déconnecte-toi puis reconnecte-toi une fois à GNOME. Vérifie :

```bash
ls -lh ~/.local/opt/linux-wallpaperengine/linux-wallpaperengine
gnome-extensions info wayland-wallpaperengine@bhuwanjoshi-01.github.io
~/.local/bin/wwe doctor
systemctl --user status wwe.service --no-pager
```

Le contrôle hôte peut indiquer que mpv est absent alors qu'il est installé dans le conteneur. Tu peux aussi exécuter :

```bash
distrobox enter --name motion-renderer --no-tty -- "$HOME/.local/bin/wwe" doctor
```

Vérification graphique facultative pour AMD/Intel (et le rendu Mesa) :

```bash
ls -l /dev/dri
distrobox enter --name motion-renderer --no-tty -- bash -lc 'ls -l /dev/dri; if command -v glxinfo >/dev/null; then glxinfo -B; fi'
```

Si `glxinfo` est disponible, contrôle le nom du moteur OpenGL. Un rendu logiciel de type llvmpipe indique que l'accélération matérielle doit être vérifiée. Pour NVIDIA, `nvidia-smi` sur l'hôte est également utile. N'installe pas de pilotes NVIDIA sur une machine AMD uniquement.

Un service inactif avant application du premier fond est normal. Si l'extension est incompatible, n'ignore pas arbitrairement la validation GNOME.

### 6. Installer le moteur Web

Après installation du service et de l'extension des scènes, reviens dans le dossier Wallpaper-Nux :

```bash
bash install-webkit.sh
```

Le script vérifie WebKitGTK 6.0 sur ton système et installe une surcharge de `wwe.service`. Il conserve la commande de démarrage d'origine (Distrobox ou moteur hôte). Les Web utilisent WebKit ; les scènes gardent linux-wallpaperengine.

Le moteur choisit XWayland quand un affichage X11 est disponible. Cela conserve le correctif qui empêche le gel des fonds Web lors d'un changement de focus sur le système NVIDIA testé. AMD/Intel peuvent utiliser le même fonctionnement.

Si une machine AMD/Intel nécessite plutôt Wayland natif, voici une option de dépannage (facultative) :

```bash
CONF="${XDG_CONFIG_HOME:-$HOME/.config}"
mkdir -p "$CONF/systemd/user/wwe.service.d"
printf '[Service]\nEnvironment=MOTION_WEB_BACKEND=wayland\n' > "$CONF/systemd/user/wwe.service.d/zz-wallpaper-nux-web-backend.conf"
systemctl --user daemon-reload
systemctl --user restart wwe.service
```

Pour restaurer le choix automatique :

```bash
rm -f "${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user/wwe.service.d/zz-wallpaper-nux-web-backend.conf"
systemctl --user daemon-reload
systemctl --user restart wwe.service
```

Ne redémarre ce service que lorsqu'une scène ou un fond Web est sélectionné. Si l'animation se fige en Wayland natif, restaure le choix automatique.

### 7. Synchroniser Steam Workshop

L'analyse des fichiers locaux fonctionne sans pont supplémentaire :

```text
~/.local/share/Steam/steamapps/workshop/content/431960/
~/.local/share/Steam/steamapps/common/wallpaper_engine/assets/
```

Les autres bibliothèques Steam peuvent être détectées ou ajoutées manuellement. Pour récupérer également les abonnements du compte :

```bash
bash install-steam-sync.sh
```

1. Ouvre Steam et connecte-toi au compte propriétaire de Wallpaper Engine.
2. Installe Wallpaper Engine dans Steam, puis ferme son application Windows si elle tourne.
3. Dans Wallpaper-Nux, ouvre **Steam Workshop** puis **Synchroniser le compte**.
4. Sélectionne **Télécharger** ou **Télécharger les manquants**.
5. Attends la fin du téléchargement Steam et clique sur **Actualiser**.

Le client Steam s'occupe des téléchargements autorisés. Le pont utilise la session locale Steam via steamworks.js, sans demander de mot de passe ni de clé API. Steam peut brièvement signaler que Wallpaper Engine tourne ; si les téléchargements restent bloqués, vérifie les paramètres de téléchargements pendant le jeu. Steam natif est recommandé pour la synchronisation si Steam Flatpak isole le pont.

### 8. Utilisation et fonctionnement

| Type de fond | Moteur |
| --- | --- |
| Vidéos MP4, WebM, MKV, MOV, M4V, AVI, OGV (selon les codecs) | Hanabi / GStreamer |
| Scènes `.pkg` ou JSON | linux-wallpaperengine via WWE |
| Fonds Web HTML/CSS/JS | WebKitGTK natif et extension WWE |
| Applications Windows `.exe` | Non prises en charge |

- **Bibliothèque** : importe une vidéo locale, choisis le profil puis applique-la.
- **Explorer & importer** : colle une URL vidéo directe autorisée ou recherche les liens vidéo publics d'une page HTML. Les pages protégées ou nécessitant un navigateur complet ne sont pas toutes compatibles.
- **Steam Workshop** : cherche par titre/ID, sélectionne le fond téléchargé.
- **Appliquer au bureau** : sélectionne automatiquement le moteur adapté, arrête les moteurs incompatibles et affiche le fond.
- **Vidéo seule (sans effets)** : si un projet Web référence directement une seule vidéo locale identifiable, lis-la dans Hanabi pour éviter WebKit. Les effets HTML, interactions et sons séparés sont omis.
- **Pause gaming** : arrête le moteur actif pour libérer ses ressources. **Reprendre** le redémarre.
- Ferme l'interface une fois ton fond appliqué : le moteur continue séparément.

### 9. Profils de performance

| Profil | Vidéo (maximum) | Scène FPS | Web JavaScript |
| --- | --- | --- | --- |
| Original | Qualité source | 60 | Sans limite ajoutée |
| Équilibré | 1080p / 30 | 30 | 30 |
| Éco | 720p / 24 | 24 | 24 |
| Ultra Éco | 540p / 15 | 15 | 15 |
| Minimum | 480p / 10 | 10 | 10 |

Pour les vidéos, FFmpeg crée une copie silencieuse optimisée en cache et préserve le fichier d'origine. Le limiteur Web concerne `requestAnimationFrame` dans le document principal ; les animations CSS, vidéos et autres minuteries ne sont pas toutes limitées. Minimum utilise aussi, lorsque disponible, l'API native de nettoyage mémoire de WebKit. Ce n'est pas une limite RAM stricte : le moteur n'est pas tué si la mémoire dépasse un seuil.

La consommation réelle dépend du GPU, du fond et de ses effets. Les scènes en profils économiques peuvent se mettre en pause hors focus. Les fonds Web conservent `pause=never` pour éviter le gel observé auparavant. Si un fond complexe fonctionne mal, retourne au mode Original.

### 10. Toutes les commandes du backend

Déclare le chemin du programme dans ton terminal :

```bash
CORE="${XDG_DATA_HOME:-$HOME/.local/share}/bazzite-motion-app/src/motion_core.py"
python3 "$CORE" --help
```

Les commandes suivantes s'ajoutent à `python3 "$CORE"`. Les chemins, les URL, les ID et les propriétés sont des exemples à remplacer par les tiens. Les réponses sont en JSON.

| Commande | Fonction |
| --- | --- |
| `list` | Affiche la bibliothèque personnelle et l'état |
| `status` | Affiche l'état des moteurs et du fond actif |
| `import "/chemin/video.mp4" --title "Mon fond"` | Importe une vidéo locale (maximum 1 Gio) |
| `scan "https://example.com/fonds"` | Recherche des liens vidéo publics |
| `download "https://example.com/video.mp4" --title "Mon fond"` | Importe une vidéo depuis une URL autorisée ; option `--referer URL` |
| `rename "ID_PERSONNEL" "Nouveau nom"` | Renomme un fond personnel |
| `remove "ID_PERSONNEL"` | Supprime la copie importée, sans toucher à l'original |
| `steam-scan` | Analyse les fonds Steam installés |
| `steam-root "/chemin/BibliothequeSteam"` | Ajoute une bibliothèque Steam personnalisée |
| `steam-sync` | Synchronise les abonnements Steam |
| `steam-download 123456789` | Demande à Steam de télécharger un article abonné |
| `steam-download all` | Demande les téléchargements des abonnements manquants |
| `apply "steam-123456789"` | Applique un fond en qualité originale |
| `apply-profile "steam-123456789" minimal` | Applique un profil optimisé |
| `apply-video-only "steam-123456789" minimal` | Lit uniquement la vidéo locale d'un Web éligible |
| `scene-properties` | Liste les propriétés de la scène active |
| `scene-property "PROPRIETE" "VALEUR"` | Change une propriété de scène prise en charge |
| `mute true` | Coupe le son (false pour réactiver) |
| `scene-audio true` | Active la réactivité audio de scène (false pour désactiver) |
| `game-toggle` | Active ou désactive la pause gaming |
| `memory` | Affiche une estimation de la mémoire |
| `clear-cache` | Nettoie les conversions inutilisées et conserve le fond actif |
| `stop` | Arrête le fond d'écran |
| `diagnostics` | Collecte les diagnostics des moteurs, de Steam et des codecs |

Exemple :

```bash
python3 "$CORE" steam-scan
python3 "$CORE" apply-profile "steam-123456789" minimal
```

Remplace l'ID d'exemple par celui de ton fond Steam. Les noms de profils CLI sont `original`, `balanced`, `eco`, `ultra`, `minimal`.

### 11. Dépannage

Si l'interface est lancée depuis un terminal, ouvre un **deuxième terminal** pour les diagnostics.

```bash
gnome-shell --version
gnome-extensions info hanabi-extension@jeffshee.github.io
gnome-extensions info wayland-wallpaperengine@bhuwanjoshi-01.github.io
~/.local/bin/wwe doctor
python3 "$CORE" status
python3 "$CORE" diagnostics

systemctl --user status wwe.service --no-pager
journalctl --user -u wwe.service -b -n 60 --no-pager
```

Pour vérifier si le moteur scène/Web est réellement actif et mesurer sa mémoire :

```bash
systemctl --user show wwe.service -p ActiveState -p SubState -p ExecStart
systemctl --user show wwe.service -p MemoryCurrent -p MemoryPeak -p CPUUsageNSec
ps -eo pid,stat,comm | grep -Ei 'webkit|gjs|wallpaperengine|wwe'
```

Pour un projet Web actif :

```bash
cat "${XDG_RUNTIME_DIR}/bazzite-motion/webkit-ready.json"
```

Le fichier indique que le document a chargé, pas que le GPU l'a nécessairement affiché. Si le fond devient noir ou se fige, teste Original et consulte les logs. Indique dans un rapport de bug le GPU, la version GNOME et le type de projet.

La fenêtre du moteur Web est masquée automatiquement sous XWayland si wmctrl est disponible. Correctif manuel si nécessaire :

```bash
wmctrl -F -r wallpaperengine -b add,skip_taskbar,skip_pager
```

Ne minimise pas manuellement le moteur. Pour redémarrer le fond Web/scène actuellement configuré :

```bash
systemctl --user restart wwe.service
```

### 12. Mise à jour et désinstallation

Ferme l'interface, extrais la nouvelle version, ouvre son dossier puis :

```bash
bash install.sh
```

Les bibliothèques et paramètres de la version précédente restent conservés. Réapplique le fond. Ne relance pas les installateurs de moteurs déjà fonctionnels.

| Emplacement | Contenu |
| --- | --- |
| `~/.local/bin/bazzite-motion` | Lanceur |
| `~/.local/share/bazzite-motion-app/` | Application installée |
| `~/.local/share/bazzite-motion/library.json` | Bibliothèque et réglages |
| `~/.local/share/bazzite-motion/wallpapers/` | Vidéos personnelles importées |
| `~/.local/share/bazzite-motion/optimized/` | Cache des copies optimisées |
| `~/.local/share/bazzite-motion-steam/` | Pont Steam facultatif |
| `~/.local/share/bazzite-motion-renderer-source/` | Sources du moteur tiers |
| `~/.local/opt/linux-wallpaperengine/` | Moteur des scènes compilé |
| `~/.config/wwe/config.json` | Configuration WWE |

Les dossiers XDG personnalisés sont utilisés lorsque prévus par le programme.

Arrête le fond depuis l'interface, puis lance depuis les sources :

```bash
bash uninstall.sh
```

Les vidéos personnelles et fichiers Steam sont conservés. Les moteurs tiers et le conteneur ne sont pas supprimés automatiquement.

Pour retirer uniquement la surcharge WebKit (après avoir arrêté le fond) :

```bash
python3 "${XDG_DATA_HOME:-$HOME/.local/share}/bazzite-motion-app/src/renderer_dispatch.py" --uninstall
```

### 13. Architecture et tests

L'interface native est écrite en GTK4/GJS. Elle communique avec un backend Python pour gérer les bibliothèques, les profils et les moteurs. Les vidéos passent par Hanabi, les scènes par linux-wallpaperengine, les fonds Web par WebKitGTK et un serveur HTTP local restreint au projet. Les moteurs scène/Web partagent l'extension GNOME et le service utilisateur WWE. L'aperçu ne lance pas un second moteur automatiquement.

L'arborescence détaillée est disponible dans la [section anglaise](#13-architecture-and-development).

Pour les développeurs, depuis le dossier des sources :

```bash
python3 -m unittest discover -s tests -v
node tests/test_steam_bridge.cjs
node tests/test_web_fps.cjs
```

La version 1.5 a passé 39 tests Python et les tests JavaScript lors du développement (dont une conversion FFmpeg réelle et un limiteur d'animations simulé). Les tests matériels AMD/Intel et la compatibilité de chaque scène Steam restent à valider.

---

## Credits / Crédits

Wallpaper-Nux is an independent integration project. / Wallpaper-Nux est un projet d'intégration indépendant.

- [Hanabi — jeffshee](https://github.com/jeffshee/gnome-ext-hanabi)
- [Hanabi GNOME 51 community fork — SkySlider](https://github.com/SkySlider/gnome-ext-hanabi)
- [Wayland Wallpaper Engine — BhuwanJoshi-01](https://github.com/BhuwanJoshi-01/wayland-wallpaperengine)
- [linux-wallpaperengine — Almamu](https://github.com/Almamu/linux-wallpaperengine)
- [steamworks.js](https://github.com/ceifa/steamworks.js)
- [Distrobox documentation](https://distrobox.it/)
- [Bazzite documentation](https://docs.bazzite.gg/)
- [WebKitGTK](https://webkitgtk.org/) and [GNOME](https://www.gnome.org/)

**Limitations / Limites :** Wallpaper-Nux cannot reproduce every feature of the proprietary Windows renderer. Advanced shaders, Web-specific APIs, audio-reactive scripts and executable wallpapers may not work. Only use wallpapers and third-party scripts you trust. Check the licenses of the respective upstream components before redistributing them.

Wallpaper-Nux ne reproduit pas toutes les fonctionnalités du moteur Windows propriétaire. Les shaders complexes, API Web spécifiques, scripts audio-réactifs et fonds exécutables peuvent être incompatibles. N'utilise que des projets et scripts tiers de confiance. Vérifie les licences des composants amont avant de les redistribuer.
