# Atajos de teclado

Para forzar la rotación de fondos de pantalla sin usar el ratón, puedes configurar un atajo de teclado personalizado en tu escritorio. WMM incluye un pequeño script listo para este propósito.

## En Cinnamon

1.  Abre **Configuración del sistema → Teclado → Atajos de teclado**.
2.  Haz clic en **Añadir atajo personalizado**.
3.  Nómbralo **"WMM - Cambiar fondo"**.
4.  En el campo **Comando**, introduce:

    `bash -c "bash $HOME/.local/share/cinnamon/applets/wmm@maki/wmm_platform/shell/cinnamon/wmm-next.sh"`

5.  Asigna la combinación de teclas que prefieras (por ejemplo, `Ctrl+Alt+N`).
6.  Haz clic en **Aceptar** y prueba el atajo.

## En GNOME

1.  Abre **Configuración → Teclado → Atajos personalizados**.
2.  Haz clic en **"+"** para añadir uno nuevo.
3.  Nómbralo **"WMM - Cambiar fondo"**.
4.  En el campo **Comando**, introduce:

    `bash -c "bash $HOME/.local/share/gnome-shell/extensions/wmm@maki/wmm_platform/shell/gnome/wmm-next.sh"`

5.  Asigna la combinación de teclas que prefieras (por ejemplo, `Ctrl+Alt+N`).
6.  Cierra la ventana y prueba el atajo.

**Nota:** El script `wmm-next.sh` se instala automáticamente con WMM y debería tener los permisos de ejecución correctos. Si el atajo no funciona, asegúrate de que el script es ejecutable:

    **En Gnome**

    `chmod +x ~/.local/share/gnome-shell/extensions/wmm@maki/wmm_platform/shell/gnome/wmm-next.sh   # para GNOME`

    **En Cinnamon**

    `chmod +x ~/.local/share/cinnamon/applets/wmm@maki/wmm_platform/shell/cinnamon/wmm-next.sh # para Cinnamon`

---

[Volver a Ayuda en castellano](Castellano)