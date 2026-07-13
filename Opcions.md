# Opcions

Per obrir el panell de control, fes clic dret a la icona de WMM al panell i selecciona **Configuració de WMM**.

## Opcions

Aquí trobaràs les opcions generals de WMM. Canvia el fons a l'inici, tria el mode d'aspecte, efectes d'imatge, color de fons i controla la presentació de diapositives. Cada canvi es reflecteix en temps real als monitors virtuals de la secció **Pantalles**.

### Icona Reiniciar
Reinicia completament el motor i el panell de control. Útil si el motor deixa de respondre.

### Icona Visor de Logs
Obre el visor de logs de depuració en una finestra independent. Mostra tota l'activitat del motor i del panell en temps real.

### Canviar fons a l'inici
Si està **activat**, el motor selecciona noves imatges i regenera el fons des de zero en encendre l'ordinador.
Si està **desactivat**, es conserva l'última composició guardada (ideal si t'agrada com ho has deixat i no vols canvis inesperats).

### Distribució
Activa o desactiva el **Mode Distribuït (Spanned)**. Quan està actiu, s'utilitza una única imatge panoràmica que s'estén per tots els monitors alhora.
Només disponible si hi ha més d'un monitor actiu.

### Relació d'aspecte
Controla com s'ajusta la imatge dins de cada monitor:

- **Escalat**: La imatge es redueix o s'amplia per omplir el monitor completament **sense deformar-la**. Si la imatge no ocupa tot el monitor, l'espai restant s'omple amb el color o efecte de fons seleccionat.
- **Zoom**: La imatge s'escala per cobrir tot el monitor. Si la imatge i el monitor tenen proporcions diferents, es retallen les parts sobrants.
- **Estirat**: La imatge es deforma per ajustar-se exactament a la mida del monitor.

### Efecte d'imatge
Aplica un efecte visual sobre la imatge de cada monitor:

- **Cap**: Sense efecte.
- **Sèpia**: Aplica un to envellit i marró a la imatge.
- **Blanc i Negre**: Converteix la imatge a escala de grisos, eliminant els colors.

### Efecte de fons
Omple l'espai restant quan la imatge no cobreix completament el monitor (només visible en mode Escalat). Tens dues opcions:

- **Desenfocament**: Agafa la pròpia imatge, la desenfoca i la fa servir com a fons, creant un efecte de continuïtat.
- **Color**: Utilitza el color sòlid o degradat que hagis seleccionat a l'opció "Color de fons".

### Color de fons
Defineix el color de l'espai restant quan s'usa el mode Escalat o quan un monitor no té imatge assignada. Tens tres opcions:

- **Color sòlid**: Un color pla únic. Pots triar-lo amb el selector de color.
- **Degradat Horitzontal**: Un degradat de dos colors d'esquerra a dreta.
- **Degradat Vertical**: Un degradat de dos colors de dalt a baix.

### Presentació de diapositives
Activa o desactiva el canvi automàtic d'imatges. Quan està activat, el motor canvia les imatges de fons segons la freqüència i el mode configurats.

### Freqüència màxima
Estableix el límit màxim (en minuts) per a l'interval de rotació. El control lliscant del menú de l'applet s'ajusta a aquest valor.

### Rotació cada
Defineix cada quants minuts el motor esperarà entre canvis de fons.

### Mode de rotació
Controla com canvien les imatges els monitors durant la presentació:

- **Sync**: Tots els monitors canvien alhora, prenent una imatge del mateix *preset* o de la biblioteca general.
- **Async**: Cada monitor canvia de forma independent, per torns.

**Comportament amb Preferits activats:**
- Si **"Només Preferits"** està activat al menú de l'applet o a la secció **Preferits**, la presentació usarà exclusivament imatges dels teus **Preferits**.
- Si el mode **Sync** està actiu, la rotació només usarà presets guardats, ignorant la resta de la biblioteca.
- Si el mode **Async** està actiu, la rotació només usarà preferits guardats, ignorant la resta de la biblioteca.

---

[Tornar a Ajuda en català](Catala)