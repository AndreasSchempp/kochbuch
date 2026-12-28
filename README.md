# Kochbuch

Unser Kochbuch als App: https://andreasschempp.github.io/kochbuch/

## Aufbau

- `recipes.json`: alle Rezepte, die einzige maßgebliche Quelle (Mengen für 2 Personen)
- `bilder/`: Bilder je Rezept, optional. Ohne Bild zeigt die App einen gezeichneten Teller.
- `index.html`: die App
- `sw.js`: hält die App offline startfähig. Bei jeder Änderung die Nummer in `CACHE` erhöhen.

## Einrichten

1. **GitHub Pages:** Settings › Pages › Branch `main`, Ordner `/ (root)`, Save.
2. **Auf dem Handy:** Seite öffnen und zum Home-Bildschirm hinzufügen.
3. **Zutaten:** werden als Text exportiert. Die Verbindung zur Einkaufsliste und geteilte Fotos sind im Code vorbereitet, aber ausgeschaltet (`LINK` in `index.html`).

Favoriten, Fotos, Wochenplan und eigene Ideen liegen nur im Browser des jeweiligen Geräts.
