# CiaoArte — repository di lavoro

Repository di riferimento per il codice e la documentazione tecnica del sito CiaoArte su Squarespace.

## Struttura

- `css/` — CSS globale e componenti condivisi
- `blocchi-squarespace/` — blocchi HTML/CSS isolati per Squarespace
- `backup/` — versioni approvate e snapshot importanti
- `docs/` — documentazione tecnica, note SEO e regole del design system

## Regole di lavoro

- Mobile-first, con priorità a smartphone.
- HTML e CSS quando possibile; JavaScript solo quando realmente necessario.
- Nessun CSS globale invasivo nei singoli blocchi.
- I blocchi devono restare compatibili con il CSS globale CiaoArte corrente.
- `font-family: inherit` quando appropriato: non caricare o forzare font nei blocchi.
- Gerarchia semantica coerente: un solo H1 per pagina; H2 per sezioni; H3 per vere sottosezioni.
- Evitare spazi bianchi residui, overflow orizzontale e altezze forzate.
- Verificare responsive, accessibilità, leggibilità, performance e compatibilità browser.
- Stile: contemporaneo, luminoso, essenziale, elegante; niente vintage o romantico.
- Obiettivo principale: chiarezza dell'offerta e conversione verso iscrizioni/contatti.

## Workflow

Le modifiche sostanziali dovrebbero essere sviluppate su un branch dedicato e verificate prima di essere considerate definitive.
