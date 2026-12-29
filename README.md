# uk-road-accident-classification

# Klasifikacija težine saobraćajnih nezgoda

Projekat iz predmeta **Mašinsko učenje** (master studije, Veštačka inteligencija i mašinsko učenje, 2026/2027).

Cilj projekta je da se na osnovu okolnosti u kojima se saobraćajna nezgoda dogodila (vreme, lokacija, put, vremenski uslovi, vozila) predvidi njena **težina**: lakša (*Slight*), teška (*Serious*) ili sa smrtnim ishodom (*Fatal*). U okviru projekta pripremljeni su podaci, upoređeni su pojedinačni modeli sa ansamblima, ispitan je efekat redukcije dimenzionalnosti i procenjena je statistička i praktična značajnost dobijenih razlika.

## Skup podataka

- **Izvor:** [Road Accident Dataset – Kaggle](https://www.kaggle.com/datasets/xavierberge/road-accident-dataset)
- **Oblast:** gradovi i urbane oblasti
- **Veličina:** 307.973 zapisa i 23 kolone (nezgode u Velikoj Britaniji)
- **Jedan primer:** jedna saobraćajna nezgoda
- **Ciljna promenljiva:** `Accident_Severity` (Slight, Serious, Fatal)
- **Tip problema:** višeklasna klasifikacija sa izrazito neuravnoteženim klasama (oko 85% Slight, 13% Serious i 1,3% Fatal)

Analizom je utvrđeno da su godine u datumu nezgode naknadno izmenjene (originalni podaci potiču iz 2009. i 2010. godine), kao i da je identifikator `Accident_Index` delimično oštećen.


## Metodologija ukratko

- **Glavna metrika je Macro F1**, jer svim klasama daje istu težinu. Tačnost (accuracy) nije korišćena kao glavna metrika: model koji uvek predviđa "Slight" ima tačnost od 85%, a ne prepoznaje nijednu tešku ni smrtnu nezgodu.
- **Sprečavanje curenja podataka:** test skup je izdvojen na početku, a svi koraci koji uče iz podataka (popunjavanje, skaliranje, kodiranje, selekcija atributa) nalaze se u `Pipeline`-u, pa se uče samo na trening delu svake validacione podele.
- **Neuravnoteženost klasa** rešavana je pomoću `class_weight='balanced'`, odnosno uravnoteženih težina primera (`sample_weight`) kod Gradient Boosting-a.
- **Stacking** koristi `StackingClassifier`, koji metamodel obučava na out-of-fold predikcijama osnovnih modela.
- **Statistička značajnost** razlike između završnih modela procenjena je uparenim bootstrap postupkom na test skupu.

## Rezultati

### Unakrsna validacija (Macro F1, 5 podela)

| Model | Pre podešavanja | Posle podešavanja |
|---|---|---|
| Baseline (najčešća klasa) | 0.3073 | — |
| Logistička regresija | 0.3086 | — |
| Balansirana logistička regresija | 0.3327 | — |
| Decision Tree | 0.3636 | 0.3617 |
| Random Forest | 0.3109 | — |
| **Balansirani Random Forest** | 0.3670 | **0.3890** |
| Gradient Boosting | 0.3112 | — |
| Balansirani Gradient Boosting | 0.3421 | 0.3454 |
| Stacking (DT + LR) | 0.3296 | — |
| Stacking 3 (DT + LR + RF) | 0.3437 | 0.3430 |

### Redukcija dimenzionalnosti (podešeni Random Forest)

| Broj atributa | Macro F1 |
|---|---|
| 533 (bez redukcije) | **0.3890** |
| 355 | 0.3849 |
| 275 | 0.3857 |
| 100 | 0.3800 |

Selekcija atributa nije poboljšala rezultat, pa je zadržan model sa svih 533 atributa.

### Završna evaluacija na test skupu

| Model | Macro F1 (test) |
|---|---|
| **Podešeni balansirani Random Forest** | **0.3850** |
| Stacking 3 | 0.3412 |

Razlika iznosi 0.0437, uz 95% interval poverenja **[0.0393, 0.0481]**. Pošto interval ne sadrži nulu, razlika je statistički značajna.

Najbolji model prepoznaje oko 70% lakših, 41% teških i 26% smrtnih nezgoda. Preciznost za klasu Fatal iznosi oko 6%, pa model daje veliki broj lažnih uzbuna za tu klasu.

## Glavni zaključci

- **Podešeni balansirani Random Forest** je najuspešniji model i na validaciji i na test skupu.
- Ansambl stabala (Random Forest) donosi jasan dobitak u odnosu na jedno stablo odlučivanja, dok stacking i boosting ne opravdavaju svoju veću složenost i vreme treniranja.
- Prema permutacionoj važnosti, model se najviše oslanja na broj vozila, tip puta, broj nastradalih i stanje kolovoza.
- Poboljšanje u odnosu na baseline je statistički potvrđeno, ali je praktično ograničeno zbog teškog prepoznavanja retke klase Fatal.
- Na rezultate utiču neuravnoteženost klasa, slaba povezanost pojedinačnih atributa sa težinom nezgode, izmenjeni datumi i odsustvo podataka o samim učesnicima nezgode.

## Pokretanje

1. Preuzeti `Road Accident Data.csv` sa [Kaggle-a](https://www.kaggle.com/datasets/xavierberge/road-accident-dataset) i staviti ga u isti folder kao notebook.
2. Napraviti virtuelno okruženje i instalirati potrebne biblioteke (projekat je rađen u Python-u 3.12):

   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
   pip install pandas numpy scipy matplotlib seaborn scikit-learn joblib ipykernel
   ```

3. Otvoriti `exploring_dataset.ipynb` (npr. u VS Code-u ili Jupyter-u), izabrati kernel iz `.venv` okruženja i pokrenuti sve ćelije redom.


## Struktura foldera

```
uk-road-accident-classification/
├── exploring_dataset.ipynb      # ceo projekat
└── README.md
```

## Autori

- Anđela Kalauzović
- Milica Jotev
