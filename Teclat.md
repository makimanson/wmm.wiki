# Dreceres de teclat

Per forçar la rotació de fons de pantalla sense usar el ratolí, pots configurar una drecera de teclat personalitzada al teu escriptori. WMM inclou un petit script preparat per a aquest propòsit.

## A Cinnamon

1.  Obre **Configuració del sistema → Teclat → Dreceres de teclat**.
2.  Fes clic a **Afegeix una drecera personalitzada**.
3.  Anomena-la **"WMM - Canviar fons"**.
4.  Al camp **Ordre**, introdueix:

    `bash -c "bash $HOME/.local/share/cinnamon/applets/wmm@maki/wmm_platform/shell/cinnamon/wmm-next.sh"`

5.  Assigna la combinació de tecles que prefereixis (per exemple, `Ctrl+Alt+N`).
6.  Fes clic a **Accepta** i prova la drecera.

## A GNOME

1.  Obre **Configuració → Teclat → Dreceres personalitzades**.
2.  Fes clic a **"+"** per afegir-n'hi una de nova.
3.  Anomena-la **"WMM - Canviar fons"**.
4.  Al camp **Ordre**, introdueix:

    `bash -c "bash $HOME/.local/share/gnome-shell/extensions/wmm@maki/wmm_platform/shell/gnome/wmm-next.sh"`

5.  Assigna la combinació de tecles que prefereixis (per exemple, `Ctrl+Alt+N`).
6.  Tanca la finestra i prova la drecera.

**Nota:** L'script `wmm-next.sh` s'instal·la automàticament amb WMM i hauria de tenir els permisos d'execució correctes. Si la drecera no funciona, assegura't que l'script és executable:

    **A Gnome**

    `chmod +x ~/.local/share/gnome-shell/extensions/wmm@maki/wmm_platform/shell/gnome/wmm-next.sh   # per a GNOME`

    **A Cinnamon**

    `chmod +x ~/.local/share/cinnamon/applets/wmm@maki/wmm_platform/shell/cinnamon/wmm-next.sh # per a Cinnamon`

---

[Tornar a Ajuda en català](Catala)