# Warsztat 101 — Wprowadzenie do uczenia maszynowego

W tym warsztacie przejdziesz przez kolejne etapy pracy z modelem uczenia maszynowego w Pythonie. Zaczniesz od tabeli z danymi, podzielisz dane na zbiory treningowy i testowy, a potem ocenisz model i dostroisz jego hiperparametry.

## Dla kogo

Dla osób, które znają podstawy Pythona i chcą zrozumieć, jak w praktyce wygląda praca z modelem uczenia maszynowego (ang. *machine learning*, ML). Nie zakładamy wcześniejszej znajomości biblioteki scikit-learn.

## Czego się nauczysz

- odróżniać klasyfikację od regresji,
- rozdzielać cechy `X` i zmienną docelową `y` oraz dzielić dane na zbiory treningowy i testowy,
- trenować modele metodą `fit()` i wykonywać predykcje metodą `predict()`,
- oceniać modele klasyfikacji i regresji za pomocą odpowiednich metryk,
- porównywać wyniki modelu z prostym modelem odniesienia (ang. *baseline*),
- rozpoznawać oznaki przeuczenia (ang. *overfitting*),
- łączyć skalowanie cech z modelem za pomocą `Pipeline` i stroić hiperparametry za pomocą `GridSearchCV`,
- interpretować wyniki z uwzględnieniem kilku metryk.

## Kolejne notatniki

1. [Klasyfikacja gatunków irysów metodą lasu losowego](./01-klasyfikacja-iris-random-forest.ipynb) — macierz pomyłek i ważność cech.
2. [Regresja na zbiorze California Housing](./02-regresja-california-ridge.ipynb) — regresja liniowa, regresja grzbietowa (Ridge), model odniesienia i metryki.
3. [Strojenie hiperparametrów](./03-strojenie-hiperparametr%C3%B3w.ipynb) — notatnik z gwiazdką. Dostroisz las losowy i sprawdzisz postęp oraz koszt obliczeniowy eksperymentu.

## Przygotowanie środowiska

Jeśli dopiero instalujesz Pythona lub Jupytera, zacznij od [warsztatu 0](../0%20Instalacja%20Pythona/README.md).

W katalogu tego warsztatu wykonaj polecenia odpowiednie dla swojego systemu.

### Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
jupyter notebook
```

### macOS i Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook
```

## Czas działania

Trzeci notatnik pokazuje koszt strojenia hiperparametrów. W zależności od sprzętu eksperyment może potrwać kilka minut lub dłużej. Liczba kombinacji w siatce parametrów wpływa na czas obliczeń.
