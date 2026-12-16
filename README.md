# Website-Prüf-Prompt: jeden Morgen wissen, ob Google und KI-Suchen deine Website erreichen

*English summary at the end.*

Ein Update, ein falscher Haken in WordPress oder eine neue Sperre beim Hoster, und eine wichtige Seite ist für Google nicht mehr erreichbar. Auf der Website selbst sieht man davon oft nichts. Auffallen würde es erst, wenn weniger Anfragen kommen.

Dieser Prompt lässt Claude jeden Morgen nachsehen. Ist alles in Ordnung, bekommst du einen Satz:

> Alles gut! Google und die KI-Suchen erreichen heute alle wichtigen Seiten.

Ist etwas Kritisches neu, steht dort, was es ist, auf welcher Adresse, warum es wichtig ist und was du tun kannst. Geändert wird an der Website nichts, solange du nicht zustimmst.

Von [Oliver Bock](https://theb2banswer.de), The B2B Answer.

## So richtest du ihn ein

Du brauchst Claude Code auf deinem Rechner. Für die Prüfung von außen reicht das. Mit einem SSH-Zugang zu einer WordPress-Website prüft Claude zusätzlich Entwürfe, Updates und PHP-Fehler.

1. Lege auf deinem Rechner einen leeren Ordner für die Prüfung an und öffne ihn in Claude Code.
2. Kopiere den ganzen Text aus [PROMPT.md](PROMPT.md) hinein und starte ihn einmal von Hand. Claude fragt nach deiner Website, nach WordPress und SSH, nach der Person oder dem Unternehmen dahinter und nach deinen wichtigsten Seiten.
3. Sieh dir die Seitenliste an, die Claude daraus macht, und sag, was fehlt oder weg kann.
4. Lege den Prompt als tägliche geplante Aufgabe auf deinem Rechner an, im selben Ordner. Der Rechner muss zu dieser Zeit laufen.

Die Antworten, die Seitenliste und die täglichen Berichte liegen im Unterordner `checks/` auf deinem Rechner. Dort kannst du alles nachlesen und die Seitenliste jederzeit ändern.

## Was geprüft wird

| Bereich | Frage dahinter |
|---|---|
| robots.txt und Bots | Dürfen Google, ChatGPT, Claude und Perplexity die Seiten lesen? |
| Indexierung | Trägt eine wichtige Seite versehentlich noindex? |
| Sitemap | Lädt sie, und antworten die Seiten darin? |
| Struktur je Seite | Gibt es eine H1, einen eigenen Titel und den richtigen Canonical? |
| Weiterleitungen und Links | Führt eine alte Adresse ins Leere? |
| Strukturierte Daten | Ist erkennbar, wer hinter der Website steht? |
| Technik | Wie schnell lädt die Startseite, welche Updates und PHP-Fehler gibt es? |

Gemeldet wird nur, was Google oder KI-Suchen den Zugang zu wichtigen Seiten nimmt. Alles andere steht im Tagesbericht.

## Was du wissen solltest

- **Stand der Tests:** Am 16.12.2026 lief der Prompt an einer WordPress-Website mit SSH-Zugang, einmal als erster Lauf und zweimal als Folgelauf. Zwei absichtlich eingebaute Fehler hat er gemeldet. Danach kamen kleine Ergänzungen dazu. Ohne SSH und ohne WordPress ist er noch nicht getestet.
- **Grenze bei Bots:** Claude ruft die Seiten mit der Kennung von GPTBot und ClaudeBot auf. Sperrt ein Hoster nach IP-Adressen, fällt das so nicht auf.
- **Keine Aussage über Rankings:** Der Prompt prüft, ob deine Seiten erreichbar sind. Ob sie gefunden und empfohlen werden, ist eine andere Frage.
- **Zugangsdaten:** Claude fragt laut Prompt nie nach Passwörtern. Gib auch von dir aus keine in den Chat.

## Fehler gefunden?

Öffne gern ein Issue und beschreibe, was Claude gemeldet hat und was tatsächlich los war. Lass Zugangsdaten und private Adressen dabei weg.

## Lizenz

MIT, siehe [LICENSE](LICENSE). Du darfst den Prompt frei verwenden, ändern und weitergeben.

---

## English summary

A German-language prompt for Claude Code that checks every morning whether Google and AI search engines can still reach your website. On the first run it asks which website to check and which pages matter most. After that it reports only new critical problems, otherwise a single line saying all is well. It only reads and changes nothing without your consent. Tested on one WordPress site with SSH access; not yet tested without SSH. MIT licensed.
