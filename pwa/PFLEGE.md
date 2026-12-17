# WHL PWA – Pflegeanleitung

Diese PWA lebt von den Fragen. Sie sitzt unter `pwa/` im Projektordner und ist eine statische Web-App ohne Build-Step, ohne Framework, ohne Tracking durch Dritte.

## Aufbau

```
pwa/
├── index.html          Start-Screen, Modus- und Kategorie-Auswahl
├── quiz.html           Session, eine Frage pro Bildschirm
├── ergebnis.html       Score, Highscore, Wiki-Brücke, Teilen
├── manifest.json        Web-App-Manifest (App-Name, Farben, Icons)
├── sw.js               Service Worker, network-first mit Offline-Cache (whl-pwa-v6)
├── css/
│   └── whl-pwa.css     WHL-Designtokens, Mobile-Layout, Modus-Akzente, Animationen
├── js/
│   ├── datenloeschen.js  Knopf „Gespeicherte Daten löschen“ mit Rückfrage
│   ├── whl.js          Datenladen, Storage, Helfer, Modi-Akzente
│   ├── app.js          Start-Screen, Modus- und Kategorie-Auswahl, bester Run
│   ├── quiz.js         Session, Timer, Tap-Moment, Fall-Szene, Schwierigkeit
│   ├── share.js        Ergebnis, persönliche Texte, Tier-Badges, Artikelliste, neue Runde
│   ├── daily.js        Frage des Tages auf der Startseite
│   └── sticker.js      Sticker-Auswahl pro Kategorie und Modus
├── data/
│   ├── questions.js    Fragenkatalog als ESM-Modul (Single Source of Truth)
│   └── resultateTexte.js  Persönliche Ergebnis-Texte pro Modus und Stufe
├── icons/
│   ├── icon.svg        App-Icon, Standard
│   └── icon-maskable.svg   App-Icon, maskable (Android)
├── sticker/            SVG-Sticker für Tier-Stempel (Kategorien + Szenen)
│   ├── pfote.svg  blatt.svg  sonne.svg  piepmatz.svg
│   ├── kralle.svg  feder.svg  flosse.svg
│   └── hund.svg  katze.svg  welli.svg  meeri.svg
│       halsband.svg  fenster.svg  kaefig.svg  napf.svg
└── PFLEGE.md           Diese Datei
```

Hinweis: `data/questions.json` ist nur noch ein Deprecated-Eintrag und wird nicht geladen. Die kanonische Datenquelle ist `data/questions.js`.

## Modi

Die PWA kennt drei Spielweisen mit eigenem Fragenpool, eigener Akzentfarbe und eigenem Highscore:

