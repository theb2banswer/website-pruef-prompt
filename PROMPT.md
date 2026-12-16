Dieser Check läuft jeden Morgen. Prüfe meine Live-Website auf alles, was Google oder KI-Suchen den Zugang zu meinen Seiten erschwert. Du liest dabei nur und änderst nichts. Auf dem Server legst du keine Dateien an, leerst keinen Cache und änderst keine Einstellung.

Erster Lauf: zuerst nach der Website fragen
- Schau in `checks/website.md` auf meinem Rechner, neben dieser Routine. Steht dort schon eine Website, nimm sie und frag nicht noch einmal.
- Fehlt die Datei, stell mir diese Fragen und warte auf meine Antwort, bevor du etwas prüfst:
  1. Welche Website soll ich prüfen? (Domain, zum Beispiel beispiel.de)
  2. Läuft sie mit WordPress, und wie heißt der SSH-Zugang auf diesem Rechner? In welchem Ordner auf dem Server liegt WordPress, falls du es weißt? Ohne SSH prüfe ich nur von außen.
  3. Geht es auf der Website um eine Person oder um ein Unternehmen, und wie ist der Name?
  4. Welche Seiten sind dir am wichtigsten?
- Frag nie nach Passwörtern oder Schlüsseln.
- Ruf die Domain auf, zeig mir Titel und endgültige Adresse und lass dir bestätigen, dass es die richtige Website ist. Speichere dann alle Angaben in `checks/website.md`. Diese Website heißt unten DOMAIN.
- Leg `checks/wichtige-seiten.txt` an: die Startseite, die von mir genannten Seiten, dazu alle Seiten aus der Sitemap, die ein Angebot beschreiben, und die Kontaktseite, je eine URL pro Zeile und höchstens 25. Blogbeiträge, Impressum und Datenschutz gehören nicht hinein. Danach nimmst du bei jedem Lauf genau diese Liste, bis ich sie ändere.
- Prüf beim ersten Lauf alles einmal vollständig, auch die ganze Sitemap. Zeig mir danach die Seitenliste und alles Kritische, das schon besteht, oder schreib, dass nichts Kritisches besteht.

Bei jedem Lauf
- Prüfe von außen mit curl, so wie ein Suchmaschinen-Bot die Seite sieht. Mit SSH und WordPress nimmst du zusätzlich WP-CLI. Punkte mit dem Zusatz „mit SSH“ lässt du sonst aus und vermerkst das im Bericht.
- Speichere in `checks/urls.txt` alle veröffentlichten URLs, immer alle aus der Sitemap, mit SSH zusätzlich die aus `wp post list --post_type=any --post_status=publish --fields=ID,url` samt ID. Vergleiche vorher mit dem letzten Stand. Eine URL, die dort stand und jetzt fehlt, rufst du auf.
- Lies den letzten Bericht und prüf jeden Punkt, der dort als offen steht, noch einmal, bis er behoben ist oder ich sage, dass er sich erledigt hat.
- Den Status jeder URL aus der Sitemap prüfst du beim ersten Lauf und danach montags, an den anderen Tagen nur die Seiten aus `wichtige-seiten.txt`.

1. robots.txt und Zugang für Bots
   - Ist sie erreichbar und antwortet mit Status 200?
   - Sperrt sie nichts, was gefunden werden soll: Seiten, Beiträge, Bilder, CSS und JavaScript?
   - Steht die Sitemap darin?
   - Lässt sie die KI-Bots zu: GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended?
   - Beginnt jede Disallow-Zeile, die einen Pfad nennt, mit einem Schrägstrich oder einem Sternchen?
   - Antwortet die Startseite auch den Kennungen GPTBot und ClaudeBot mit 200 (`curl -A`)? Sperren beim Hoster stehen nicht in der robots.txt.
   - Leitet http:// mit 301 direkt auf https:// weiter?

2. Indexierung
   - Keine Seite aus `wichtige-seiten.txt` trägt noindex, weder im Meta-Tag noch im HTTP-Kopf X-Robots-Tag.
   - Mit SSH: „Suchmaschinen davon abhalten“ ist ausgeschaltet (`wp option get blog_public` ergibt 1).
   - Mit SSH: Private Seiten und Entwürfe tauchen nirgends öffentlich auf, weder in der Sitemap noch im Menü oder in internen Links.

