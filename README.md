# RepertwaveBot

Das ist der Crawler von [Repertwave](https://repertwave.de). Hier steht offen, was er tut, was er
nicht tut und wie Sie ihn aussperren. Wenn Sie ihn in Ihren Server-Logs gefunden haben, sind Sie
hier richtig.

> *English summary at the end.*

## Woran Sie ihn erkennen

```
RepertwaveBot/1.0 (+https://repertwave.de/bot; crawler@repertwave.de)
```

Für `robots.txt` lautet der Name `RepertwaveBot`. Jede Anfrage trägt diese Kennung. Eine
Anfrage mit anderer Kennung stammt nicht von uns.

## Was er tut

Er besucht öffentlich erreichbare Websites von Betrieben in Deutschland und prüft ihren
technischen Zustand: Verschlüsselung, Darstellung auf dem Handy, eingesetzte Software und deren
Versionen, Funktionen wie Online-Shop oder Terminbuchung, dazu Mail- und DNS-Einstellungen.

- **Wenige Seiten:** etwa einmal im Monat höchstens 5 Seiten je Website, also Startseite,
  Impressum und gegebenenfalls Kontakt und Karriere. Verlinkt die Startseite eine Terminbuchung
  oder einen Shop, kommt höchstens eine solche Seite hinzu.
- **Langsam:** nie zwei Anfragen gleichzeitig an dieselbe Website, mindestens 2 Sekunden Pause
  zwischen zwei Abrufen, zusätzlich eine Grenze je Server-Adresse.
- **Nur HTML:** keine Bilder, Videos oder Dateien, keine Screenshots, kein JavaScript.
- **Keine Sicherheitstests:** kein Port-Scan, keine Anmelde-Versuche, kein Ausprobieren von
  Pfaden wie `/wp-admin` oder `/.env`.

## Was er beachtet

| Signal | Was passiert |
|---|---|
| `robots.txt` mit `Disallow` | Gesperrte Pfade ruft er nicht ab. |
| `Crawl-delay` in `robots.txt` | Wird eingehalten (bis 60 Sekunden). Wer mehr verlangt, bekommt nur einen einzigen Abruf. |
| `429 Too Many Requests` und `503` | Er wartet (auch `Retry-After`) und versucht es höchstens ein paar Mal. |
| `/.well-known/tdmrep.json` | Ein Vorbehalt gegen Text- und Data-Mining wird beachtet. |
| Header `tdm-reservation: 1` | ebenso |
| `<meta name="tdm-reservation" content="1">` | ebenso |

## So sperren Sie ihn

Nur unseren Crawler, ganze Website:

```
User-agent: RepertwaveBot
Disallow: /
```

Weitere Beispiele liegen im Ordner [`beispiele/`](beispiele/): nur einzelne Bereiche sperren,
längere Pausen verlangen, Vorbehalt per `tdmrep.json`.

**Wichtig:** `robots.txt` verhindert neue Abrufe. Was wir schon gespeichert haben, löscht erst der
Widerspruch.

## Widerspruch und Auskunft

- **Widerspruch:** [repertwave.de/widerspruch](https://repertwave.de/widerspruch). Domain eintragen,
  fertig. Sie müssen nichts nachweisen und nichts begründen. Wir löschen sofort alle Daten zur
  Domain, auch in Sicherungen, und rufen sie nie wieder ab. Übrig bleibt nur ein Sperrvermerk: eine
  Prüfsumme der Domain, nicht der Name im Klartext.
- **Auskunft:** [repertwave.de/auskunft](https://repertwave.de/auskunft). Dort sehen Sie alles, was
  wir zu Ihrer Domain gespeichert haben. Weil das nur Sie etwas angeht, belegen Sie vorher mit einer
  Datei oder einem Meta-Tag, dass Ihnen die Website gehört.

## Was gespeichert wird

- Technische Merkmale der Website, mit Datum, wenn sich etwas ändert.
- Aus dem Impressum nur Rechtsform, Postleitzahl, Ort und die Adresse der Impressum-Seite. Den
  Firmennamen nur bei juristischen Personen (GmbH, AG, e. V. …).
- Keine E-Mail-Adressen und Telefonnummern als eigene Angabe. Ob eine Website sie nennt, steht nur
  als Ja oder Nein da.
- Das HTML von Startseite und Kontaktseite höchstens 90 Tage, vorher ohne E-Mail-Adressen und
  Telefonnummern. Vom Impressum speichern wir kein HTML.
- Die Auswertung einer Website löschen wir spätestens 36 Monate nach dem letzten Abruf.

Alles Weitere steht in der [Datenschutzerklärung, Teil B](https://repertwave.de/datenschutz#betriebe)
und auf [repertwave.de/bot](https://repertwave.de/bot). Diese Seite ist maßgeblich, wenn sich etwas
widerspricht.

## Wofür das alles?

Repertwave hilft Webagenturen und Freelancern, Betriebe zu finden, deren Website Arbeit braucht,
und sagt dazu, woran man das erkennt. Die Summen daraus veröffentlichen wir offen in der
[Webseiten-Statistik Deutschland](https://github.com/repertwave/webseiten-statistik).

## Kontakt

crawler@repertwave.de. Ein Problem mit dem Crawler können Sie auch hier als Issue melden. Bitte
schreiben Sie dort keine persönlichen Daten hinein.

---

## English summary

**RepertwaveBot** visits public websites of businesses in Germany about once a month, fetches at
most 5 HTML pages per site (no images, no JavaScript, no security probing), waits at least
2 seconds between requests and never sends parallel requests to the same site. It obeys
`robots.txt` (including `Crawl-delay` up to 60 s), backs off on 429/503 and respects TDM
reservations (`tdmrep.json`, `tdm-reservation` header or meta tag).

Block it with:

```
User-agent: RepertwaveBot
Disallow: /
```

To have stored data deleted, use [repertwave.de/widerspruch](https://repertwave.de/widerspruch).
No proof of ownership required. Contact: crawler@repertwave.de

## Lizenz

Der Text steht unter [CC BY 4.0](LICENSE). Die Dateien in `beispiele/` sind gemeinfrei (CC0): Übernehmen Sie sie einfach in Ihre eigene `robots.txt`.
