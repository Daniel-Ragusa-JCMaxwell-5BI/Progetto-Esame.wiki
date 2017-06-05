# Giocatore
• Il giocatore sarà soltanto uno in quanto il gioco è stato pensato e sviluppato per essere in single player. <br>
• L'utente dovrà guidare il protagonista di gioco attraverso diversi livelli di gioco a difficoltà crescente. <br>
• Con il tasto sinistro del mouse avrà la possibilità di lanciare dei coltelli. <br>
• Con la barra spaziatrice avrà la possibilità di saltare. <br>
• Con le frecce direzionali (destra e sinistra) potrà muoversi liberamente per il livello. <br>
• Durante il gioco dovrà affrontare diverse insidie quali nemici, trabocchetti e quant'altro <br>

<hr>

# Nemici
• Generalmente parlando, i nemici dovranno ostacolare il giocatore nel migliore dei modi. <br>
• I nemici dovranno attaccare soltanto da una certa distanza dal giocatore. <br>
• I nemici dovranno essere feriti lanciando i coltelli o colpendoli in testa con un salto. 

### Uccelli
• Gli uccelli dovranno attaccare dall'alto il protagonista andandogli addosso con lo scopo di ferirlo. <br>
• Dovranno essere dotati di animazione.

### Cavalieri
• I cavalieri dovranno attaccare il protagonista mediante colpi corpo a corpo. <br>
• Dovranno essere dotati di animazione.

### Drago
• Il drago dovrà essere il "Boss" del primo livello di gioco. <br>
• Il drago dovrà avere una vita maggiore rispetto agli altri nemici. <br>
• Il drago dovrà sparare "proiettili" di fuoco verso il giocatore. <br>
• Dovrà essere dotati di animazione.

<hr>

# Ambientazione di gioco

### Nuvole
• Le nuvole dovranno essere lo sfondo principale e, dunque, sempre presente. <br>
• Le nuvole dovranno muoversi nel senso opposto rispetto al giocatore dando una sensazione di tridimensionalità. 

### Blocchi rossi
• I blocchi rossi dovranno essere il principale ground di gioco sul quale l'utente potrà tranquillamente camminare, saltare, posare, etc.

### Blocchi gialli
• I blocchi gialli dovranno essere parte di ground scriptato in maniera tale da muoversi più o meno velocemente fungendo da piattaforme.

### Blocchi verdi
• I blocchi verdi dovranno essere parte di ground scriptato in maniera tale da danneggiare il giocatore laddove ci salga sopra anche solo per un breve periodo. <br>
• Il danno arrecato dovrà ripetersi in un lasso di tempo in relazione al tempo di reazione del giocatore. <br>
• Il danno arrecato potrà variare in base alla tonalità di verde.

<hr>

# Scripts
• Gli scripts possono essere divisi in tre livelli di difficoltà crescente: facile, medio, difficile.
• Venti scripts totali.

### Facile [9] 
• **CommandsGame**<br>
• **CreditsScene** <br>
• **ExitCommands**<br>
• **PlotNoChoice**<br>
• **PlotYesChoice**<br>
• **StartScene**<br>
• **StartLevel**<br>

Tutti i summenzionati scripts servono a passare da una scena all'altra, permettendo all'utente di muoversi liberamente all'interno del videogioco. <br>

• **ExitGame**: scripts che permette di uscire dal gioco, terminando il .exe. <br>

### Medio [3]
• **PlayerMovement**: Script che gestisce i movimenti del giocatore permettendogli di muoversi liberamente nei vari livelli di gioco, andando avanti ed indietro tramite l'uso delle frecce direzionali e di saltare tramite l'uso della barra spaziatrice. Viene inoltre gestita la responsività dei comandi, la velocità di movimento e la potenza del salto. <br>
• **CameraBehaviour**: Script che gestisce il movimento della camera, essa infatti dovrà seguire il giocatore in maniera tale da dare una visione del gioco fluida e non noiosa. Viene inoltre gestito il ritardo dell'operazione. <br>
• **ParallaxBackground**: Script che gestisce il background del gioco, in questo caso le nuvole, in maniera tale che questo si muova nel senso opposto rispetto al giocatore creando un effetto tridimensionale.

### Difficile [3]
• **BulletBehaviour**: Script che gestisce i "proiettili" del gioco, ossia tutti quegli oggetti che possono essere lanciati dal personaggio o dai nemici. Gestisce dunque la creazione di oggetti e la loro distruzione, in quanto se un oggetto toccherà un corpo rigido si distruggerà. <br>
• **MonsterBehaviour**: Script che gestisce l'attacco dei nemici del gioco, generalmente chiamati mostri. Essi infatti dovranno attaccare il bersaglio solo in determinate circostanze e non potranno attaccarlo entro certi limiti di tempi in maniera tale da dare all'utente il tempo di reagire. <br>
• **PlayerAttack**: Script che gestisce l'attacco del personaggio principale del gioco, gestendo il tempo d'attesa tra un attacco e l'altro, la loro direzione, etc.

<hr>

# Animazioni
• **Main_Character_AnimationMovement**: Animazione che gestisce il movimento che il personaggio principale compie durante la cammina. Viene anche gestito l'inizio e la fine dell'animazione stessa, ossia quando essa deve iniziare e quando essa deve finire. <br>
• **Main_Character_Jump**: Animazione che gestisce il movimento che il personaggio principale compie durante il salto. Anche qua viene gestito quando deve iniziare e quando deve finire. <br>
• **Enemy_Uccello_BasicMovement**: Animazione che gestisce il movimento che il nemico "Uccello" possiede. <br>
• **Enemy_Cavaliere_BasicMovement**: Animazione che gestisce il movimento che il nemico "Cavaliere" possiede. <br>
• **Enemy_Draghetto_BasicMovement**: Animazione che gestisce il movimento che il nemico "Draghetto" possiede.

<hr>

# Scene
• **Progetto Esame**: Scena contenente la schermata di gioco.<br>
• **Death Scene** : Scena che viene richiamata quando il personaggio perde la vita.<br>
• **Star Game** : Scena contenente il menù iniziale dove sarà possibile cliccare vari bottoni per spostarsi tra le vare 
    scene di gioco.<br>
•**Credits** : Scena contenente tutti i crediti di gioco ovvero i vari riconoscimenti.<br>
•**Commands** : Scena contenente i vari comandi  per controllare il player durante il gioco.<br>