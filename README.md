# Lysview 2.0.2 + D05

Repository personale per Homebrew (SPAppstore) su Volvo Sensus **IHU 3.2**. Contiene due versioni di Lysview, non modificate, per passare dall'una all'altra, e [Fuel](#fuel-prezzi-dei-carburanti-in-italia) con i prezzi italiani dei carburanti.

| Versione | Autore | Note |
|---|---|---|
| **2.0.2** | [Zephyre195](https://github.com/Zephyre195/lysviewv2.0) | Originale, con mappa iPhone nel quadro e Android Auto |
| **2.0.2-D05** | [Armağan Öztürk](https://github.com/armaganozturk2/lysviewv2.0), dalla 2.0.2 di Zephyre195 | Sperimentale. Gestione video modificata dopo la retromarcia. Solo CarPlay via cavo |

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
2. **Installed → Lysview → Versions** per scegliere la versione.
3. **Fuel**: installarla da **Apps**, poi spuntare **Only Agip Eni** sopra la lista per vedere solo quel marchio. Per cambiarlo: **Settings → Favourite brand → Change**.

Dopo ogni cambio di versione di Lysview riaprirlo e ricollegare l'iPhone.

## Avvertenze

Software non ufficiale, senza garanzia: può bloccare o danneggiare la centralina. Installare solo da parcheggiati. Nessun legame con Volvo, Apple o Google.

## Licenze

Fuel: PolyForm Noncommercial 1.0.0 ([testo](licenses/fuel.txt)), solo uso non commerciale. Derivata da Weather for Sensus di aaayd.

Lysview: GPL 2.0. `Auto.exe` (solo nella 2.0.2): GPL 3.0. Testi e crediti in [licenses](licenses), sorgenti corrispondenti in [sources](sources). Gli strumenti di build nei sorgenti sono di aaayd, PolyForm Noncommercial: niente uso commerciale.
