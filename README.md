# PezzaliHub

**Il territorio in tempo reale.** Meteo, strada, cielo, sensori e dati in movimento:
il punto dell'ecosistema [PezzaliAPP](https://www.pezzaliapp.com) dedicato ai dati che cambiano nel tempo e nello spazio.

🌐 Sito live: <https://pezzalihub.app>

## Progetti

| Progetto | Ambito | Link |
| --- | --- | --- |
| **ATMOSPHERA** *(nuovo, 0.6.0-beta)* | Atmosfera da dati satellitari reali: l'uragano Milton in 3D | <https://atmosphera.pezzalihub.app> |
| **NEXUM** *(nuovo)* | Mappa d’indagine: eventi, luoghi e connessioni su una sola timeline | <https://nexum.pezzalihub.app> |
| **Finestrino** | Aerei, navi e satelliti sopra di te, visti dal finestrino in 3D | <https://www.alessandropezzali.it/finestrino/> |
| **NOWCAST** | Celle temporalesche, grandine e downburst dai mosaici radar | <https://nowcast.pezzalihub.app> |
| **ROAD SENSE** | Anomalie stradali rilevate dai sensori dello smartphone | <https://roadsense.pezzalihub.app> |
| **EarthRadar** | Vista della Terra e di ciò che si muove sopra di noi | <https://www.alessandropezzali.it/EarthRadar/> |
| **Il Quaderno di Micelio** | Pioggia, suolo, habitat e osservazioni nel bosco | <https://ilquadernodimicelio.it> |

## Le app come strumenti

Nella homepage, la sezione **Agente** mostra le app come strumenti di un agente a ciclo chiuso: *Ragiona* (NEXUM), *Agisci* (ROAD SENSE, NOWCAST), *Osserva* (ATMOSPHERA, Finestrino, EarthRadar, Micelio), con il blocco di sicurezza finale e il collegamento al ciclo in 3D di PezzaliHub 3D.

## Struttura

- `index.html` — homepage single-file (HTML + CSS inline)
- `quoziente-intellettivo.html` — pagina di approfondimento
- `manifest.json` — manifest PWA
- `sw.js` — service worker (network-first per la navigazione, cache-first per gli asset)
- `sitemap.xml`, `robots.txt` — SEO
- `CNAME` — dominio personalizzato `pezzalihub.app`
- `icon-192.png`, `icon-512.png`, `images/` — icone e immagini social

## Aggiungere un progetto

In `index.html`, dentro `<div class="grid">` della sezione `#live`, duplica un `<article class="card">`.
Varianti di colore disponibili: `nowcast` (ambra), `road` (blu), `sky` (viola, a tutta larghezza), `nexum` (oro, a tutta larghezza), nessuna (verde).
Ricordati di aggiornare il titolo della sezione («Sei modi di osservare.»).

## Cache busting

A ogni aggiornamento incrementa la versione in `sw.js` e la data `lastmod` in `sitemap.xml`:

```js
const CACHE_NAME = "pezzalihub-v6-nexum";
```

## Filosofia

Niente framework. Niente build. Niente dipendenze. Prima il segnale, poi l'interpretazione.

## Licenza

© 2026 Alessandro Pezzali. Il codice delle singole app è su <https://github.com/pezzaliapp>.
