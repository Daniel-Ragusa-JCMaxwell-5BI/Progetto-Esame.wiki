### Generalità

Il gioco richiamerà i classici giochi platoform a scorrimento orizzontale.
Esso deve avere un'interfaccia utente piuttosto intuibile ed orientamento alla personalizzazione, per quanto possibile, del gioco stesso. Il gioco dev'essere in grado di possedere un personaggio in grado di muoversi con la maggior responsività possibile, in maniera tale da garantire fluidità durante il gioco.

# Deve dunque possedere:
• Un menù iniziale dal quale è possibile andare a visualizzare i comandi, i settaggi, iniziare il gioco ed uscire dal game.
• Una schermata e/o un menù dedicato ad ogni attività sopracitata.

Tutte le attività verranno svolte all'interno dell'IDE Unity3D, funzione 2D.
L'IDE possiede diverse funzioni ed una documentazione online la quale aiuta il programmatore.

# Altri importanti strumenti integrati e non ma utilizzati sono:
• Animator: interfaccia integrata in Unityin grado di facilitare l'uso e la creazione di animazioni.
• MonoDevelop: software integrato in Unity e piuttosto leggero, a confronto di altri quali VisualBasic, che fornisce un appoggio alla documentazione stessa e alla programmazione in generale. Sia essa in C# o JavaScript.
• Piskelapp: software gratuito online per disegnare e colorare/ricolorare gli sprite.

# Per una maggiore professionalità ed ordine, all'interno della cartella di progetto vi saranno le seguenti sottocartelle:
• Animations: contenete tutte le animazioni dei personaggi.
• Images: contenete tutte le immagini, siano esse .jpg o .png, utilizzate o utilizzabili.
• Scenes: contenente tutte le scene, potendole così richiamare nel "build settings", strumento per rendere le scene richiamabili.
• Scripts: contente tutti gli sprite nominati in maniera significativa.
• Sprites: contenente tutti gli sprite 2D utili al gioco.


### Tempo stimato alla conclusione 300h di cui:

• Creare idee realizzabili: 5h.
• Apprendimento: 45h.
• Sviluppo parte grafica (disegno e colorazione sprite): 50h.
• Creazione dei principali script: 50h.
• Risoluzione bug e script aggiuntivi: 50h.
<br>



La chat in considerazione deve essere in grado di far comunicare più persone, quindi le azioni principali che dovrà compiere sono l’accesso ad essa da parte degli utenti che si accreditano alla chat, la possibilità di inviare un messaggio, la possibilità di salvare il messaggio sulla chat. Gli elementi principali che vanno a comporre la chat sono:

Un’area che ci permette di fare l’accesso, e di inserire il nickname;
Un’area che ci permette di inserire il testo e comunicare con il resto della “comunità” quindi in quell’area tutti gli utenti possono inserire il testo;
Un’area dedicata al salvataggio che ci permetta visualizzare i messaggi;
Tutte le attività per la realizzazione dell’applicazione si svolgeranno su App Inventor il sistema nel suo complesso si divide in 3 finestre principali:

l’editor delle viste(Designer);
l’interfaccia di sviluppo (blocchi);
l’emulatore.
L’architettura della nostra applicazione è composta da elementi visibili ed elementi non visibili:

degli elementi sono necessari per avere un area dove si va ad inserire il testo, verrà utilizzata una casella di testo che ci permette di digitare il testo che si vuole condividere sulla chat e un pulsante che ci permette di inviarlo.
Un elemento non visibile come l’orologio ci serve per andare a inserire la velocità con cui si aggiorna la nostra applicazione.
Degli elementi che ci permettono di inserire il nickname.
Degli elementi non visibili che memorizza dati per un applicazione, se in applicazione imposta il valore di una variabile e poi l’utente chiude l’applicazione il valore di quella variabile non verrà ricordato al prossimo avvio dell’applicazione.
Il tinydb è un archivio persistente locale per l’applicazione, i dati memorizzati saranno disponibili ogni volta che l’applicazione viene avviata, è utilizzata per memorizzare il testo della chat.
Il tinywebdb archivio persistente è un altro componente non visibile che comunica con un servizio web per memorizzare e recuperare informazioni, viene utilizzato per memorizzare il testo inviato e renderlo disponibile agli altri utenti della chat. 
