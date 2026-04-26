# clipper
Der E-Reader Kindle verfügt über die Möglichkeit, beim Lesen Markierungen im gelesenen Text anzulegen. Diese werden im Dateisystem des Kindle in einer Datei "My Clippings.txt" in einem speziellen Klartext-Format gespeichert. Die Einträge enthalten (in dieser Reihenfolge): 

1. Quelle
2. Informationen zur Markierung
3. Text der Markierung (zwischen einer Leerzeile und dem Muster ==========)

Aufgabe von **clipper** ist es, diese Datei zu lesen und in ein Markdown-Format zu bringen, das nur die nötigen Informationen enthält und problemlos mit einem Texteditor (z.B. Word) weiter bearbeitet werden kann.

Hier ein Auszug aus "My Clippings.txt":

```
Trauma und Beziehungen heilen: Bindungsmuster verstehen und Vertrauen aufbauen – Nähe zulassen, Konflikte meistern und gesunde Partnerschaften gestalten (Trauma verstehen und heilen) (German Edition) (Maren, Clara)
- Deine Markierung auf Seite 62 | bei Position 775-776 | Hinzugefügt am Samstag, 7. März 2026 08:24:53

Denn wer klar Grenzen zieht, schafft Raum für echte Nähe – Nähe, die freiwillig ist, nicht erzwungen.
==========
Trauma und Beziehungen heilen: Bindungsmuster verstehen und Vertrauen aufbauen – Nähe zulassen, Konflikte meistern und gesunde Partnerschaften gestalten (Trauma verstehen und heilen) (German Edition) (Maren, Clara)
- Deine Markierung auf Seite 62 | bei Position 776-777 | Hinzugefügt am Samstag, 7. März 2026 08:25:34

Doch eine Mauer schließt ab, während eine Grenze definiert.
==========
```

Und so soll die Ausgabe aussehen:


# Maren, Clara: Trauma und Beziehungen heilen: Bindungsmuster verstehen und Vertrauen aufbauen – Nähe zulassen, Konflikte meistern und gesunde Partnerschaften gestalten

*Seite 62, Position 775-776*

```
Denn wer klar Grenzen zieht, schafft Raum für echte Nähe – Nähe, die freiwillig ist, nicht erzwungen.
```
---
*Seite 62, Position 776-777*

```
Doch eine Mauer schließt ab, während eine Grenze definiert.
```
---
