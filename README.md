# Generator raportu reklam NCPP

Generuje raport PDF (A4, poziomo) z reklam Meta dla Narodowego Centrum Polskiej Piosenki.

## Wymagania

```
pip install playwright
playwright install chromium
```

## Użycie

```
python3 -I build_raport.py <data.json> <absolutna_ścieżka_wyjściowego.pdf>
```

Ścieżka wyjściowa musi być absolutna. Obok PDF powstaje też plik `.html` z tą samą nazwą.

`data.json` zawiera klucze: `date`, `account`, `yesterday_label`, `yesterday`, `last_7d`, `ads_total`, `campaigns_total`.
