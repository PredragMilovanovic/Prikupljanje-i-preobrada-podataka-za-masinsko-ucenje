# Prikupljanje i predobrada podataka za mašinsko učenje

Seminarski radovi iz predmeta **Prikupljanje i predobrada podataka za mašinsko učenje**,
Elektronski fakultet, Univerzitet u Nišu.

Student: Predrag Milovanović, 1950

| Projekat | Tema | Skup podataka | Status |
|---|---|---|---|
| [projekat1](projekat1/) | Inženjering atributa u mašinskom učenju: tehnike i njihov uticaj na performanse modela | [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) | završen |
| [projekat2](projekat2/) | Kvalitet i tehnike predobrade nestrukturiranih sistemskih logova u automatskoj detekciji anomalija na primeru HDFS skupa podataka | [HDFS log dataset](https://www.kaggle.com/datasets/platform934/hdfs-log-dataset) | završen |

## Projekat 1 — Inženjering atributa

```
projekat1/
├── Inzenjering_atributa_seminarski_rad.docx   # teorijski rad (original)
├── Inzenjering_atributa_seminarski_rad.pdf    # teorijski rad (PDF)
├── feature_engineering_olist.ipynb            # praktični deo
├── requirements.txt
└── data/raw/                                  # 9 CSV tabela skupa Olist
```

**Zadatak:** predviđanje kašnjenja isporuke (u danima) u trenutku kupovine, za 96.470 isporučenih porudžbina.

**Pristup:** hronološka podela (trening / validacija / test), fiksni modeli (Ridge, HistGradientBoosting), bez podešavanja
hiperparametara. Tehnike se dodaju jedna po jedna i porede sa baseline-om:

| Korak | Atributi | Test MAE (Ridge) |
|---|---|---|
| E0 | baseline (cena, dostava, broj stavki) | 7,39 |
| E1 | + vremenski | 4,99 |
| E2 | + agregacije i konstruisani odnosi | 5,01 |
| E3 | + kategorički i geografski | **4,34** |
| E4 | + istorijski (samo prošlost) | 4,57 |

Pored toga: demonstracija curenja podataka, ablacija grupa atributa, bootstrap intervali poverenja i analiza grešaka.

**Pokretanje:**

```bash
cd projekat1
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook feature_engineering_olist.ipynb
```

Notebook se pokreće iz foldera `projekat1`; podaci se čitaju iz `data/raw/`.

## Projekat 2 — Predobrada sistemskih logova (HDFS)

```
projekat2/
├── Predobrada_logova_seminarski_rad.docx   # teorijski rad (original)
├── Predobrada_logova_seminarski_rad.pdf    # teorijski rad (PDF)
├── hdfs_predobrada.ipynb                   # praktični deo
├── requirements.txt
└── data/raw/
    ├── HDFS.log                            # NIJE u repozitorijumu (1,58 GB), preuzima se sa Kaggle-a
    └── preprocessed/
        ├── anomaly_label.csv               # labele po bloku
        └── HDFS.log_templates.csv          # 29 referentnih šablona (samo za proveru parsera)
```

**Zadatak:** detekcija anomalnih sesija (blokova) u HDFS logu od 11.175.629 linija; 575.061 blok, od toga 2,93 %
anomalija.

**Pristup:** hronološka podela po bloku (trening / validacija / test), fiksni modeli (LogisticRegression,
IsolationForest), bez podešavanja hiperparametara, metrike precision, recall, F1 i PR-AUC. Svaka tehnika predobrade
(maskiranje, tokenizacija, parsiranje regexom i Drain-om, reprezentacija, normalizacija, nepoznati šabloni) poredi se
sa baseline-om na validacionom skupu, a test skup se koristi jednom:

| Pipeline | Model | Test F1 | Test PR-AUC |
|---|---|---|---|
| baseline (sirove poruke, vreća reči) | LogisticRegression | 0,984 | 0,997 |
| maskiranje → Drain → n-grami događaja | LogisticRegression | **0,994** | 0,998 |
| baseline (sirove poruke, vreća reči) | IsolationForest | 0,544 | 0,782 |
| maskiranje blk+ip → vreća reči | IsolationForest | **0,808** | **0,904** |

Pored toga: provere kvaliteta loga, demonstracija curenja podataka, ablacija, bootstrap intervali poverenja i analiza
grešaka.

**Podaci:** `HDFS.log` i velike gotove reprezentacije (`Event_traces.csv` 125 MB, `Event_occurrence_matrix.csv`,
`HDFS.npz`) nisu u repozitorijumu zbog GitHub ograničenja od 100 MB po fajlu, a notebook ih i ne koristi kao ulaz.
`HDFS.log` se preuzima sa [Kaggle-a](https://www.kaggle.com/datasets/platform934/hdfs-log-dataset) i stavlja u
`projekat2/data/raw/HDFS.log`. Kontrolni zbir (SHA256):
`0783096174d7832c618337f9609e06e04abd86ddd7089b3c12b407e63bfebc52` (provera u PowerShell-u:
`Get-FileHash data/raw/HDFS.log -Algorithm SHA256`).

**Pokretanje:**

```bash
cd projekat2
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook hdfs_predobrada.ipynb
```

Notebook se pokreće iz foldera `projekat2`. Ceo log se učitava u memoriju (potrebno je oko 16 GB RAM-a), a
izvršavanje celog notebook-a traje oko 40 minuta. Rezultati su već sačuvani u notebook-u, pa ga za pregled nije
potrebno pokretati.
