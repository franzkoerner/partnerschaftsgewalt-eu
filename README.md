# Partnerschaftsgewalt in EU-Staaten

Ländervergleichende Analyse der Diskrepanzen im Anzeigeverhalten von Partnerschaftsgewalt in EU-Staaten (2026).

Die Arbeit vergleicht polizeilich erfasste Fälle von Partnerschaftsgewalt mit den Ergebnissen von Prävalenzumfragen und untersucht, in welchen EU-Staaten die Dunkelziffer vermutlich höher ist als in anderen. Ergänzend werden Hilfsangebote wie Frauenhausplätze und Hilfetelefone aus den Länderberichten von WAVE einbezogen.

Die Arbeit als PDF: [Femicide.pdf](Femicide.pdf)

![Hell- und Dunkelfeld intimer Partnerschaftsgewalt](https://franzkoerner.com/projekte/partnerschaftsgewalt/hell-und-dunkelfeld.png)

*Polizeilich erfasste Fälle und Umfrageprävalenz je Land, ergänzt um fehlende Frauenhausplätze und Hilfetelefon-Standards.*

## Daten

Die Daten liegen im Ordner `data/`:

- polizeilich erfasste Fälle und Umfragedaten zu Partnerschaftsgewalt: Gender Statistics Database des European Institute for Gender Equality (EIGE)
- weibliche Bevölkerung: Eurostat
- Ländergrenzen: Eurostat GISCO, © EuroGeographics bezüglich der Verwaltungsgrenzen

Die Angaben zu Frauenhäusern und Hilfetelefonen stammen aus den WAVE Country Reports 2021 und 2025 und stehen direkt im Code.

## Ausführen

Benötigt werden R, Quarto, die Schrift New Computer Modern und die Pakete tidyverse, here, sf, patchwork, scales, ggrepel und showtext.

```         
quarto render Femicide.qmd
```