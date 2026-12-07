# Prikupljanje i predobrada podataka za mašinsko učenje

Seminarski radovi iz predmeta **Prikupljanje i predobrada podataka za mašinsko učenje**,
Elektronski fakultet, Univerzitet u Nišu.

Student: Predrag Milovanović, 1950

| Projekat | Tema | Skup podataka | Status |
|---|---|---|---|
| [projekat1](projekat1/) | Inženjering atributa u mašinskom učenju: tehnike i njihov uticaj na performanse modela | [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) | završen |
| projekat2 | Kvalitet i tehnike predobrade nestrukturiranih sistemskih logova u automatskoj detekciji anomalija na primeru HDFS skupa podataka | [HDFS log dataset](https://www.kaggle.com/datasets/platform934/hdfs-log-dataset) | u izradi |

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
