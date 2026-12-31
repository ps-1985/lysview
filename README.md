# Lysview 2.0.2 + D05

Repository personale per Homebrew (SPAppstore) su Volvo Sensus **IHU 3.2**. Contiene due versioni di Lysview, non modificate, per passare dall'una all'altra, [CarPlay Full](#carplay-full-cosa-mostra-il-driver-display) con la scelta di cosa mostrare nel driver display, e [Fuel](#fuel-prezzi-dei-carburanti-in-italia) con i prezzi italiani dei carburanti.

| Versione | Autore | Note |
|---|---|---|
| **2.0.2** | [Zephyre195](https://github.com/Zephyre195/lysviewv2.0) | Originale, con mappa iPhone nel quadro e Android Auto |
| **2.0.2-D05** | [Armağan Öztürk](https://github.com/armaganozturk2/lysviewv2.0), dalla 2.0.2 di Zephyre195 | Sperimentale. Gestione video modificata dopo la retromarcia. Solo CarPlay via cavo |

## CarPlay Full: cosa mostra il driver display

CarPlay a tutto schermo, con la mappa dell'iPhone anche nel driver display.

| Versione | Autore | Note |
|---|---|---|
| **0.8.1-dd** | [nis057489](https://github.com/nis057489/Sensus_Fullscreen_Carplay), da Lysview di Zephyre195, modificata da ps-1985 | Dalla 0.8.1. **Non ancora provata in auto**. [Codice di app e motore](sources/carplay-full-0.8.1-dd-source.zip) |
| **0.6.16-dd** | come sopra | Versione precedente, dalla 0.6.16. **Non ancora provata in auto**. Codice: [app](https://github.com/ps-1985/Sensus_Fullscreen_Carplay/tree/dd) e [motore](https://github.com/ps-1985/Sensus-CarPlay-Core/tree/dd) |

> [!WARNING]
> **La 0.8.1-dd non è stata provata in auto**, solo su PC e in un emulatore. L'autore ha provato la 0.8.1 originale, senza queste modifiche, su una XC40 con IHU 3.2, non su IHU 3.0 e 3.1.

**Differenze dalla 0.8.1 originale**

| | 0.8.1 | 0.8.1-dd |
|---|---|---|
| Mappa nel driver display | sempre con ora di arrivo e prossima svolta | si sceglie |
| Appena installata | mappa, ora di arrivo e svolta | **mappa e ora di arrivo** |
| Riquadro della svolta | il bordo superiore finisce sotto la sfumatura nera | 24 righe più in basso |
| Tutto il resto | | uguale |

**Novità rispetto alla 0.6.16-dd**, tutte dell'autore originale

* **Adattatori wireless**: l'auto dichiara che il secondo schermo è il driver display. Con un Carlinkit Mini Ultra 3 la mappa compare; non tutti gli adattatori la mostrano.
* **Programma CarPlay `0F5D5C05`** (IHU 3.2): anche qui mappa nel driver display, e dimensione piena dal secondo collegamento in poi. Non ancora provato in auto.
* **Tocchi**: uno swipe lungo iniziato fuori dall'immagine non muove più CarPlay.
* **IHU 3.0**: immagine un po' più rapida a comparire e chiusura dell'app più sicura.
* **Motore riscritto** in parti più chiare, con meno lavoro quando CarPlay non è visibile. Il log dice perché si chiude la connessione della mappa.

**Nuova voce nelle impostazioni: What it shows**

Compare sotto **Map on the driver display**, solo quando è su **On**.

| Scelta | Nel driver display |
|---|---|
| **Map + ETA** (predefinita) | mappa con il percorso e ora di arrivo. La svolta resta solo sullo schermo centrale |
| **Map + ETA + turns** | anche la prossima svolta, sopra la mappa |
| **Map only** | solo mappa e percorso |

| Map + ETA | Map + ETA + turns |
|---|---|
| <img src="images/carplay-full/dd-eta.png" alt="Impostazioni con Map + ETA selezionato" width="360"> | <img src="images/carplay-full/dd-turns.png" alt="Impostazioni con Map + ETA + turns selezionato" width="360"> |

Schermate dell'app fatte su PC.

**Per cambiarla**: scollegare l'iPhone, aprire CarPlay Full a tutto schermo, scegliere, ricollegare l'iPhone. La scelta resta salvata.

**Limiti**

* L'app chiede, ma è il navigatore (Google Maps, Mappe, Waze) a disegnare e a decidere. Su altre auto Google Maps senza la svolta ha messo l'ora di arrivo a sinistra e, con poco spazio, ha tolto la distanza.
* L'altezza della sfumatura è stimata dalla foto di una sola auto. Più in basso di così la svolta non può andare: l'iPhone la sposterebbe in una colonna di lato.
* Con la mappa attiva, all'autore CarPlay si è fermato da solo alcune volte con versioni precedenti, fino a ricollegare l'iPhone. La causa non è nota e può succedere ancora.
* **Prende il posto della CarPlay Full originale**, perché ha lo stesso numero. Un aggiornamento dal repository originale rimette quella dell'autore.

## Fuel: prezzi dei carburanti in Italia

Trova intorno all'auto il distributore più economico, il più vicino e il più conveniente contando il carburante per arrivarci.

| Versione | Autore | Note |
|---|---|---|
| **0.2.0-it** | [nis057489](https://github.com/aaayd/SPAppstore-Repo/blob/main/pages/0x000000D6/README.md), modificata da ps-1985 | Dalla 0.1.4. Aggiunge i prezzi italiani (Osservaprezzi, MIMIT) e il filtro per marchio preferito. **Non ancora provata in auto**. [Codice e modifiche](https://github.com/ps-1985/SensusFuel/tree/italia) |

| Prezzi in Italia | Solo il marchio preferito |
|---|---|
| <img src="images/fuel/italy.png" alt="Il distributore più economico e il più vicino a Milano, tutti i marchi" width="360"> | <img src="images/fuel/only-eni.png" alt="Con la spunta Only Agip Eni: solo distributori Agip Eni" width="360"> |
| **Impostazioni** | **Scelta del marchio** |
| <img src="images/fuel/brand-settings.png" alt="Marchio preferito e spunta Show only my favourite brand nelle impostazioni" width="360"> | <img src="images/fuel/brands.png" alt="Elenco dei marchi con il numero di distributori in zona" width="360"> |

Schermate fatte su PC, con i prezzi reali di Milano del 30 dicembre 2026.

**Novità rispetto alla 0.1.4**

* **Prezzi italiani** da [Osservaprezzi carburanti](https://carburanti.mise.gov.it/) (MIMIT), senza chiave: benzina, benzina da 98 ottani in su, gasolio e gasolio premium. L'HVO è escluso, perché non tutte le auto possono usarlo.
* **Self o servito**: mostra il prezzo più basso e indica quale dei due è.
* **Prezzi sbagliati**: quelli sotto i due terzi del prezzo abituale in zona non vengono mostrati.
* **Marchio preferito**: con la spunta **Only Agip Eni** restano solo i distributori di quel marchio, anche per il più economico e il più vicino. Si cambia in **Settings → Favourite brand → Change**. All'inizio la spunta è spenta. Funziona solo in Italia.

**Limiti**: il servizio non dà la via, e cerca al massimo entro 10 km. Per i 25 km l'app fa sette richieste, che coprono tutto fino a 20 km e gran parte del resto.

## Uso

1. Homebrew → **Repositories → Add repository** → `ps-1985/lysview`
2. **Installed → Lysview → Versions** per scegliere la versione. Lo stesso per CarPlay Full.
3. **CarPlay Full**: prima disinstallare Lysview, perché può funzionare una sola app CarPlay alla volta. Poi installarla da **Apps**, riavviare la centralina senza iPhone, aprirla e solo dopo collegare l'iPhone.
4. **Fuel**: installarla da **Apps**, poi spuntare **Only Agip Eni** sopra la lista per vedere solo quel marchio. Per cambiarlo: **Settings → Favourite brand → Change**.

Dopo ogni cambio di versione di Lysview riaprirlo e ricollegare l'iPhone.

## Avvertenze

Software non ufficiale, senza garanzia: può bloccare o danneggiare la centralina. Installare solo da parcheggiati. Nessun legame con Volvo, Apple o Google.

## Licenze

Fuel: PolyForm Noncommercial 1.0.0 ([testo](licenses/fuel.txt)), solo uso non commerciale. Derivata da Weather for Sensus di aaayd.

CarPlay Full: GPL 2.0, con FFmpeg sotto LGPL 2.1 ([testo](licenses/LGPL-2.1-FFmpeg.txt), [crediti dell'app](licenses/carplay-full.txt), [crediti del motore](licenses/carplay-core.txt)).

Lysview: GPL 2.0. `Auto.exe` (solo nella 2.0.2): GPL 3.0. Testi e crediti in [licenses](licenses), sorgenti corrispondenti in [sources](sources). Gli strumenti di build nei sorgenti sono di aaayd, PolyForm Noncommercial: niente uso commerciale.
