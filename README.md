# Geburtenraten weltweit
Am Projekt arbeiten
- Lava Muhamed (muhamlav@students.zhaw.ch)
- Milka Tesfai (tesfamil@students.zhaw.ch)
- Shaumya Kandeepan ( kandesha@students.zhaw.ch)

# Projektidee
In diesem Projekt untersuchen wir die Geburtenentwicklung anhand von statistischen Daten. Wir analysieren Trends, vergleichen verschiedene Zeiträume und visualisieren die Ergebnisse, um einen besseren Einblick in die demografische Entwicklung unseres Landes zu erhalten.

# Fragestellung:
Wie entwickelt sich die Geburtenrate und welche Faktoren könnten dahinterstecken?
Quelle
https://ourworldindata.org/grapher/children-born-per-woman?country=~CHE
# 1. Daten importieren
- Die Daten stammen als CSV-Datei von _Our World in Data_ und sind bereits im Long-Format.
- Beim Import werden kurze, sprechende Spaltennamen vergeben.
In [1]:
import pandas as pd
from matplotlib import pyplot as plt
In [2]:
# loading the data
df = pd.read_csv('life-expectancy.csv', skiprows=1,
                 names=['Gebiet','Code','Jahr','Geburtenrate']) 
df.head()
Out [2]:

