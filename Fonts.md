# Fonts d'imatges

Des d'aquí pots afegir, eliminar i gestionar les carpetes que WMM usa per buscar imatges. Cada carpeta es mostra amb les seves subcarpetes (si la recursivitat està activada) i pots controlar quines estan actives.
En els processos i funcionalitats d'aquesta secció **mai s'eliminen del disc les carpetes o imatges originals.** Només s'eliminen de la memòria cau les seves referències a la biblioteca i les seves **miniatures**.

### Botó "Afegir origen"
Obre un diàleg per seleccionar una carpeta del sistema. En seleccionar-la:

- **Carpeta amb subcarpetes**: marca la casella *"Incloure subcarpetes (Recursiu)"* si vols que WMM també busqui imatges dins de totes les subcarpetes.
- **Carpeta sense subcarpetes**: deixa la casella sense marcar per indexar només les imatges de la carpeta arrel.
- En fer clic a **"Afegir"**, la carpeta es registra a la llista d'orígens, però **no s'escaneja immediatament**. Queda preparada per ser processada.
- Les miniatures es generaran i la carpeta s'indexarà durant la **següent sincronització**, que pot ser:
  - En fer clic al botó **"Re-sincronitzar"**.
  - En obrir el panell de control en una nova sessió.
  - En forçar una **"Sincronitzar Biblioteca"** des del menú de l'applet.
  - En iniciar el motor.
- Fins que passi una d'aquestes accions, la carpeta apareixerà a la llista però no veuràs les seves imatges a la galeria.

### Botó "Eliminar origen"
Elimina la carpeta seleccionada **de la biblioteca d'imatges.** Es mostra un diàleg de confirmació abans de l'eliminació. Si acceptes:

- La carpeta desapareix de la llista d'orígens.
- **Les miniatures no s'eliminen immediatament.** Romanen a la memòria cau fins que es faci una neteja. Pots eliminar-les de tres formes:
  - Manualment: fent clic dret sobre la carpeta (o subcarpeta) i seleccionant **"Eliminar memòria cau"**.
  - Automàticament: en fer clic al botó **"Re-sincronitzar"** (el motor detecta que l'origen ja no existeix i neteja la seva memòria cau).
  - Automàticament: durant un cicle de manteniment (sincronització de biblioteca des de l'applet o en iniciar el motor).

### Botó "Re-sincronitzar"
Torna a escanejar tots els orígens d'imatges i actualitza la biblioteca. Has d'usar aquest botó quan:

- **Afegeixes o elimines imatges** manualment dins de les carpetes de WMM.
- **Canvies el nom o l'estructura** de les subcarpetes.
- Vols **regenerar les miniatures** després de moure o modificar imatges.

Durant la sincronització, WMM recorre totes les carpetes actives, detecta noves imatges, **elimina les miniatures** de les que ja no existeixen i actualitza la galeria de miniatures. En finalitzar, rebràs una notificació amb un resum dels canvis.

### Navegació per l'arbre de carpetes

#### Doble clic en una carpeta
Obre la carpeta amb el gestor de fitxers del sistema perquè puguis veure el seu contingut directament.

#### Clic dret en una carpeta pare
Mostra un menú contextual amb aquestes opcions:

- **Activar/Desactivar carpeta**: si es desactiva, la carpeta i totes les seves subcarpetes deixaran d'aparèixer a la galeria de miniatures. Les imatges no s'inclouran a la presentació de diapositives. Útil per ocultar temporalment una carpeta sense eliminar-la.
- **Activar/Desactivar totes les subcarpetes**: aplica el mateix estat (actiu o inactiu) a totes les subcarpetes de la carpeta seleccionada. Ideal per gestionar carpetes amb moltes subcarpetes d'una sola vegada.
- **Eliminar memòria cau de la carpeta**: aquesta opció **només apareix si la carpeta ha estat prèviament desactivada**. Elimina les **miniatures** associades per alliberar espai.

#### Clic dret en una subcarpeta
Mostra un menú contextual amb aquestes opcions:

- **Activar/Desactivar subcarpeta**: controla si les imatges d'aquesta subcarpeta específica es mostren a la galeria i s'inclouen a la presentació.
- **Eliminar memòria cau de la subcarpeta**: elimina les **miniatures** d'aquesta subcarpeta específica.

### Activar/Desactivar recursivitat
La columna *"Recursiu"* a l'arbre de carpetes mostra un interruptor per a cada carpeta pare. Quan està **activat**, WMM indexa totes les subcarpetes dins d'aquest origen. Quan està **desactivat**, només indexa les imatges de la carpeta arrel, ignorant les subcarpetes.

Si actives la recursivitat, l'arbre de carpetes s'expandeix automàticament per mostrar les subcarpetes actives. Si la desactives, les subcarpetes no desapareixeran immediatament. El canvi es farà efectiu en la següent sincronització (en fer clic a "Re-sincronitzar", reobrir el panell, forçar una sincronització de biblioteca o en el següent inici del motor). Fins llavors, les subcarpetes romandran a la galeria i a la presentació.

---

[Tornar a Ajuda en català](Catala)