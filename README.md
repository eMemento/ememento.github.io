# eMemento

Quelltext der Seite <https://ememen.to/>.

Einfaches HTML und CSS, ohne Build-Schritt, ohne Abhängigkeiten und ohne Anfragen an fremde Server.

## Aufbau

```
docs/                          wird von GitHub Pages veröffentlicht
  index.html                   Startseite (derzeit Platzhalter mit Logo)
  impressum/index.html         Impressum, erreichbar unter /impressum/
  datenschutz/index.html       Datenschutzerklärung, erreichbar unter /datenschutz/
  404.html                     erscheint bei unbekannten Adressen
  CNAME                        eigene Domain; nicht löschen, sonst verliert die Seite ihre Adresse
  .nojekyll                    GitHub Pages liefert die Dateien unverändert aus
  assets/css/style.css         Gestaltung; Markenfarben stehen als Variablen am Dateianfang
  assets/img/favicon.svg       Signet als Favicon
  assets/img/apple-touch-icon.png
  assets/img/og-image.png      Vorschaubild für geteilte Links (1200 × 630)
  assets/logo/                 Logo-Varianten als SVG (hell, negativ für den Dunkelmodus, Signet)
  assets/fonts/                Jost und Cormorant Garamond als woff2, mit Lizenz (SIL OFL 1.1)
```

Alles außerhalb von `docs/` wird nicht veröffentlicht.

## Lizenz

Der Quelltext steht unter der [Eclipse Public License 2.0](LICENSE). Davon ausgenommen sind:

- die Schriften in `docs/assets/fonts/`: SIL Open Font License 1.1, die Lizenztexte liegen daneben;
- Name und Logo von eMemento (`docs/assets/logo/`, Favicon, Touch-Icon und Vorschaubild in `docs/assets/img/`): alle Rechte vorbehalten.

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
| `_github-pages-challenge-eMemento.ememen.to` | TXT | Prüfwert aus den Pages-Einstellungen der Organisation; nicht löschen, sonst verfällt die Domain-Verifizierung |

Keine Wildcard-Einträge (`*.ememen.to`) anlegen:
[GitHub rät davon ab](https://docs.github.com/de/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Vor dem offiziellen Start

- [ ] Platzhaltertext, `description` und `og:`-Angaben in `docs/index.html` ersetzen
- [ ] `noindex` in `docs/index.html` entfernen (in `404.html`, Impressum und Datenschutz bleibt es)
- [x] Impressum und Datenschutzerklärung ergänzen
- [x] Vorschaubild für geteilte Links (`og:image`) ergänzen
- [x] Lizenz festlegen (`LICENSE`, siehe Abschnitt „Lizenz“)
