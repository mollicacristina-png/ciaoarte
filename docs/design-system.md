# Design system CiaoArte

## Direzione

CiaoArte deve risultare contemporaneo, luminoso, essenziale ed elegante, con una matericità digitale discreta legata ad acqua, carta, gesto pittorico e manualità.

## Gommosità adulta

Indicativamente:
- 70% editoriale pulito
- 20% forme morbide e organiche
- 10% gesto manuale

Evitare Jelly UI, rimbalzi eccessivi, blob decorativi ovunque, estetica vintage o romantica.

## Mobile e pubblico

Progettare prima per smartphone, con particolare attenzione a leggibilità, contrasto, dimensioni touch, spaziatura e semplicità d'uso.

## Tipografia e semantica

Seguire il motore tipografico globale del sito. Non ridefinire arbitrariamente font-size, font-weight o line-height nei singoli blocchi.

- un solo H1 per pagina
- H2 per sezioni
- H3 per vere sottosezioni
- eyebrow/sopratitoli come `p` o `span`
- corpo come `p`

## Codice

Preferire HTML + CSS. JavaScript vanilla soltanto quando necessario. Usare classi isolate `ca-` / `ciaoarte-`; evitare selettori globali. Non caricare nuovi font nei blocchi.

## UX e performance

Prima di considerare un blocco definitivo controllare:
- smartphone e desktop
- nessun overflow orizzontale
- nessuno spazio bianco anomalo
- pulsanti facilmente toccabili
- immagini/video sufficientemente leggeri
- accessibilità e contrasto
- compatibilità con Safari/iPhone, Chrome/Android e desktop

## Conversione

Ogni sezione deve avere una funzione chiara nel percorso dell'utente. Evitare ripetizioni e distribuire messaggi diversi tra presentazione, metodo, prova, iscrizione, calendario e contatti.
