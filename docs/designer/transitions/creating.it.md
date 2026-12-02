# Creare una Transizione

Le transizioni collegano gli stati e definiscono le condizioni in base alle quali l'automa si sposta da uno stato all'altro.

---

## Aggiungere una transizione

1. Fai clic su **New Transition** nella barra laterale sinistra. Il pannello di configurazione si apre sulla destra, con i campi vuoti.
2. Nella sezione **Metadata**, scegli l'**Input State** (da dove parte la transizione) e l'**Output State** (dove arriva). Le opzioni sono gli stati dell'automa corrente.

La transizione compare nel canvas appena sono impostati entrambi gli stati. Da lì in poi il pannello salva da solo ogni modifica: non c'è un pulsante di salvataggio.

![Nuova transizione nel canvas](../../images/designer/transitions/new_transition.png)
/// caption
Fig.1 - Una nuova transizione da waitingIdle a relocated, con il suo pannello di configurazione
///

Per rinunciare prima che la transizione compaia, fai clic su **×** nell'intestazione del pannello. Non viene aggiunto niente.

!!! note
    Una transizione può avere lo stesso stato sia come input sia come output. Questo crea un **self-loop**, disegnato come un piccolo anello sullo stato: l'automa rimane in quello stato finché non si verifica una condizione diversa.

---

## Configurare la transizione

Il pannello ha tre sezioni:

| Sezione | Contenuto | Vedi |
|---|---|---|
| **Metadata** | Stato di input e di output; **Metric Value** e **Ignore Min Wait** (Transition) oppure **Target Min Wait** (TransitionNew) | [Metric Value e Clock](metric_clocks.md) |
| **Clocks** | Vincoli sui clock e reset dei clock | [Metric Value e Clock](metric_clocks.md) |
| **Parameters** | **Target File**, **Target Automaton** e le variabili passate all'automa figlio | [Istanziare automi figli](transition_new.md) |

Mentre il pannello salva una modifica, in alto a destra nel canvas compare **Applying changes…**. Per annullare una modifica, premi **Ctrl+Z**, anche su una transizione appena creata.

---

## Il tipo di transizione

Il titolo del pannello mostra il tipo della transizione. Su una transizione nuova, il tipo segue i campi che compili:

- **Transition**: il tipo standard.
- **TransitionNew**: hai impostato un **Target File** e un **Target Automaton** nella sezione Parameters.
- **TransitionNewMulti**: hai impostato anche le variabili di loop.

Finché il pannello della transizione nuova è aperto, il tipo cambia con i campi, in tutte e due le direzioni: se svuoti il **Target Automaton**, una TransitionNew torna Transition.

!!! warning "Il tipo si fissa quando lasci il pannello"
    Quando fai clic altrove nel canvas o selezioni un altro elemento, il tipo non cambia più. Una Transition salvata non mostra la sezione Parameters, e una TransitionNew salvata non mostra la riga del ciclo. Per cambiare tipo, cancella la transizione e creala di nuovo.

### Ordine consigliato

1. Scegli l'**Input State** e l'**Output State**.
2. Se la transizione deve avviare un automa figlio, imposta subito il **Target File** e il **Target Automaton**, e la riga del ciclo per una TransitionNewMulti. Controlla che il titolo del pannello mostri il tipo che vuoi.
3. Compila gli altri campi di quel tipo.
4. Fai clic altrove: il tipo è fissato.

### I campi di ogni tipo

Mentre crei una transizione il pannello mostra tutti i campi, ma si salvano solo quelli del tipo finale. Un valore messo in un campo di un altro tipo si perde, per esempio un Metric Value scelto prima del Target, quando la transizione diventa TransitionNew.

| Campo | Transition | TransitionNew, TransitionNewMulti |
|---|---|---|
| **Metric Value** | ✓ | |
| **Ignore Min Wait** | ✓ | |
| **Target Min Wait** | | ✓ |
| **Target File**, **Target Automaton**, **Input Parameter** | | ✓ |
| **Clock Constraints**, **Clock Reset Variables** | ✓ | ✓ |

Per una descrizione completa di ogni tipo e di quando usarlo, vedi [Tipi di transizione](types.md).

---

## Le transizioni nel canvas

Ogni transizione è una freccia dallo stato di input allo stato di output:

- l'etichetta mostra il **Metric Value**;
- una transizione che avvia un automa figlio mostra **✚** e il nome dell'automa di destinazione (**✚✚** per una TransitionNewMulti);
- il simbolo dell'orologio segna un vincolo sui clock, **↺** un reset dei clock. Passa il mouse sulla freccia per vederli;
- due transizioni in direzioni opposte tra gli stessi stati sono disegnate come due frecce separate.

---

## Eliminare una transizione

Seleziona una transizione nel canvas facendo clic sul suo arco o sulla sua etichetta, fai clic sull'**icona cestino** nell'angolo in alto a destra del pannello e conferma con **Delete**. Per recuperarla, premi **Ctrl+Z**.
