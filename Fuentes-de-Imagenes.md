# Fuentes de imágenes

Desde aquí puedes añadir, eliminar y gestionar las carpetas que WMM usa para buscar imágenes. Cada carpeta se muestra con sus subcarpetas (si la recursividad está activada) y puedes controlar cuáles están activas.
En los procesos y funcionalidades de esta sección **nunca se eliminan del disco las carpetas o imágenes originales.** Solo se eliminan de la caché sus referencias en la biblioteca y sus **miniaturas**.

### Botón "Añadir origen"
Abre un diálogo para seleccionar una carpeta del sistema. Al seleccionarla:

- **Carpeta con subcarpetas**: marca la casilla *"Incluir subcarpetas (Recursivo)"* si quieres que WMM también busque imágenes dentro de todas las subcarpetas.
- **Carpeta sin subcarpetas**: deja la casilla sin marcar para indexar solo las imágenes de la carpeta raíz.
- Al hacer clic en **"Añadir"**, la carpeta se registra en la lista de orígenes, pero **no se escanea inmediatamente**. Queda preparada para ser procesada.
- Las miniaturas se generarán y la carpeta se indexará durante la **siguiente sincronización**, que puede ser:
  - Al hacer clic en el botón **"Re-sincronizar"**.
  - Al abrir el panel de control en una nueva sesión.
  - Al forzar una **"Sincronizar Biblioteca"** desde el menú del applet.
  - Al iniciar el motor.
- Hasta que ocurra una de estas acciones, la carpeta aparecerá en la lista pero no verás sus imágenes en la galería.

### Botón "Eliminar origen"
Elimina la carpeta seleccionada **de la biblioteca de imágenes.** Se muestra un diálogo de confirmación antes de la eliminación. Si aceptas:

- La carpeta desaparece de la lista de orígenes.
- **Las miniaturas no se eliminan inmediatamente.** Permanecen en la caché hasta que se realice una limpieza. Puedes eliminarlas de tres formas:
  - Manualmente: haciendo clic derecho sobre la carpeta (o subcarpeta) y seleccionando **"Eliminar caché"**.
  - Automáticamente: al hacer clic en el botón **"Re-sincronizar"** (el motor detecta que el origen ya no existe y limpia su caché).
  - Automáticamente: durante un ciclo de mantenimiento (sincronización de biblioteca desde el applet o al iniciar el motor).

### Botón "Re-sincronizar"
Vuelve a escanear todos los orígenes de imágenes y actualiza la biblioteca. Debes usar este botón cuando:

- **Añades o eliminas imágenes** manualmente dentro de las carpetas de WMM.
- **Cambias el nombre o la estructura** de las subcarpetas.
- Quieres **regenerar las miniaturas** después de mover o modificar imágenes.

Durante la sincronización, WMM recorre todas las carpetas activas, detecta nuevas imágenes, **elimina las miniaturas** de las que ya no existen y actualiza la galería de miniaturas. Al finalizar, recibirás una notificación con un resumen de los cambios.

### Navegación por el árbol de carpetas

#### Doble clic en una carpeta
Abre la carpeta con el gestor de archivos del sistema para que puedas ver su contenido directamente.

#### Clic derecho en una carpeta padre
Muestra un menú contextual con estas opciones:

- **Activar/Desactivar carpeta**: si se desactiva, la carpeta y todas sus subcarpetas dejarán de aparecer en la galería de miniaturas. Las imágenes no se incluirán en la presentación de diapositivas. Útil para ocultar temporalmente una carpeta sin eliminarla.
- **Activar/Desactivar todas las subcarpetas**: aplica el mismo estado (activo o inactivo) a todas las subcarpetas de la carpeta seleccionada. Ideal para gestionar carpetas con muchas subcarpetas de una sola vez.
- **Eliminar caché de la carpeta**: esta opción **solo aparece si la carpeta ha sido previamente desactivada**. Elimina las **miniaturas** asociadas para liberar espacio.

#### Clic derecho en una subcarpeta
Muestra un menú contextual con estas opciones:

- **Activar/Desactivar subcarpeta**: controla si las imágenes de esta subcarpeta específica se muestran en la galería y se incluyen en la presentación.
- **Eliminar caché de la subcarpeta**: elimina las **miniaturas** de esta subcarpeta específica.

### Activar/Desactivar recursividad
La columna *"Recursivo"* en el árbol de carpetas muestra un interruptor para cada carpeta padre. Cuando está **activado**, WMM indexa todas las subcarpetas dentro de este origen. Cuando está **desactivado**, solo indexa las imágenes de la carpeta raíz, ignorando las subcarpetas.

Si activas la recursividad, el árbol de carpetas se expande automáticamente para mostrar las subcarpetas activas. Si la desactivas, las subcarpetas no desaparecerán inmediatamente. El cambio se hará efectivo en la siguiente sincronización (al hacer clic en "Re-sincronizar", reabrir el panel, forzar una sincronización de biblioteca o en el siguiente inicio del motor). Hasta entonces, las subcarpetas permanecerán en la galería y en la presentación.

---

[Volver a Ayuda en castellano](Caastellano)