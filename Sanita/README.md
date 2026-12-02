# Sanità — provincia di Verona

Dati sanitari del Ministero della Salute ([dati.salute.gov.it](https://www.dati.salute.gov.it/)), licenza IODL 2.0,
scaricati il 2026-12-02 e ridotti alla sola provincia di Verona (sigla `VR`, ASL 509 = Azienda ULSS 9 Scaligera).

| File | Contenuto | Anni | Righe |
|---|---|---|---|
| `posti_letto_per_ospedale_2023.csv` | Posti letto per ospedale e tipo (acuti, riabilitazione, lungodegenza) | 2023 | 15 |
| `posti_letto_per_reparto_2023.csv` | Posti letto per singolo stabilimento e reparto (cardiologia, chirurgia…) | 2023 | 151 |
| `posti_letto_per_reparto_2010_2019.csv` | Come sopra, serie storica | 2010–2019 | 1602 |
| `attivita_reparti_2022.csv` | Per reparto: posti letto, dimessi, giornate, degenza media, tasso di utilizzo | 2022 | 94 |
| `ospedali_pubblici_personale_ricoveri_2022.csv` | Ospedali pubblici ed equiparati: posti letto, medici, infermieri, ricoveri | 2022 | 5 |
| `case_di_cura_accreditate_2022.csv` | Cliniche private accreditate: posti letto, personale, ricoveri | 2022 | 4 |
| `dimissioni_per_ospedale_2022.csv` | Dimissioni per ospedale: a domicilio, verso altra struttura, decessi | 2022 | 16 |
| `apparecchiature_sanitarie.csv` | Grandi macchinari (TAC, risonanze, mammografi…) con struttura e coordinate | attuale | 86 |
| `farmacie.csv` | Farmacie aperte oggi, con indirizzo e coordinate | attuale | 286 |
| `aziende_ospedaliere_2010_2022.csv` | Aziende ospedaliere e IRCCS (es. AOUI Verona) | 2010–2022 | 13 |
| `asl_2010_2026.csv` | Anagrafica dell'ASL di Verona negli anni | 2010–2026 | 31 |
| `asl_strutture_e_attivita_2022.csv` | ULSS 9: residenti per fascia d'età, servizi, medici di base, pediatri | 2022 | 1 |
| `comuni_popolazione_2024.csv` | I 98 comuni della ULSS 9 con popolazione per sesso | 2024 | 98 |

Note
- Numeri già in formato standard (`1271`, `5.81`), non italiano (`1.271`, `5,81`).
- `***` nelle dimissioni = valore oscurato dal Ministero perché troppo piccolo (privacy).
- Gli ospedali dell'ULSS 9 (Legnago, San Bonifacio, Villafranca, Bussolengo, Bovolone, Marzana, Malcesine)
  nei file "per ospedale" compaiono insieme come "OSPEDALI DI LEGNAGO"; i file "per reparto" e le dimissioni li separano.
- Il codice struttura (es. `050509`) collega i file tra loro.