| Modus | Kürzel | Akzent | Wann passt er |
| --- | --- | --- | --- |
| `klassisch` | Klassisch | warmes Grün (#2A7B6F) | Wiki-Wissen gemischt, eine Frage pro Bildschirm, vier Karten |
| `mythen` | Mythen-Check | ruhiges Blau (#3C6B95) | Was stimmt wirklich? Zwei große Buttons „Stimmt“ / „Stimmt nicht“ |
| `fall` | Fall-Entscheidung | warmes Orange (#D97A3B) | Was tust du konkret? Alltagssituationen mit vier Karten + Fall-Sticker-Szene |

Modi-Definitionen liegen oben in `data/questions.js` unter dem `modes`-Export. Die Akzentfarben liegen in `js/whl.js` unter `MODE_AKZENTE` und werden per JS auf `document.documentElement` als `--mode-accent`, `--mode-accent-light` und `--mode-tap-glow` gesetzt. Fallback ist jeweils das Klassisch-Grün.

## Eine Frage anlegen oder ändern

Bearbeite `data/questions.js`. Jede Frage ist ein Objekt im `questions`-Export. Pflichtfelder:

| Feld | Bedeutung |
| --- | --- |
| `id` | Eindeutige ID, Schema `<kategorie>-<thema>-<zahl>` |
| `mode` | Schlüssel aus dem `modes`-Export: `klassisch`, `mythen` oder `fall` |
| `category` | Schlüssel aus dem `categories`-Export: `hunde`, `katzen`, `kleintiere`, `voegel`, `exoten`, `pferde`, `tierschutz` (tierartübergreifend: Adoption, Qualzucht, Zucht, Notfall, Urlaub) |
| `difficulty` | `leicht`, `mittel` oder `knifflig`. Bestimmt die Reihenfolge in der Runde und die Punkte im Quiz-Header |
| `text` | Die Frage, kurz, konkret, ohne Belehr-Ton |
| `options` | Genau vier Antworten, alle plausibel und etwa gleich lang (nur `vierKarten`) |
| `correctIndex` | Index der richtigen Antwort, 0–3 (nur `vierKarten`) |
| `explanation` | 1–3 Sätze, warm und ohne erhobenen Zeigefinger |
| `wikiPath` | Wiki-Pfad relativ zur Domain, mit führendem `/`. Die Seite muss im Repo existieren |
| `sourceRef` | Vollständige URL auf dieselbe Wiki-Seite |

Optionale Felder pro Frage:

| Feld | Modi | Bedeutung |
| --- | --- | --- |
| `interaktion` | alle | `"vierKarten"` (Default) oder `"jaNein"`: wechselt das Antwortlayout |
| `correctJaNein` | `mythen` | `true` = „Stimmt“, `false` = „Stimmt nicht“. Pflicht bei `interaktion: "jaNein"`; `options` und `correctIndex` entfallen dann |
| `sticker` | `fall` | Array von Sticker-Namen aus `pwa/sticker/` ohne `.svg`, 1–2 Stück; Fallback pro Kategorie wenn leer |

Beispiel-Eintrag (Klassisch):

```js
{
  id: "hunde-allein-001",
  mode: "klassisch",
  interaktion: "vierKarten",
  category: "hunde",
  difficulty: "leicht",
  text: "Drei Bürotage pro Woche dauern jeweils acht Stunden. Welche Lösung ist für einen erwachsenen Hund wirklich tragfähig?",
  options: [
    "Eine verlässliche Betreuung oder Zwischenrunde unterbricht den Tag",
    "Eine lange Morgenrunde gleicht einen ganzen Arbeitstag allein aus",
    "Im Garten zählt die Zeit nicht als Alleinsein",
    "Nach ein paar Wochen gewöhnt sich jeder Hund an acht Stunden"
  ],
  correctIndex: 0,
  explanation: "Hunde sind soziale Lebewesen. Für die meisten erwachsenen Hunde sind etwa vier Stunden allein bereits die obere Grenze.",
  wikiPath: "/hunde/allein-zu-hause/",
  sourceRef: "https://wahre-haustierliebe.de/hunde/allein-zu-hause/"
}
```

Beispiel-Eintrag (Mythen-Check, jaNein):

```js
{
  id: "mythen-katzen-einzelgaenger-001",
  mode: "mythen",
  interaktion: "jaNein",
  correctJaNein: false,
  category: "katzen",
  difficulty: "leicht",
  text: "„Katzen sind Einzelgänger und leben am liebsten allein.“",
  explanation: "Katzen jagen allein, leben aber nicht automatisch allein. …",
  wikiPath: "/katzen/sozialverhalten/",
  sourceRef: "https://wahre-haustierliebe.de/katzen/sozialverhalten/"
}
```

Die Frage „Stimmt das wirklich?“ steht schon als Kicker über der Aussage. Der Fragetext ist deshalb nur die Aussage in Anführungszeichen. Aussagen, die stimmen, und solche, die nicht stimmen, sollten sich ungefähr die Waage halten, sonst lernt man die Antwort statt des Wissens.

Beispiel-Eintrag (Fall-Entscheidung, mit Sticker):

```js
{
  id: "fall-hund-stadtfest-001",
  mode: "fall",
  interaktion: "vierKarten",
  sticker: ["hund", "halsband"],
  category: "hunde",
  text: "Am Wochenende ist Stadtfest mit Musik und Gedränge. Dein Hund läuft sonst gut an der Leine mit. Was tust du?",
  options: [ /* vier Antworten */ ],
  correctIndex: 1
}
```

Nach jeder Änderung: die `version`-Konstante oben in `data/questions.js` auf YYYY-MM-DD.N setzen, zum Beispiel `2026-09-30.1`. Die Version wird nicht mehr im Browser gespeichert; einen Hinweis „Neue Fragen“ gibt es nicht mehr. Online lädt der Service Worker ohnehin immer den aktuellen Stand.

Damit eine Frage eine Herausforderung bleibt, darf die richtige Antwort nicht an der Länge oder an ihrer Ausführlichkeit erkennbar sein. Falschantworten sind plausible Irrtümer, keine offensichtlichen Unsinnsantworten.

Wenn neue Sticker oder Dateien hinzukommen, müssen sie unter `pwa/` abgelegt und in `pwa/sw.js` (`APP_SHELL`) eingetragen werden, damit der Service Worker sie offline vorhält. Nur dann wird auch `CACHE_VERSION` erhöht.

## Runden und Wiederholung

- Eine Runde hat höchstens 10 Fragen (`QUIZ_SIZE` in `js/whl.js`).
- Die App merkt sich gespielte Fragen im Gerät und zieht zuerst Fragen, die noch nicht dran waren. Erst wenn ein Pool durch ist, kommen bekannte Fragen wieder.

## Frage des Tages

- Die Startseite zeigt jeden Tag eine Frage aus dem gesamten Katalog, für alle Menschen am selben Tag dieselbe. Ausgewählt wird sie über das Datum, ohne Server.
- Sie wird direkt auf der Startseite beantwortet, mit Erklärung und Wiki-Link. Wer sie beantwortet hat, sieht bis Mitternacht das Ergebnis.
- „X Tage in Folge dabei“ zählt Tage, an denen jemand mitgespielt hat, egal ob richtig oder falsch. Verpasst man einen Tag, beginnt die Serie neu.
- Kommen neue Fragen dazu, kann sich die Frage des laufenden Tages ändern. Das ist gewollt einfach gehalten.

## Tap-Moment (Game-Design-Hebel)

Der Tipper auf eine Antwort ist der lebendigste Moment der App. Visuelle Reaktion, kein Sound:

- **Richtig**: warmes Glow (mode-spezifische Akzentfarbe), kleines SVG-Piktogramm blendet kurz seitlich der Antwortkarte ein (`headerSticker`/`tapSticker`).
- **Falsch**: kurze Shake-Animation (CSS-Keyframes `whl-shake`), kleines Piktogramm erscheint. Nach 380 ms leuchtet die richtige Antwort warm nach.
- **`prefers-reduced-motion: reduce`**: Animationen werden deaktiviert, Piktogramme und Farben bleiben sichtbar, die Runde läuft normal weiter.

## Spannungsbogen und WHL-Wärme

- Jede Runde wird zufällig gezogen und dann von leicht nach knifflig sortiert. Die drei Punkte im Quiz-Header zeigen die Schwierigkeit der aktuellen Frage aus dem Feld `difficulty`.
- Tier-Sticker neben der Fragenummer, passend zur Kategorie (`headerSticker` aus `js/sticker.js`).
- Persönliche Ergebnis-Texte: pro Modus und Stufe (niedrig / mittel / hoch) liegt ein Pool von Sätzen in `data/resultateTexte.js`. Generiert wird via `baueResultatText(mode, score, total)`. Die Artikelliste steht auf der Ergebnisseite unter dem Ergebnis, die Texte verweisen deshalb nach „unten“.
- Die Artikelliste zeigt zuerst die Artikel zu falsch beantworteten Fragen („Nachlesen lohnt sich“), danach die gewussten. Mehrere Fragen zu einem Artikel ergeben einen Eintrag.
- „Noch eine Runde“ startet sofort eine neue Runde mit demselben Modus und Thema.
- Sammlung freigeschalteter Tierarten auf der Ergebnis-Seite zeigt die in der Runde vorgekommenen Kategorien mit Sticker.
- Startseite zeigt pro Thema, wie viele Fragen eine Runde im gewählten Modus hat. Themen ohne Fragen sind gesperrt.
- „Dein bester Run“ auf der Startseite ist der beste Anteil richtiger Antworten über alle Modi und Themen.

## Farben und Tonalität

Das Stylesheet lebt von den WHL-Designtokens. Neue Komponenten greifen diese Farben auf:

| Variable | Wert | Verwendung |
| --- | --- | --- |
| `--primary` | `#2A7B6F` | Klassisch-Akzent, primäre Buttons |
| `--primary-dark` | `#1F5F56` | Hover, geteilte Inhalte |
| `--secondary` | `#C2553A` | Warnungen, falsche Antwort |
| `--accent` | `#E8A73D` | Belohnungen, Streak |
| `--bg` | `#F8F6F2` | Hintergrund |
| `--bg-alt` | `#F0EDE8` | Karten-Hintergrund, Erklärungs-Box |
| `--text` | `#2D2926` | Standardtext |
| `--text-muted` | `#6B6560` | Sekundärtext, Hinweise |
| `--mode-accent` | je nach Modus | Akzentfarbe der aktiven Runde |
| `--mode-accent-light` | je nach Modus | Helle Variante für Hintergründe |
| `--mode-tap-glow` | je nach Modus | Glow-Farbe beim Tap-Moment |

Neue Texte sind warm, kurz und ohne Belehrung. Beispiel: „Stimmt." statt „Korrekt!".

## Mechanik-Regeln

- Drei Quiz-Modi mit eigenem Fragenpool, eigener Akzentfarbe und eigenem Highscore.
- Kein Multiplayer, keine Lobby, keine Jagd, kein Risiko.
- Timer-Ring ist sanft (30 Sekunden), färbt sich erst spät um; keine Eile, kein „On Fire"-Pathos. Er pausiert, solange die App im Hintergrund ist.
- Antwortpositionen werden pro Frage zufällig gemischt (nur „vierKarten“), damit das Auge nicht auswendig lernt.
- jaNein-Modus zeigt zwei feste Buttons ohne Mischen.
- Streak-Toast ab drei Treffern in Folge, kein Punktezähler über den Score hinaus.
- Erklärung pro Antwort, Wiki-Brücke immer mit dabei.
- Highscore bleibt in `localStorage`, niemals im Netz, getrennt pro Modus und Kategorie.
- Keine Cookies, kein Tracking durch Dritte, keine externe Analytics. Einzige Messung: der cookiefreie Webworks-Zähler (`stats.jan-erik-andersen.de`), eingebunden per Skriptzeile im Kopf jeder Seite.
- Sharing läuft über die Web Share API; Fallback ist die Zwischenablage.

## Test vor dem Live-Deploy

1. Im Browser öffnen: `https://wahre-haustierliebe.de/pwa/`.
2. Jeden Modus einmal komplett durchspielen (Klassisch, Mythen-Check, Fall-Entscheidung).
3. Auf dem Handy die Seite aufrufen, „Zum Startbildschirm hinzufügen" antippen.
4. Flugmodus aktivieren, prüfen, ob die App weiterläuft.
5. Wiki-Link in einer Antwort antippen, prüfen, ob die echte Wiki-Seite öffnet.
6. Highscore nach Reload prüfen: sowohl pro Modus als auch nach Kategorie.
7. Im Betriebssystem „Bewegung reduzieren" aktivieren, prüfen, ob Tap-Moment ohne Animation, aber mit sichtbarem Piktogramm erscheint.

## Bekannte Grenzen

- PWA-Icons liegen als SVG vor. Manche Apple-Versionen verlangen PNG. Falls apple-touch-icon als PNG gebraucht wird, einmal als 180 × 180 px aus `icons/icon.svg` rendern und als `icons/apple-touch-icon.png` ablegen, dann in den HTML-Head-Dateien wieder einbinden.
- Der Fragenkatalog hat 280 Fragen in drei Modi (122 Klassisch, 115 Mythen-Check, 43 Fall-Entscheidung) aus rund 70 Wiki-Seiten. Pferde und Exoten haben noch wenige Fall-Fragen. Eine Lektoratsliste aller Fragen liegt in `docs/quiz-lektorat.md` und wird bei größeren Änderungen neu erzeugt.
- Push-Benachrichtigungen sind bewusst nicht im MVP: die PWA läuft statisch ohne Server.
- Die Beta ist seit dem 11. Oktober 2026 beendet. Seitdem verlinkt der Footer jeder Website-Seite das Quiz als „Lern-Quiz“ (Quelle: `src/site-source.html`, für die Abgabealter-Seite `docs/hunde-abgabealter-page-draft.html`). Für Suchmaschinen bleibt es gesperrt: `robots.txt` mit `Disallow: /pwa/`, kein Eintrag in `sitemap.xml` oder `ai/pages.json` und damit auch nicht in `llms.txt` oder `llms-full.txt`.

## Werkzeuge

Neue Fragen schreiben, prüfen und einführen: siehe `tools/quiz/README.md`. Vor jedem Commit am Katalog muss `node tools/quiz/merge.mjs` „Probleme 0“ melden.

## Quellenpflicht

Jede Frage hat einen `wikiPath` auf eine bestehende Seite und einen `sourceRef` auf dieselbe Seite. Die Aussage in Antwort und Erklärung muss dort stehen. Wird eine Wiki-Seite umbenannt oder entfernt, müssen die Fragen dazu mitgepflegt werden. Keine Frage ohne Wiki-Anker.

## Updates und Cache

Der Service Worker holt online immer zuerst den aktuellen Stand vom Server und fällt nur offline auf den Cache zurück. Nach einem Deploy sieht man die neue Fassung deshalb beim nächsten Laden, ohne Cache-Buster und ohne App-Neustart.

## Gespeicherte Daten

Das Quiz legt nur diese Einträge im Gerät an (keine Cookies, keine Übertragung):

| Schlüssel | Ort | Inhalt | Dauer |
| --- | --- | --- | --- |
| `whl_quiz_highscore_v2` | localStorage | Highscores je Modus und Kategorie, bester Run | bis zum Löschen |
| `whl_quiz_seen_v1` | localStorage | IDs gesehener Fragen (höchstens 400), damit neue Fragen zuerst kommen | bis zum Löschen |
| `whl_quiz_daily_v1` | localStorage | Tagesfrage: Datum, Antwort, Serie, Summen | bis zum Löschen |
| `whl_quiz_session_v2` | sessionStorage | laufende Runde | bis der Tab geschlossen wird |
| Cache `whl-pwa-v*` | Cache des Service Workers | App-Dateien für den Offline-Betrieb | bis zum Löschen oder zur nächsten Cache-Version |

Der frühere Schlüssel `whl_quiz_version_seen` entfällt; vorhandene Reste werden beim Start entfernt.

Der Knopf „Gespeicherte Daten löschen“ (Startseite und Ergebnisseite, `js/datenloeschen.js`, Logik `clearAllQuizData()` in `js/whl.js`) fragt nach und entfernt dann diese Schlüssel, meldet den Service Worker ab und löscht alle Caches mit Präfix `whl-pwa-`. Fremde Schlüssel der Hauptseite (gleiche Domain) bleiben unberührt. Danach lädt die Startseite mit `?geloescht=1` neu; das registriert den Service Worker nicht sofort wieder. Wer einen neuen Schlüssel einführt, trägt ihn in `STORAGE_KEYS` ein, sonst wird er nicht mitgelöscht.
