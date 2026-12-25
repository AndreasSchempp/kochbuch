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
3. **Einkaufsliste verbinden:** Dort Mehr › Einladungscode kopieren, im Kochbuch unter Mehr einfügen. Den Code nie ins Repo legen.
4. **Fotos teilen:** In Firebase unter Firestore › Regeln `'fotos'` ergänzen und veröffentlichen:

```
allow read, write: if room.size() >= 20 && col in ['items', 'favs', 'meta', 'fotos'];
```

Ohne diese Regel bleiben Fotos auf dem jeweiligen Gerät.
