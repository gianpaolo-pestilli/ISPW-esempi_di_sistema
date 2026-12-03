# ISPW · Tutoraggio 2026 - 2027

Materiale di supporto per il **tutoraggio del corso di Ingegneria del Software e Progettazione Web (ISPW)**,
Università degli Studi di Roma "Tor Vergata", A.A. 2026-2027.

Il repository raccoglie un caso d'uso modellato secondo il pattern architetturale **BCE**
(Boundary – Control – Entity), successivamente raffinato in MVP e implementato in Java. 
Il caso d'uso parte da una versione volutamente essenziale e viene **aggiornato una versione alla volta**.

---

## Come è organizzato

Ogni versione si trova in un branch e parte da quella precedente:

```
<caso-d-uso>/versione-1  →  <caso-d-uso>/versione-2  →  <caso-d-uso>/versione-3  →  <caso-d-uso>/versione-4
```

Il branch `main` contiene soltanto questa pagina.

---

## Le versioni

| Versione | Interfaccia | Bean | Eccezioni | Persistenza (DAO) |
|:--------:|-------------|:----:|:---------:|:-----------------:|
| **1** | CLI | ✗ | ✗ | ✗ |
| **2** | CLI | ✓ | ✓ | ✗ |
| **3** | GUI | ✓ | ✓ | ✗ |
| **4** | GUI | ✓ | ✓ | ✓ |

### Versione 1 · BCE di base

- **Solo CLI**: le uniche classi che leggono da tastiera e stampano a schermo sono quelle della view.
- **Niente bean**: boundary e controller si scambiano solo tipi di dato "semplici", non ancora bean.
- **Niente eccezioni**: i casi di errore sono segnalati da valori di ritorno e da commenti nel codice.
- **Niente persistenza**: i dati vivono in memoria finché l'applicazione resta aperta;
  una classe "finta" simula lo strato di persistenza.

### Versione 2 · Bean ed eccezioni

- Boundary e controller si scambiano i dati tramite **bean**, che si occupano anche dei controlli sintattici.
- I casi di errore sono gestiti con le **eccezioni**.
- L'interfaccia resta a riga di comando.

### Versione 3 · Interfaccia grafica e Model-View-Presenter

- Il BCE viene raffinato secondo il pattern **Model-View-Presenter (MVP)**.
- Contemporaneamente la CLI è sostituita da un'**interfaccia grafica JavaFX**, con schermate disegnate in Scene Builder.

### Versione 4 · Persistenza

- La classe "finta" è sostituita da uno strato di persistenza con cui interagiscono i **DAO**.

---

## Caso d'uso

| Caso d'uso | Branch |
|------------|--------|
| Verbalizzazione esame | `verbalizzazione/versione-1` … `verbalizzazione/versione-4` |

---

> **Nota bene.** Il codice ha uno scopo strettamente didattico: ogni versione contiene semplificazioni
> volute, che vengono rimosse nelle versioni successive. Si può consultare per avere un'idea di come **dovrebbe apparire** il
> progetto finale ma si esorta, **dove possibile e qualora fossero migliori**, a intraprendere strade diverse da quella mostrata.
