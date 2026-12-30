# Lysview 2.0.2 + D05

Repository personale per Homebrew (SPAppstore) su Volvo Sensus **IHU 3.2**. Contiene due versioni di Lysview, non modificate, per passare dall'una all'altra.

| Versione | Autore | Note |
|---|---|---|
| **2.0.2** | [Zephyre195](https://github.com/Zephyre195/lysviewv2.0) | Originale, con mappa iPhone nel quadro e Android Auto |
| **2.0.2-D05** | [Armağan Öztürk](https://github.com/armaganozturk2/lysviewv2.0), dalla 2.0.2 di Zephyre195 | Sperimentale. Gestione video modificata dopo la retromarcia. Solo CarPlay via cavo |

Contiene anche **Fuel 0.2.0-it**, prezzi dei carburanti intorno all'auto:

| Versione | Autore | Note |
|---|---|---|
| **0.2.0-it** | [nis057489](https://github.com/aaayd/SPAppstore-Repo/blob/main/pages/0x000000D6/README.md), modificata da ps-1985 | Dalla 0.1.4. Aggiunge i prezzi italiani (Osservaprezzi, MIMIT) e il filtro per marchio preferito. **Non ancora provata in auto** |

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