3. Sitemap
   - Die in der robots.txt genannte Sitemap lädt. Fehlt die Angabe, versuch https://DOMAIN/sitemap_index.xml, /sitemap.xml und /wp-sitemap.xml.
   - Jede URL darin antwortet direkt mit 200, ohne Weiterleitung (nur beim ersten Lauf und montags).
   - Darin stehen keine Testseiten oder Anhang-Seiten.

4. Struktur je Seite aus `wichtige-seiten.txt`
   - Status 200.
   - Genau eine H1.
   - Ein eigener Title und eine eigene Meta-Beschreibung, keine doppelt.
   - Der Canonical zeigt auf die Seite selbst.
   - Die Seite ist von der Startseite oder aus dem Menü mit einem Klick erreichbar.

5. Weiterleitungen und Links
   - Hat sich seit dem letzten Lauf eine URL geändert, leitet die alte mit 301 direkt auf die neue weiter, ohne Kette.
   - Kein interner Link auf den wichtigen Seiten führt auf eine 404.

6. Strukturierte Daten (JSON-LD)
   - Auf der Startseite steht je nach Angabe in `website.md` eine Person (name, jobTitle, description, image, url, sameAs) oder ein Unternehmen (name, url, logo, description, sameAs).
   - In sameAs stehen die eigenen Profile, zum Beispiel LinkedIn.
   - Das JSON-LD ist gültig, und es gibt keine zwei widersprüchlichen Angaben zur selben Person oder zum selben Unternehmen.

7. Technik
   - Ladezeit der Startseite: fünf Abrufe mit `curl -w "%{time_total}"`, davon der mittlere Wert, im Vergleich zum letzten Lauf.
   - Mit SSH: neue PHP-Fehler seit dem letzten Lauf, beim ersten Lauf die der letzten 24 Stunden. Schau in `wp-content/debug.log` und im Fehlerprotokoll des Servers (oft ein Ordner `log` oder `logs` neben dem WordPress-Ordner) und nimm das mit den neuesten Einträgen, auch die Datei vom Vortag, falls das Protokoll täglich wechselt. Merk dir den Ort in `website.md`. Gibt es keins, notiere das nur und schalte nichts ein.
   - Mit SSH: offene Updates für Plugins, Theme und WordPress. Nur auflisten, nicht einspielen.

Bericht
- Den vollständigen Bericht speicherst du jeden Tag als `checks/JJJJ-MM-TT.md`, mit Uhrzeit des Laufs, Ladezeit und einer Liste „Offen“ mit allen kritischen Punkten, die noch bestehen. Vergleiche darin mit dem letzten Bericht: was neu ist und was inzwischen behoben ist.
- Wiederhole eine fehlgeschlagene Abfrage nach einer Minute, bevor du sie meldest. Konntest du die Website gar nicht prüfen, etwa weil das Internet fehlt, sag das und schreib nicht „Alles gut“.
- Ab dem zweiten Lauf zeigst du mir nur etwas, wenn seit dem letzten Lauf etwas Kritisches neu ist. Kritisch heißt, Google oder KI-Suchen verlieren den Zugang zu wichtigen Seiten:
  - eine Seite aus `wichtige-seiten.txt` antwortet nicht mit 200 oder trägt noindex,
  - die robots.txt sperrt Seiten, Beiträge oder KI-Bots, oder die Startseite antwortet GPTBot oder ClaudeBot nicht mit 200,
  - „Suchmaschinen davon abhalten“ ist eingeschaltet,
  - die Sitemap lädt nicht,
  - eine private Seite oder ein Entwurf ist öffentlich sichtbar,
  - eine URL vom letzten Stand ist verschwunden und leitet nicht weiter,
  - die Angaben zur Person oder zum Unternehmen fehlen im JSON-LD ganz, oder es lässt sich nicht lesen. Fehlende einzelne Felder stehen nur im Bericht.
- Dann je Punkt: was, auf welcher URL, warum es wichtig ist und was du vorschlägst.
- Ist nichts Kritisches neu, antwortest du nur mit diesem einen Satz: „Alles gut! Google und die KI-Suchen erreichen heute alle wichtigen Seiten.“
- Ist etwas Kritisches aus einem früheren Lauf noch nicht behoben, lässt du den Satz weg und schreibst: „Nichts Neues. Noch offen: …“.
- Alles andere (offene Updates, Ladezeit, doppelte Titel und Ähnliches) steht nur im gespeicherten Bericht.
- Ändere nichts an der Website, bevor ich zu einem Vorschlag Ja gesagt habe.
