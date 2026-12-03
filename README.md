# LangGraph Cinema Review Agent

Chatbot costruito con **LangGraph** che aiuta a scrivere recensioni cinematografiche in modo più rapido e accurato.
Dato il titolo di un film, cerca informazioni aggiornate sul web con **Tavily**, le rielabora con **Gemini 2.0 Flash** e
produce una recensione strutturata, con trailer, dove vederlo, film consigliati e un report di autovalutazione sulle
fonti usate.

Mini project #1 del corso di **Cognitive Computing and Artificial Intelligence**, Dipartimento di Ingegneria Elettrica
Elettronica e Informatica, Università degli Studi di Catania, laurea magistrale in Ingegneria Informatica,
a.a. 2024/2025. La relazione del lavoro è in [docs/Relazione_Mini_Project_1.pdf](docs/Relazione_Mini_Project_1.pdf).

## Autori

- [Alessio Tornabene](https://github.com/alessio1996A)
- [Davide Caputo](https://github.com/davidecaputo1)
- [Vito Marco Marletta](https://github.com/ClosingChain)

## Obiettivo

Ottenere risposte complete, esaustive, aggiornate e verificate, seguendo una struttura di riferimento definita. Il
comportamento dell'agente è ottenuto con il *prompt engineering* del prompt di sistema: il prompt è stato raffinato
in modo iterativo, anche interrogando lo stesso chatbot su come ragionava e perché producesse un output diverso da
quello atteso.

## Come funziona

Il flusso è un grafo di due nodi con un ciclo:

```
START ──► chatbot ──(il modello chiede una ricerca?)── sì ──► tools ──┐
             ▲                                                        │
             └────────────────────────────────────────────────────────┘
             │
             no
             ▼
            END
```

- **`chatbot`**: il modello Gemini riceve un prompt di sistema (ruolo di critico cinematografico, obbligo di cercare
  sul web e di non inventare) e può chiamare lo strumento di ricerca.
- **`route_tools`**: se l'ultimo messaggio contiene una richiesta di strumento, il grafo passa al nodo `tools`,
  altrimenti termina.
- **`tools`**: esegue la ricerca con `TavilySearchResults` (1 risultato per ricerca) e restituisce il risultato al
  `chatbot`, che può cercare ancora o scrivere la recensione.
- **`MemorySaver`**: mantiene la memoria della conversazione, ma solo all'interno della sessione.

Lo **stato** del grafo (`State`) contiene i messaggi e i campi del film: titolo, data di uscita, genere, attore
protagonista, durata, premi, film suggeriti, report di accuratezza, lunghezza minima e massima del testo e la data
di oggi.

La risposta ha queste parti: introduzione, dettagli principali, recensione dettagliata, conclusione, punteggio da 1 a
5 stelle (media di interpretazioni, regia, effetti speciali e trama), curiosità, link al trailer su YouTube, dove
vedere il film (link cercato su un sito di streaming), film suggeriti con anno e genere e, in fondo, un **report di accuratezza**: fonti
usate con il punteggio assegnato da Tavily, difficoltà, incertezze e discrepanze tra le fonti. Lunghezza tra 2000 e
8000 caratteri.

## Scelte di progetto e problemi affrontati

Dalla relazione:

- **La data corrente.** Il modello considera la propria data interna (maggio 2024 nei test) come verità assoluta e
  tende a giudicare "ipotetiche" le fonti più recenti. La soluzione che ha funzionato meglio è una variabile di stato
  con la data di sistema, che il prompt impone come riferimento attendibile. Non hanno funzionato né un link a un sito
  con la data di oggi né la richiesta di "cercare la data odierna sul web".
- **Istruzioni eseguite per intero.** Per evitare che il modello salti dei passi hanno aiutato parole chiave
  deterministiche: "quando" al posto di "se" e verbi imperativi come "devi" o "fai".
- **Qualità dell'informazione.** *Role prompting* (il modello fa il recensore), ricerca su più fonti affidabili e
  controllo incrociato dei dati (*double check*) su data di uscita, durata e cast.
- **Link nell'output.** Con YouTube i link sono quasi sempre corretti. Con altri siti il comportamento varia: a volte
  il link è giusto, a volte viene segnalata l'impossibilità di fornirlo, a volte restituisce solo la homepage.
- **Verifica delle risposte.** Un secondo LLM che validasse le risposte rispetto alle fonti è stato scartato perché
  allungava i tempi e consumava più risorse. È stato adottato il *meta-prompting*: il modello valuta in modo autocritico
  la propria recensione, indicando le fonti (con lo score di rilevanza di Tavily), le difficoltà e le discrepanze. Il
  modello si è mostrato trasparente: con film poco noti o molto recenti ha segnalato la mancanza di informazioni
  affidabili invece di inventare dettagli.

## Lavori futuri

- Un database per la persistenza: oggi l'agente non ricorda le recensioni di sessioni precedenti.
- Elementi multimodali, per esempio locandine o fotogrammi del film come input.

## Requisiti

- Python 3 oppure Google Colab.
- I pacchetti sono installati dalla prima cella del notebook: `langgraph`, `langsmith`, `google-generativeai`,
  `langchain_google_genai`, `tavily-python`, `langchain_community`.
- Due chiavi API, che il notebook chiede all'avvio con `getpass`: **non vanno scritte nel codice** né salvate nel
  repository.
  - `GOOGLE_API_KEY`: da [Google AI Studio](https://aistudio.google.com/).
  - `TAVILY_API_KEY`: da [tavily.com](https://tavily.com/).

## Esecuzione

1. Apri `cinema_review_agent.ipynb` in [Google Colab](https://colab.research.google.com/) (File → Carica notebook).
2. Esegui le celle in ordine e inserisci le due chiavi quando richiesto.
3. Nell'ultima cella scrivi il titolo di un film (per esempio `The Substance`); per uscire scrivi `q`, `quit` o `exit`.

Esempi di output sono nelle uscite del notebook e nelle figure della [relazione](docs/Relazione_Mini_Project_1.pdf).

## Note e limiti

- Il risultato dipende dalla ricerca web (un solo risultato per ricerca): le informazioni possono essere incomplete o
  non aggiornate. Il report di accuratezza lo scrive il modello stesso e non sostituisce una verifica.
- Il modello è indicato nella cella `llm = ChatGoogleGenerativeAI(model="gemini-2.0-flash")`: se non è più
  disponibile, cambia il nome con un modello Gemini attuale.

## Licenza

Codice e documenti sono rilasciati con licenza MIT: vedi [LICENSE](LICENSE).
