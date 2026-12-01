# AppStarter 3.5 — PP4MNK Edition

![Total Downloads](https://img.shields.io/github/downloads/pp4mnk/AppStarter-pp4mnk/total?style=for-the-badge&color=0078D7)

**Lightweight, customizable Linux application launcher / Lanzador de aplicaciones Linux ligero y personalizable**

[English](#english) · [Español](#español)

**Version:** 3.5 (PET) / 3.5-1 (DEB)  
**Maintainer / Mantenimiento:** PP4MNK

---
## English

### 1. Overview

AppStarter provides a single graphical panel for everyday applications, reducing the need to navigate desktop menus. Originally adapted for F96CE_XFCE_FUSILLI 4.7.5, it is also available in a Debian edition for antiX and other Debian-based distributions. It is a launcher, not a bundle of the applications themselves.

### 2. Features

- 42 default shortcuts, sorted alphabetically in seven columns and six rows.
- Individual bundled 32 × 32 PNG icons and labels below the buttons; some icons are custom illustrations rather than official logos.
- Editable names, icon paths and launch commands; multiple command alternatives.
- Automatic launcher minimization when opening applications (subject to window-manager support on PET).
- Best-effort centering of newly created application windows on X11.
- English/Spanish help accessible from the interface.
- Personal configuration, portable application support and web shortcuts.

### 3. Editions and requirements

| | PET | DEB |
|---|---|---|
| Target | Puppy Linux / F96CE_XFCE_FUSILLI | antiX, Debian, MX Linux, Devuan, Ubuntu, Mint |
| Interface | Shell + GTKdialog | Python 3 + Tkinter |
| Dependencies | GTKdialog (gtkdialog, gtkdialog4 or gtkdialog3); text editor | python3, python3-tk, xdg-utils, wmctrl, x11-utils |
| Window tools | xdotool, wmctrl, xwininfo recommended | wmctrl, xwininfo (included through dependencies) |
| User | Puppy-style root installation | Normal desktop user |

The DEB is architecture-independent (`all`), not a universal Linux package. Fedora, Arch and other non-DEB systems need manual adaptation or repackaging. Compatibility outside the original environment is expected, not certified. X11 is recommended; Wayland restricts window positioning.

### 4. Installation and startup

**PET:** download `AppStarter-3.5-PP4MNK.pet`, click it in the file manager and confirm installation with Puppy Package Manager. Launch from the Utility menu or run:

```sh
/root/my-applications/bin/AppStarter
```

**DEB:** download `appstarter-pp4mnk_3.5-1_all.deb`, open a terminal in its directory and run:

```sh
sudo apt install ./appstarter-pp4mnk_3.5-1_all.deb
appstarter
```

If sudo is unavailable, use `su -` and run the installation command as root with the absolute path to the DEB; launch as your normal desktop user. A desktop menu entry is included. Install missing target applications separately using your distribution's package manager.

### 5. Daily operation

Click an icon to start its application. AppStarter minimizes rather than closing; restore it from the taskbar. **Edit shortcuts** opens configuration (external editor on PET, integrated editor on DEB). Save and close the editor on PET; on DEB click Save / Guardar to refresh immediately. **Help / Ayuda** opens the bilingual help. **Close** exits the launcher, not the applications already started.

### 6. Default applications

The commands below are the first candidates in the DEB configuration; PET may use different candidates. An entry does not imply the software is installed.
| # | Application | Purpose | First command |
|---|---|---|---|
| 1 | Archive Manager | Manage compressed archives | `xarchiver` |
| 2 | Audacious | Play music | `audacious` |
| 3 | Bluetooth | Manage Bluetooth devices | `blueman-manager` |
| 4 | Calc | Edit spreadsheets | `localc` |
| 5 | Calculator | Perform calculations | `galculator` |
| 6 | Clipboard | Manage clipboard history | `xfce4-clipman` |
| 7 | Disk Manager | Inspect and mount disks | `pmount` |
| 8 | File Sync | Synchronize files | `grsync` |
| 9 | Firefox | Browse the web | `/opt/Firefox-portable64/firefox-ALL-ram.sh` |
| 10 | Firewall | Configure firewall | `gufw` |
| 11 | Geany | Edit code and text | `geany` |
| 12 | GIMP | Edit images | `gimp` |
| 13 | GParted | Manage disk partitions | `gparted` |
| 14 | Image Viewer | View pictures | `ristretto` |
| 15 | Mousepad | Edit plain text | `mousepad` |
| 16 | Network | Configure network connections | `/usr/local/apps/Connect/AppRun` |
| 17 | Opera | Browse the web | `/opt/Opera-portable64/LAUNCH` |
| 18 | Package Manager | Install and remove packages | `synaptic` |
| 19 | PCManFM | Browse files | `pcmanfm` |
| 20 | PDF Viewer | Read PDF documents | `evince` |
| 21 | PhoneConnect | Mirror and control Android | `PhoneConnect` |
| 22 | Redshift | Adjust screen color temperature | `redshift-gtk` |
| 23 | Save Session | Save live-session changes | `persist-save` |
| 24 | Screen Recorder | Record the screen | `xvidcap` |
| 25 | Screenshot | Capture screenshots | `tas` |
| 26 | Search Files | Find files | `catfish` |
| 27 | Slimjet | Browse the web | `/opt/Slimjet-portable64/slimjet-ram-DRM-PP4MNK-modificado` |
| 28 | Software Center | Discover and install software | `synaptic` |
| 29 | System Info | Inspect hardware and system | `hardinfo` |
| 30 | Task Manager | Monitor processes | `xfce4-taskmanager` |
| 31 | Telegram | Send messages | `telegram-desktop` |
| 32 | Terminal | Run terminal commands | `xfce4-terminal` |
| 33 | Text Search | Search text in files | `regexxer` |
| 34 | Thunar | Browse files | `thunar` |
| 35 | Thunderbird | Manage email | `thunderbird` |
| 36 | TVPanel | Watch television streams | `TVPanel` |
| 37 | Video Player | Play videos | `mpv --player-operation-mode=pseudo-gui` |
| 38 | WhatsApp | Use messaging | `whatsapp` |
| 39 | Wireshark | Analyze network traffic | `wireshark` |
| 40 | Writer | Edit documents | `lowriter` |
| 41 | XFCE Settings | Configure XFCE | `xfce4-settings-manager` |
| 42 | Yradio | Listen to internet radio | `yradio` |

### 7. Files and directories

| Item | Location |
|---|---|

| PET executable | `/root/my-applications/bin/AppStarter` |
| PET default configuration | `/root/my-applications/bin/AppStarter.conf` |
| DEB executable | `/usr/bin/appstarter` |
| DEB default configuration | `/usr/share/appstarter/shortcuts.conf` |
| Personal configuration | `~/.config/appstarter/shortcuts.conf` |
| Icons | `/usr/share/appstarter/icons/` |
| Help | `/usr/share/appstarter/HELP-EN-ES.txt` |
| Desktop entry | `/usr/share/applications/AppStarter.desktop` |

DEB honors `XDG_CONFIG_HOME` if set; PET uses `$HOME/.config` directly. The personal file takes precedence over defaults. PET creates it when editing; DEB creates it on first startup.

### 8. Customize shortcuts

Each non-comment line follows this format:

```text
Name|absolute PNG path|command;alternative command
```

The first field is the displayed label; the second is the icon; the third contains one or more commands. Separate alternatives with semicolons. The launcher selects the first executable it finds, not the first command that successfully completes. Use `@` before a URL to open it in a browser. Lines beginning with `#` are comments. Avoid leading spaces and pipe characters in fields.

```text
Firefox|/usr/share/appstarter/icons/firefox.png|firefox;firefox-esr
Writer|/usr/share/appstarter/icons/writer.png|libreoffice --writer;abiword
WhatsApp|/usr/share/appstarter/icons/whatsapp.png|@https://web.whatsapp.com/
My Browser|/home/demo/.local/share/appstarter/icons/browser.png|/opt/MyBrowser/LAUNCH
```

Replace `/home/demo` with your actual home directory. To rename an entry, edit its first field; to replace an application, edit its command; to add or remove an entry, add or delete a line. Sorting is automatic. The layout supports additional rows, but very large lists may exceed the screen because there is no scrolling grid in this release.

Use `command -v firefox` or `command -v thunar` to locate installed executables. Test commands in a terminal first. PET splits arguments on spaces and does not interpret shell quoting reliably; DEB uses Python shlex. For complex commands, environment variables, paths containing spaces or pipelines, use an executable wrapper script with a simple absolute path. Example:

```sh
#!/bin/sh
exec /opt/MyBrowser/LAUNCH "$@"
```

Save as `/home/demo/bin/my-browser`, run `chmod +x /home/demo/bin/my-browser`, then use that absolute path as the command. Do not put untrusted commands into the configuration.

### 9. Customize icons

All 42 bundled icons are in `/usr/share/appstarter/icons/`. Use PNG images with transparent backgrounds, ideally 32 × 32 pixels. To keep changes across upgrades, create a personal directory:

```sh
mkdir -p ~/.local/share/appstarter/icons
cp /usr/share/appstarter/icons/firefox.png ~/.local/share/appstarter/icons/
```

Replace the copied PNG with your preferred icon and change the second field to its absolute path. Do not use `~` in the configuration path. PET recognizes certain legacy icon names and maps them to bundled files; DEB expects actual image paths. A missing DEB image displays a text button instead. PET uses bundled fallback images. Restart or reload after changing images. Replacing system icons directly requires root and may be undone by upgrades.

### 10. Adapt to other desktops and live systems

Use the editor to substitute the applications installed on your system: e.g. `rox` for a file manager, `xterm` for a terminal, or `synaptic` for package management. Save Session uses `save2flash` on PET and `persist-save;save2flash` on DEB. Verify the correct persistence command for your live distribution; this shortcut does not implement persistence itself. On a conventional installation you may replace it with another shortcut. Applications requiring administrator privileges must use the distribution's supported authentication mechanism; AppStarter does not elevate privileges automatically.

For desktop shortcuts or keyboard bindings, use the executable listed above. Configure the binding in XFCE or your window manager. For automatic startup, copy the desktop entry to `~/.config/autostart/` if your desktop supports that convention.

### 11. Window positioning and troubleshooting

The centering helper watches new X11 windows for about 15 seconds, matches the launched process or its descendants and requests movement to the current desktop work area. It skips maximized, fullscreen, dock and splash windows when detectable. Existing windows, browser process reuse, slow startup, missing PID metadata, multi-monitor layouts and Wayland may prevent centering. It does not enforce positioning continuously.

- **Does not start:** launch from a terminal using the executable path; verify dependencies. On DEB, run `python3 -m tkinter` to test Tk. On PET, check `command -v gtkdialog gtkdialog4 gtkdialog3`.
- **Application not found:** check its command with `command -v`, install it or edit the shortcut. A program that starts and then fails may not produce a launcher warning.
- **Does not minimize:** on PET check `command -v xdotool wmctrl`; on DEB check the window manager and taskbar behavior.
- **Window not centered:** check `command -v wmctrl xwininfo xprop` and `wmctrl -l`; verify an X11 session. Missing tools do not prevent normal launching.
- **Wrong icon:** check the absolute PNG path and reload; keep icon dimensions uniform.
- **Editor does not open on PET:** install Geany or Mousepad. If using an editor that returns immediately, restart AppStarter after saving.
- **Changes lost after reboot:** save your live session using the distribution's persistence tools.

### 12. Backup, reset, upgrade and removal

After creating your personal configuration, back it up:

```sh
cp ~/.config/appstarter/shortcuts.conf ~/appstarter-shortcuts.backup
```

Also back up custom icons. To restore factory defaults, close the launcher and rename the personal configuration:

```sh
mv ~/.config/appstarter/shortcuts.conf ~/.config/appstarter/shortcuts.conf.old
```

Restart; DEB recreates the default copy, while PET falls back to its bundled configuration. To upgrade, back up your settings and install the new package. To uninstall PET, use Puppy Package Manager. To uninstall DEB:

```sh
sudo apt remove appstarter-pp4mnk
```

Personal settings may remain; remove them manually only if no longer needed. Removing AppStarter does not remove the target applications.

### 13. Development, credits and license

Original AppStarter 1.2: copyright 2010 puppymartin (www.browserlinux.com). PP4MNK adaptation: expanded shortcuts, icon set, window management, bilingual help and Debian edition. The PET source header specifies GNU GPL version 2 or later. The DEB package does not include an explicit standalone license file; before redistribution, confirm licensing of the adaptation and icons, retain original notices, provide applicable source and license text, and respect third-party trademarks. No warranty is implied.

For bug reports, include distribution/version, desktop/window manager, PET or DEB edition, exact command, terminal output and a screenshot if relevant. Do not include passwords or private data. Source inspection confirms the documented mechanisms; graphical compatibility across distributions has not been independently tested for this README.

---
## Español

### 1. Presentación

AppStarter reúne las aplicaciones de uso diario en un único panel gráfico, evitando navegar por los menús del escritorio. Está adaptado originalmente a F96CE_XFCE_FUSILLI 4.7.5 y dispone de una edición Debian para antiX y otras distribuciones derivadas. Es un lanzador, no un paquete que instale las aplicaciones incluidas en la lista.

### 2. Funciones

- 42 accesos iniciales ordenados alfabéticamente, en siete columnas y seis filas.
- Iconos PNG individuales de 32 × 32 y nombres debajo; algunos son ilustraciones personalizadas, no logotipos oficiales.
- Nombres, rutas de iconos y comandos editables, con alternativas.
- Minimización automática al iniciar aplicaciones (sujeta al gestor de ventanas en PET).
- Intento de centrado de las nuevas ventanas en X11.
- Ayuda integrada en inglés y español.
- Configuración personal, programas portables y accesos web.

### 3. Ediciones y requisitos

| | PET | DEB |
|---|---|---|
| Destino | Puppy Linux / F96CE_XFCE_FUSILLI | antiX, Debian, MX Linux, Devuan, Ubuntu, Mint |
| Interfaz | Shell + GTKdialog | Python 3 + Tkinter |
| Dependencias | GTKdialog (gtkdialog, gtkdialog4 o gtkdialog3); editor de texto | python3, python3-tk, xdg-utils, wmctrl, x11-utils |
| Ventanas | Recomendados xdotool, wmctrl, xwininfo | wmctrl, xwininfo (mediante dependencias) |
| Usuario | Instalación root típica de Puppy | Usuario normal del escritorio |

El DEB es independiente de arquitectura (`all`), pero no universal. Fedora, Arch y otros sistemas requieren adaptación manual o reempaquetado. La compatibilidad fuera del entorno original es prevista, no certificada. Se recomienda X11; Wayland limita el posicionamiento de ventanas.

### 4. Instalación e inicio

**PET:** descarga `AppStarter-3.5-PP4MNK.pet`, pulsa sobre el archivo y confirma la instalación en Puppy Package Manager. Abre el programa desde el menú de utilidades o ejecuta:

```sh
/root/my-applications/bin/AppStarter
```

**DEB:** descarga `appstarter-pp4mnk_3.5-1_all.deb`, abre una terminal en su carpeta y ejecuta:

```sh
sudo apt install ./appstarter-pp4mnk_3.5-1_all.deb
appstarter
```

Si no tienes sudo, utiliza `su -` e instala como root indicando la ruta absoluta al DEB; inicia el lanzador como usuario normal. Se incluye una entrada en el menú. Instala por separado los programas que falten mediante el gestor de paquetes de tu distribución.

### 5. Uso diario

Pulsa un icono para abrir su aplicación. AppStarter se minimiza en vez de cerrarse; recupéralo desde la barra de tareas. **Edit shortcuts** abre la configuración (editor externo en PET, integrado en DEB). Guarda y cierra el editor en PET; en DEB pulsa Save / Guardar para actualizar inmediatamente. **Help / Ayuda** abre la ayuda bilingüe. **Close** cierra el lanzador, no los programas ya iniciados.

### 6. Aplicaciones iniciales

Los comandos indicados son los primeros candidatos de la edición DEB; PET puede utilizar otros. La presencia de un acceso no significa que el programa esté instalado.
| Nº | Aplicación | Utilidad | Primer comando |
|---|---|---|---|
| 1 | Archive Manager | Gestionar archivos comprimidos | `xarchiver` |
| 2 | Audacious | Reproducir música | `audacious` |
| 3 | Bluetooth | Gestionar dispositivos Bluetooth | `blueman-manager` |
| 4 | Calc | Editar hojas de cálculo | `localc` |
| 5 | Calculator | Realizar cálculos | `galculator` |
| 6 | Clipboard | Gestionar el portapapeles | `xfce4-clipman` |
| 7 | Disk Manager | Consultar y montar discos | `pmount` |
| 8 | File Sync | Sincronizar archivos | `grsync` |
| 9 | Firefox | Navegar por Internet | `/opt/Firefox-portable64/firefox-ALL-ram.sh` |
| 10 | Firewall | Configurar el cortafuegos | `gufw` |
| 11 | Geany | Editar código y texto | `geany` |
| 12 | GIMP | Editar imágenes | `gimp` |
| 13 | GParted | Gestionar particiones | `gparted` |
| 14 | Image Viewer | Ver imágenes | `ristretto` |
| 15 | Mousepad | Editar texto plano | `mousepad` |
| 16 | Network | Configurar conexiones de red | `/usr/local/apps/Connect/AppRun` |
| 17 | Opera | Navegar por Internet | `/opt/Opera-portable64/LAUNCH` |
| 18 | Package Manager | Instalar y eliminar paquetes | `synaptic` |
| 19 | PCManFM | Explorar archivos | `pcmanfm` |
| 20 | PDF Viewer | Leer documentos PDF | `evince` |
| 21 | PhoneConnect | Duplicar y controlar Android | `PhoneConnect` |
| 22 | Redshift | Ajustar la temperatura de color | `redshift-gtk` |
| 23 | Save Session | Guardar cambios de sesión live | `persist-save` |
| 24 | Screen Recorder | Grabar la pantalla | `xvidcap` |
| 25 | Screenshot | Capturar la pantalla | `tas` |
| 26 | Search Files | Buscar archivos | `catfish` |
| 27 | Slimjet | Navegar por Internet | `/opt/Slimjet-portable64/slimjet-ram-DRM-PP4MNK-modificado` |
| 28 | Software Center | Buscar e instalar software | `synaptic` |
| 29 | System Info | Consultar hardware y sistema | `hardinfo` |
| 30 | Task Manager | Supervisar procesos | `xfce4-taskmanager` |
| 31 | Telegram | Enviar mensajes | `telegram-desktop` |
| 32 | Terminal | Ejecutar comandos | `xfce4-terminal` |
| 33 | Text Search | Buscar texto en archivos | `regexxer` |
| 34 | Thunar | Explorar archivos | `thunar` |
| 35 | Thunderbird | Gestionar correo | `thunderbird` |
| 36 | TVPanel | Ver televisión por Internet | `TVPanel` |
| 37 | Video Player | Reproducir vídeos | `mpv --player-operation-mode=pseudo-gui` |
| 38 | WhatsApp | Usar mensajería | `whatsapp` |
| 39 | Wireshark | Analizar tráfico de red | `wireshark` |
| 40 | Writer | Editar documentos | `lowriter` |
| 41 | XFCE Settings | Configurar XFCE | `xfce4-settings-manager` |
| 42 | Yradio | Escuchar radio por Internet | `yradio` |

### 7. Archivos y directorios

| Elemento | Ubicación |
|---|---|

| PET ejecutable | `/root/my-applications/bin/AppStarter` |
| PET configuración inicial | `/root/my-applications/bin/AppStarter.conf` |
| DEB ejecutable | `/usr/bin/appstarter` |
| DEB configuración inicial | `/usr/share/appstarter/shortcuts.conf` |
| Configuración personal | `~/.config/appstarter/shortcuts.conf` |
| Iconos | `/usr/share/appstarter/icons/` |
| Ayuda | `/usr/share/appstarter/HELP-EN-ES.txt` |
| Entrada del menú | `/usr/share/applications/AppStarter.desktop` |

DEB respeta `XDG_CONFIG_HOME` si está definido; PET utiliza `$HOME/.config`. La configuración personal tiene prioridad. PET la crea al editar y DEB en el primer inicio.

### 8. Personalizar accesos

Cada línea que no sea un comentario tiene este formato:

```text
Nombre|ruta absoluta PNG|comando;comando alternativo
```

El primer campo es el nombre visible, el segundo el icono y el tercero los comandos. Separa alternativas con punto y coma. Se selecciona el primer ejecutable encontrado, no el primero que termine correctamente. Anteponer `@` a una URL permite abrirla en el navegador. Las líneas que empiezan por `#` son comentarios. Evita espacios iniciales y barras verticales dentro de los campos.

```text
Firefox|/usr/share/appstarter/icons/firefox.png|firefox;firefox-esr
Writer|/usr/share/appstarter/icons/writer.png|libreoffice --writer;abiword
WhatsApp|/usr/share/appstarter/icons/whatsapp.png|@https://web.whatsapp.com/
My Browser|/home/demo/.local/share/appstarter/icons/browser.png|/opt/MyBrowser/LAUNCH
```

Sustituye `/home/demo` por tu carpeta personal real. Cambia el primer campo para renombrar, el tercero para sustituir un programa y añade o elimina líneas para modificar el número de accesos. La ordenación es automática. Se pueden añadir filas, pero una lista muy larga podría superar la pantalla porque esta versión no tiene una cuadrícula con desplazamiento.

Usa `command -v firefox` o `command -v thunar` para localizar ejecutables. Prueba los comandos en terminal. PET separa argumentos por espacios y no interpreta de forma fiable las comillas del shell; DEB utiliza shlex de Python. Para comandos complejos, variables de entorno, rutas con espacios o tuberías, utiliza un script ejecutable con ruta absoluta sencilla:

```sh
#!/bin/sh
exec /opt/MyBrowser/LAUNCH "$@"
```

Guárdalo como `/home/demo/bin/my-browser`, ejecuta `chmod +x /home/demo/bin/my-browser` y utiliza esa ruta absoluta como comando. No introduzcas comandos de origen desconocido.

### 9. Personalizar iconos

Los 42 iconos se encuentran en `/usr/share/appstarter/icons/`. Se recomienda PNG transparente de 32 × 32 píxeles. Para conservar cambios durante las actualizaciones, crea una carpeta personal:

```sh
mkdir -p ~/.local/share/appstarter/icons
cp /usr/share/appstarter/icons/firefox.png ~/.local/share/appstarter/icons/
```

Sustituye el PNG copiado por el icono que prefieras y cambia el segundo campo a su ruta absoluta. No uses `~` en la ruta de configuración. PET reconoce ciertos nombres antiguos y los asocia a iconos incluidos; DEB necesita rutas de imagen reales. Si falta una imagen, DEB muestra un botón de texto y PET utiliza un icono alternativo incluido. Reinicia o recarga tras modificar imágenes. Cambiar iconos del sistema requiere root y una actualización podría sobrescribirlos.

### 10. Adaptar a otros escritorios y sistemas live

Sustituye los programas por los disponibles en tu distribución: por ejemplo, `rox` como gestor de archivos, `xterm` como terminal o `synaptic` como gestor de paquetes. Save Session usa `save2flash` en PET y `persist-save;save2flash` en DEB. Comprueba el comando de persistencia correcto para tu sistema live: el lanzador no implementa por sí mismo la persistencia. En instalaciones convencionales puedes sustituir ese acceso. Los programas que requieren administración deben utilizar el mecanismo de autenticación de la distribución; AppStarter no eleva privilegios automáticamente.

Para crear accesos de escritorio o atajos de teclado, utiliza el ejecutable indicado en la tabla. Configura el atajo en XFCE o tu gestor de ventanas. Para iniciar automáticamente, copia la entrada desktop a `~/.config/autostart/` si tu escritorio admite esa convención.

### 11. Centrado de ventanas y resolución de problemas

El asistente de centrado observa nuevas ventanas X11 durante unos 15 segundos, busca las pertenecientes al proceso iniciado o sus descendientes y solicita moverlas al centro del área de trabajo actual. Omite ventanas maximizadas, a pantalla completa, docks y pantallas de presentación cuando puede detectarlas. Las ventanas existentes, reutilización de procesos del navegador, arranque lento, falta de datos PID, varios monitores y Wayland pueden impedir el centrado. No fuerza la posición continuamente.

- **No inicia:** ejecuta desde terminal y revisa dependencias. En DEB prueba `python3 -m tkinter`; en PET, `command -v gtkdialog gtkdialog4 gtkdialog3`.
- **Programa no encontrado:** comprueba el comando con `command -v`, instala la aplicación o modifica el acceso. Si el programa inicia y falla después, puede no aparecer aviso.
- **No se minimiza:** en PET comprueba `command -v xdotool wmctrl`; en DEB revisa el gestor de ventanas y la barra de tareas.
- **No se centra:** comprueba `command -v wmctrl xwininfo xprop` y `wmctrl -l`; verifica que usas X11. La ausencia de estas herramientas no impide el lanzamiento normal.
- **Icono incorrecto:** revisa la ruta absoluta PNG y recarga; mantén dimensiones uniformes.
- **No abre el editor PET:** instala Geany o Mousepad. Si el editor devuelve el control inmediatamente, reinicia AppStarter tras guardar.
- **Cambios perdidos al reiniciar:** guarda la sesión live con las herramientas de persistencia de tu distribución.

### 12. Copias de seguridad, restauración, actualización y desinstalación

Una vez creada la configuración personal, realiza una copia:

```sh
cp ~/.config/appstarter/shortcuts.conf ~/appstarter-shortcuts.backup
```

Guarda también los iconos personalizados. Para recuperar los valores originales, cierra el lanzador y renombra la configuración personal:

```sh
mv ~/.config/appstarter/shortcuts.conf ~/.config/appstarter/shortcuts.conf.old
```

Reinicia: DEB recrea la copia inicial y PET utiliza la configuración incluida. Para actualizar, guarda una copia de tus ajustes e instala el nuevo paquete. Para desinstalar PET utiliza Puppy Package Manager. Para desinstalar DEB:

```sh
sudo apt remove appstarter-pp4mnk
```

Los ajustes personales pueden permanecer; elimínalos manualmente solo si ya no los necesitas. Desinstalar AppStarter no elimina las aplicaciones que abre.

### 13. Desarrollo, créditos y licencia

AppStarter 1.2 original: copyright 2010 puppymartin (www.browserlinux.com). Adaptación PP4MNK: ampliación de accesos, iconos, gestión de ventanas, ayuda bilingüe y edición Debian. La cabecera del código PET especifica GNU GPL versión 2 o posterior. El paquete DEB no contiene un archivo de licencia independiente explícito; antes de redistribuir, confirma la licencia de la adaptación y los iconos, conserva los avisos originales, proporciona el código fuente y texto de licencia aplicables y respeta las marcas de terceros. Sin garantía implícita.

Para informar de errores, indica distribución y versión, escritorio/gestor de ventanas, edición PET o DEB, comando exacto, salida de terminal y una captura si procede. No incluyas contraseñas ni datos privados. Se han revisado los paquetes para documentar sus mecanismos; no se ha realizado una prueba gráfica independiente en todas las distribuciones para este README.
