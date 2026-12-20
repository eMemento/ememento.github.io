# eMemento

Quelltext der Seite <https://ememen.to/>.

Einfaches HTML und CSS, ohne Build-Schritt, ohne Abhängigkeiten und ohne Anfragen an fremde Server.

## Aufbau

```
docs/                    wird von GitHub Pages veröffentlicht
  index.html             Startseite (derzeit Platzhalter)
  404.html               erscheint bei unbekannten Adressen
  CNAME                  eigene Domain; nicht löschen, sonst verliert die Seite ihre Adresse
  .nojekyll              GitHub Pages liefert die Dateien unverändert aus
  assets/css/style.css   Gestaltung; Farben stehen als Variablen am Dateianfang
  assets/img/favicon.svg
```

Alles außerhalb von `docs/` wird nicht veröffentlicht.

## Veröffentlichung

GitHub Pages ist auf den Zweig `main` und den Ordner `/docs` eingestellt
(Settings → Pages → Deploy from a branch). Jede Änderung auf `main` ist nach ein bis zwei Minuten online.

## Lokal ansehen

```sh
python3 -m http.server --directory docs
```

Danach <http://localhost:8000/> öffnen. Direkt als Datei geöffnet fehlen Gestaltung und Favicon,
weil die Pfade ab der Wurzel angegeben sind.

## Domain

Sollzustand beim DNS-Anbieter:

| Name            | Typ   | Wert                                                                                                         |
| --------------- | ----- | ------------------------------------------------------------------------------------------------------------ |
| `ememen.to`     | A     | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`                                   |
| `ememen.to`     | AAAA  | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`                   |
| `www.ememen.to` | CNAME | `ememento.github.io`                                                                                         |

Keine Wildcard-Einträge (`*.ememen.to`) anlegen:
[GitHub rät davon ab](https://docs.github.com/de/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Vor dem offiziellen Start

- [ ] Platzhaltertext, `description` und `og:`-Angaben in `docs/index.html` ersetzen
- [ ] `noindex` in `docs/index.html` entfernen (in `404.html` bleibt es)
- [ ] Impressum und Datenschutzerklärung ergänzen
- [ ] Vorschaubild für geteilte Links (`og:image`) ergänzen
- [ ] Lizenz festlegen (`LICENSE`)
