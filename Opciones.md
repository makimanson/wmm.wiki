# Opciones

Para abrir el panel de control, haz clic derecho en el icono de WMM en el panel y selecciona **Ajustes de WMM**.

## Opciones

Aquí encontrarás las opciones generales de WMM. Cambia el fondo al inicio, elige el modo de aspecto, efectos de imagen, color de fondo y controla la presentación de diapositivas. Cada cambio se refleja en tiempo real en los monitores virtuales de la sección **Monitores**.

### Icono Reiniciar
Reinicia completamente el motor y el panel de control. Útil si el motor deja de responder.

### Icono Visor de Logs
Abre el visor de logs de depuración en una ventana independiente. Muestra toda la actividad del motor y del panel en tiempo real.

### Cambiar fondo al inicio
Si está **activado**, el motor selecciona nuevas imágenes y regenera el fondo desde cero al encender el ordenador.
Si está **desactivado**, se conserva la última composición guardada (ideal si te gusta cómo lo dejaste y no quieres cambios inesperados).

### Distribución
Activa o desactiva el **Modo Distribuido (Spanned)**. Cuando está activo, se utiliza una única imagen panorámica que se extiende por todos los monitores a la vez.
Solo disponible si hay más de un monitor activo.

### Relación de aspecto
Controla cómo se ajusta la imagen dentro de cada monitor:

- **Escalado**: La imagen se reduce o amplía para llenar el monitor completamente **sin deformarla**. Si la imagen no ocupa todo el monitor, el espacio restante se rellena con el color o efecto de fondo seleccionado.
- **Zoom**: La imagen se escala para cubrir todo el monitor. Si la imagen y el monitor tienen proporciones diferentes, se recortan las partes sobrantes.
- **Estirado**: La imagen se deforma para ajustarse exactamente al tamaño del monitor.

### Efecto de imagen
Aplica un efecto visual sobre la imagen de cada monitor:

- **Ninguno**: Sin efecto.
- **Sepia**: Aplica un tono envejecido y marrón a la imagen.
- **Blanco y Negro**: Convierte la imagen a escala de grises, eliminando los colores.

### Efecto de fondo
Rellena el espacio restante cuando la imagen no cubre completamente el monitor (solo visible en modo Escalado). Tienes dos opciones:

- **Desenfoque**: Toma la propia imagen, la desenfoca y la usa como fondo, creando un efecto de continuidad.
- **Color**: Utiliza el color sólido o degradado que hayas seleccionado en la opción "Color de fondo".

### Color de fondo
Define el color del espacio restante cuando se usa el modo Escalado o cuando un monitor no tiene imagen asignada. Tienes tres opciones:

- **Color sólido**: Un color plano único. Puedes elegirlo con el selector de color.
- **Degradado Horizontal**: Un degradado de dos colores de izquierda a derecha.
- **Degradado Vertical**: Un degradado de dos colores de arriba a abajo.

### Presentación de diapositivas
Activa o desactiva el cambio automático de imágenes. Cuando está activado, el motor cambia las imágenes de fondo según la frecuencia y el modo configurados.

### Frecuencia máxima
Establece el límite máximo (en minutos) para el intervalo de rotación. El control deslizante del menú del applet se ajusta a este valor.

### Rotación cada
Define cada cuántos minutos el motor esperará entre cambios de fondo.

### Modo de rotación
Controla cómo cambian las imágenes los monitores durante la presentación:

- **Sync**: Todos los monitores cambian a la vez, tomando una imagen del mismo *preset* o de la biblioteca general.
- **Async**: Cada monitor cambia de forma independiente, por turnos.

**Comportamiento con Favoritos activados:**
- Si **"Solo Favoritos"** está activado en el menú del applet o en la sección **Favoritos**, la presentación usará exclusivamente imágenes de tus **Favoritos**.
- Si el modo **Sync** está activo, la rotación solo usará presets guardados, ignorando el resto de la biblioteca.
- Si el modo **Async** está activo, la rotación solo usará favoritos guardados, ignorando el resto de la biblioteca.

---

[Volver a Ayuda en castellano](Castellano)