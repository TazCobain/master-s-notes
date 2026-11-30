# 1. quali oggetti sono rilevanti in un video ogocentrico?
valutare se ci sono dei segnali interessanti in un flusso di video POV


# 2. Controllo qualità tecnico dei radiogrammi del torace
addestrare una rete a classificare la correttezza di una radiografia al torace

# 3. La memoria episodica funziona anche vista da fuori?
praticamente il punto 1 ma in terza persona. Mi registro sia in POV che in terza persona e vedere se con delle visioni esterne la visione episodica aumenta di dettaglio

# 1. Errori dei VLM nei cantieri
sicurezza nei cantieri. usare VLM (testo + immagini) per identificare oggetti rilevanti in un cantiere (nello specifico carichi sospesi).
Capire e classificare i casi d'errore da parte del VLM (quando sbaglia e qual'è la causa e quando funziona definire il perché lo riconosce). l'obbiettivo finale dopo aver trovate queste discriminanti è creare un classificatore

## 2. Un'AI può capire cosa sta per succedere ad un oggetto?
Partendo da pochi frame iniziali predire la "trasformazione dell'oggetto" es; il pomodoro verrò tagliato.
problema di confronto tra varie architetture e trovare quella che estra le featured più adatte

## 3. Come si chiama l'oggetto che sto seguendo?
Creare un sistema che fa labeling automatico
(più difficile degli altri)


## 1. Imparare a collegare vista e tatto nei video
Usare le feature apprese per riconoscere materiali e studiare le loro proprietà tattile. Progetto di contrastive learning.
(esplorativo)

## 2. Riconoscere materiali con sensori tattili diversi


## 3. Insegnare alla vista attraverso il tatto
Provare a prendere 2 reti neurali (una per rgp una per tattile) e vedere se si riesce a trasferire la conoscienza dalla rete tattile alla rete RGB.
argomento: cross-modal Knowledge Distillation