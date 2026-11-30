---
name: insta-runde
description: Instagram-DM-Outreach von Max (Kampfsportler, Accounts Main maxkh_o und Zweit maxkh.o) aus der Google-Sheet „Instagram-Liste“. Zwei Abläufe: (A) Screenshots mit neuen Accounts in die Sheet eintragen, geht überall, auch in der Cloud; (B) eine DM-Runde schicken, nur am PC mit Claude in Chrome, je Account höchstens 15 DMs alle 3 Stunden, nur 9 bis 23 Uhr. Nutzen bei /insta-runde, „DM-Runde“, „schick die DMs“, bei jeder geplanten Runde und sobald Max Screenshots von Instagram-Profilen oder Follower-Listen schickt.
---

# Skill: Instagram-DM-Runde

Stand 29.11.2026 (Max). Löst die Cowork-Session „Google Sheets Instagram Status“ ab, die die Runden bis dahin aus einem riesigen Kontext gefahren hat. Ab jetzt: **jede Runde ist eine frische Session**, die nur diesen Skill und die Sheet liest. Was eine Runde wissen muss, steht in der Sheet (Tab „Steuerung“), nicht im Gedächtnis einer Session.

Der ältere claude.ai-Skill `insta-dm-schauen` gilt nur noch für „Antworten prüfen“ (nur lesen, Chats nie öffnen). Bei Widerspruch gilt dieser Skill.

**Freigabe (Max, 29.11.2026):** DMs dürfen innerhalb von Ablauf B ohne Rückfrage rausgehen, auch aus einer geplanten Session ohne Max am Rechner. Außerhalb von Ablauf B wird nichts auf Instagram gesendet, geliked, angenommen oder abgelehnt.

## Die Sheet

„Instagram-Liste“, ID `1ux5HsR2z5_waluG7imB0kRPuOiBTsIra515kTi5zjEM`, https://docs.google.com/spreadsheets/d/1ux5HsR2z5_waluG7imB0kRPuOiBTsIra515kTi5zjEM/edit

| Tab | sheetId | Inhalt |
|---|---|---|
| Accounts | 0 | A Username, B Name, C Status, D Zuletzt geändert, E Vorname, F Nachricht (ARRAYFORMULA in F2, nie anfassen), G Account (`Main`/`Zweit`). H:J ist der Zählerblock (Formeln, nie anfassen). |
| Verlauf | 1 | A Datum, B Username, C Änderung. Jede Änderung eine neue Zeile unten. |
| Tagesauswertung | 2 | Formeln für den Zählerblock, nie anfassen. |
| Steuerung | 3 | Schalter, Pause, Sperre, Zeitfenster, letzte Runde je Account, Liste „Nicht anschreiben“. |

**Steuerung, Zelle für Zelle:**

| Zelle | Bedeutung |
|---|---|
| B4 | Schalter `AN` / `STOPP`. Max stellt hier vom Handy auf STOPP, dann schickt keine Runde mehr. |
| B5 | Pause bis (Datum + Uhrzeit). Setzt eine Runde selbst bei Action Block. Leer = keine Pause. |
| B6 | Sperre: `<Sender> seit dd.mm.yyyy hh:mm` solange eine Runde läuft, sonst leer. |
| B7 / B8 | Zeitfenster von / bis (09:00 / 23:00). |
| B9 | DMs je Runde und Account (15). |
| B10 | Mindestabstand je Account in Stunden (3). |
| A13:D14 | Main / Zweit: B letzte Runde (Start, Datum + Uhrzeit), C DMs in letzter Runde, D nächste Runde frühestens (Formel). |
| A17:D | Nicht anschreiben: Username, Grund, Account, Eingetragen. Wer hier steht, bekommt nie eine DM. |

**Schreibregeln:**
- Vor jeder Änderung frisch lesen, nachher prüfen. Usernames mit führendem `'` schreiben. Datum als Serial-Zahl (29.11.2026 = 46355), Format dd.mm.yyyy steht schon. Uhrzeiten in Steuerung als Serial mit Bruchteil (Tag + Stunde/24), heutige Zahl per `python -c` rechnen, nie im Kopf.
- Nächste freie Zeile: `get_values` auf `Verlauf!A:A` bzw. `Accounts!A:A`, Länge + 1. Keine Leerzeilen erzeugen.
- Nie ganze Zeilen in Accounts löschen (Zählerblock in H:J). Wenn gelöscht werden muss: `deleteRange` nur über A:G mit `shiftDimension: ROWS`, von unten nach oben.
- **Token-Falle:** Spalte F hält für jede Zeile den ganzen Nachrichtentext. `Accounts!A:G` am Stück sind über 300.000 Zeichen. Immer `Accounts!A:E` und `Accounts!G:G` lesen, F nur für die Zeilen, die gleich angeschrieben werden.

## Ablauf A: Screenshots eintragen (überall, kein Chrome nötig)

1. **Account klären:** Main (`maxkh_o`) oder Zweit (`maxkh.o`)? Aus dem Screenshot (eigener Profilname oben) ablesen. Nicht eindeutig: Max per Popup fragen, nicht raten.
2. Usernames und Anzeigenamen lesen. Status wie im Screenshot: `Gefolgt` oder `Angefragt`.
3. Abgleich: steht der Username schon in Accounts!A oder in Steuerung!A17:A? Dann nicht neu anlegen, in der Meldung als Duplikat nennen.
4. **Aussortieren** (kommt in „Nicht anschreiben“, nicht in Accounts):
   - minderjährig oder Verdacht darauf (Geburtsjahr ab 2008 im Namen wie `_09`, `2011`, Schüler-Hinweise, Kinderbild). **Im Zweifel immer aussortieren**, nie einen möglichen Minderjährigen anschreiben.
   - Frau, kein Deutsch, kein Kampfsport-Bezug.
   - Grund in B, Account in C, heutiges Serial in D.
5. Vorname in E als gängiger Spitzname (Alexander → Alex, Maximilian → Max, Florian → Flo, Nicolas → Nico, Christian → Chris, Samuel → Sam, Oliver → Olli, Manuel → Manu, Fabian → Fabi, Leonardo → Leo). Kurze Namen bleiben (Lukas, Jonas). Kyrillisch transliterieren (Марко → Marko). Leer lassen bei Fantasienamen, Nachnamen, Emojis, unsicher: dann steht automatisch „Bro“.
6. Anhängen ab nächster freier Zeile: A `'username`, B Name, C Status, D heutiges Serial, E Vorname, **F frei lassen**, G Account. Verlauf: `Hinzugefügt als <Status> (<Account>)`.
7. Meldung an Max, kurz: neu eingetragen je Account, aussortiert mit Grund, Duplikate, nächste Runde frühestens (Steuerung D13/D14). Die PC-Runden holen die Neuen von selbst ab, sonst ist nichts zu tun.

## Ablauf B: eine DM-Runde (nur am PC mit Claude in Chrome)

### 0. Vorprüfung, bricht ohne Senden ab

In dieser Reihenfolge, Steuerung!A1:D14 einmal lesen:

1. Uhrzeit Europe/Berlin per Code holen. Vor B7 oder nach 22:15: Ende, keine Meldung. (Nach 22:15 kein Start mehr, damit die letzte DM vor 23:00 draußen ist.)
2. B4 nicht `AN`: Ende, keine Meldung.
3. B5 gesetzt und in der Zukunft: Ende, keine Meldung.
4. B6 gesetzt und jünger als 90 Minuten: Ende, Meldung „Runde läuft schon (Sperre)“. Älter als 90 Minuten: Vorgänger gilt als abgestürzt, Sperre übernehmen und das in der Meldung sagen.
5. Claude in Chrome da? (Chrome-Skill lesen, `tabs_context_mcp`.) Nein: Ende, Meldung „Chrome mit Claude-Erweiterung läuft nicht, Runde ausgefallen“. Nie anders auf Instagram zugreifen.

### 1. Sperre setzen

B6 = `PC-Runde seit dd.mm.yyyy hh:mm`, danach B6 neu lesen. Steht dort etwas anderes, hat eine zweite Runde gleichzeitig gestartet: Ende ohne Senden.

### 2. Je Account (erst Zweit, dann Main, damit Chrome am Ende auf Main steht)

1. **Fällig?** B13 (Main) bzw. B14 (Zweit) leer: Account überspringen, Meldung „letzte Runde unbekannt, bitte in Steuerung eintragen“. Jetzt früher als letzte Runde + B10 Stunden minus 10 Minuten: überspringen. (10 Minuten Toleranz, sonst scheitert der feste 3-Stunden-Takt an Sekunden.)
2. **Runde zählen, bevor gesendet wird:** B = jetzt (Serial mit Uhrzeit), C = 0. Bricht die Session ab, zählt die Runde trotzdem.
3. **Kandidaten:** Accounts mit G = Account und C = `Angefragt` oder `Gefolgt`, deren Username nicht in Steuerung!A17:A steht. Älteste D zuerst, bei gleichem Datum Sheet-Reihenfolge.
4. **Account wechseln** falls nötig: Inbox, oben auf den Account-Namen (Header, etwa x 130 / y 46), Konto wählen. Kommt die Login-Seite: das gespeicherte Konto anklicken. **Nie ein Passwort tippen, nie einen Code eingeben.**
5. **Scan vor dem Senden**, bis 15 sendbare gefunden sind: Profil öffnen (`https://www.instagram.com/<username>/`, bewährt ist SPA-Navigation per `history.pushState` + `popstate` statt voller Neuladung, Zwischenstand in `localStorage`). Prüfen:
   - „Nachricht senden“ als Button oder im Optionen-Menü (…) vorhanden: sendbar.
   - Kein Button und nicht im Menü: in „Nicht anschreiben“ eintragen, Grund `Kein Nachricht-Button beim Scan (NOMSG)`.
   - „Seite nicht verfügbar“: C = `Entfernt`, Verlauf `<alt> → Entfernt (Profil nicht gefunden)`.
   - NOMSG-Einträge, die älter als 7 Tage sind, einmal neu scannen (Anfrage kann inzwischen angenommen sein). Jetzt sendbar: Zeile in „Nicht anschreiben“ per `deleteRange` A:D entfernen und normal mitnehmen.
6. **Senden, eine Person nach der anderen:**
   - Text ist F dieser Zeile, exakt. Zeilenumbrüche mit Shift+Enter. Vor dem Absenden prüfen: Anrede-Name stimmt mit E (oder „Bro“), alle 7 Textzeilen plus die Leerzeile vor dem letzten Satz sind drin. Dann Enter.
   - Danach Unzustellbar-Check: „kann deine Nachricht nicht erhalten“ nur im Chatbereich suchen (Elemente mit x > 400, sonst trifft man die Chatliste links).
   - **Sofort danach die Sheet**, bevor die nächste Person drankommt: C = `DM gesendet`, D = heutiges Serial, Verlauf `<alt> → DM gesendet [Browser, Anfrage]` (bei Unzustellbar zusätzlich ` (nicht zustellbar)`), Steuerung C13/C14 + 1. So weiß die nächste Runde auch nach einem Absturz genau, wer schon dran war.
   - Zwischen zwei DMs 20 bis 60 Sekunden zufällig warten. Gleichmäßiges Tempo im Sekundentakt sieht für Instagram nach Bot aus.
   - Um 23:00 abbrechen, egal wie weit.

### 3. Not-Aus: sofort aufhören, für beide Accounts

Auslöser: „Versuch es später noch einmal“, „Wir schränken bestimmte Aktivitäten ein“, Action Block, Captcha, „Bestätige, dass du es bist“, Login ohne gespeichertes Konto, SMS- oder Mail-Code, Warnung zu Spam.

Dann: nichts mehr senden, B5 = jetzt + 24 Stunden, Sperre lösen, Meldung an Max mit genauem Wortlaut der Instagram-Meldung. Nie „Das war ich“ oder Ähnliches klicken, das entscheidet Max.

### 4. Abschluss

Chrome zurück auf Main, eigene Tabs schließen, B6 leeren. Meldung an Max (Push, falls verfügbar), kurz: je Account gesendet / unzustellbar / neu NOMSG / noch übrig, nächste Runde frühestens. Kandidaten eines Accounts alle: einmal „Liste leer für <Account>, schick neue Screenshots“.

## Ablauf C: Antworten prüfen

Wie `insta-dm-schauen` Ablauf 3: nur die Vorschau der Chatliste lesen, **Chats nie öffnen** (sonst sieht die Person „Gesehen“), Sheet nur ändern, wenn Max es sagt.

## Zeitplan und Betrieb

- Geplante Aufgabe am PC startet je Lauf eine **frische** Session mit diesem Skill, um 09:07, 12:07, 15:07, 18:07 und 21:07 (Europe/Berlin). Die Vorprüfung entscheidet, ob wirklich gesendet wird. Läuft nur, wenn der PC an ist und Chrome mit der Claude-Erweiterung offen ist.
- Höchstens 5 Runden am Tag, also höchstens 75 DMs je Account und Tag.
- Max stoppt alles mit B4 = `STOPP` in der Sheet, auch vom Handy.
- Eine Runde ändert keine Vault-Datei. Fragt ein Hook trotzdem nach dem Auftrags-Typ: `vault` (keine Kette).
- Nie zwei Sender gleichzeitig: solange eine andere Session (z.B. die alte Cowork-Session) noch eigene Runden plant, darf diese hier nicht laufen.

## Einrichtung (einmalig, am PC)

Startsatz für Max in einer neuen Session im Vault-Ordner am PC: **„Richte den Skill insta-runde ein.“** Dann diese Schritte, offene Entscheidungen per Popup an Max:

1. `git pull` im Vault, diesen Skill lesen.
2. Max' Übergabe-Datei `C:\Users\maxlk\Downloads\CLAUDE.md` (aus der Cowork-Zeit) gegen diesen Skill abgleichen. Technik, die dort steht und hier fehlt oder anders ist (Scan, Klickpunkte, Account-Wechsel, Text-Prüfung), hier einarbeiten. Widersprüche Max zeigen, nicht selbst entscheiden.
3. Werkzeug-Check: welcher Weg startet je Lauf eine **frische** Session am PC, die Claude in Chrome und den Google-Sheets-Connector hat? Der Reihe nach probieren: (a) geplante Aufgabe mit neuer Session je Lauf aus Claude Code am PC, (b) falls die kein Chrome hat: frische Cowork-Session je Lauf, (c) Windows-Aufgabenplanung mit `claude --chrome -p` im Vault-Ordner. Probelauf nur mit Schritt 0 der Runde, nichts senden.
4. Alte Cowork-Runden beenden, erst nach Max' OK und nur, wenn gerade keine Cowork-Runde läuft: geplante Aufgaben der Session „Google Sheets Instagram Status“ löschen, der Session per Nachricht sagen, dass sie keine Runden mehr plant.
5. Steuerung B13/B14 prüfen. Leer heißt: diese Runde schickt für den Account nichts. Startzeit der letzten Cowork-Runde eintragen (Cowork-Meldung oder Max fragen).
6. Geplante Aufgabe anlegen: 09:07, 12:07, 15:07, 18:07, 21:07 (Europe/Berlin), Modell sonnet, Prompt „Skill insta-runde, Ablauf B, genau eine Runde“.
7. Erste echte Runde unter Aufsicht von Max, danach Sheet, Verlauf und Steuerung prüfen.
8. Hub: neue Automatik in `C:\Claude\projekte\hub\hub_config.json` (`mock_loops`) eintragen, dann `.\hot_reload.ps1`.
9. Daily Note ergänzen, Vault pushen.

**Stand 30.11.2026, 19:45 (Cloud-Session):** Schritt 1 und 5 erledigt (Main B13 29.11. 21:12 mit 15 DMs, Zweit B14 29.11. 23:20 mit 11 DMs, beide fällig, B4 `AN`, B5 und B6 leer, Sheet-Connector aus der Cloud geprüft). Schritt 4 erledigt bis auf eins: Cowork sendet und plant nichts mehr, geplante Aufgaben gibt es keine, nach der ersten neuen Runde bekommt die Cowork-Session „Google Sheets Instagram Status“ noch eine kurze Abschluss-Nachricht. Am 30.11. ist noch keine DM rausgegangen, laut Cowork hat Zweit kaum noch Kandidaten außer geflaggten. Offen und nur am PC: Schritte 2, 3, 6, 7, 8. Die Cloud kommt weder an `C:\Users\maxlk\Downloads` noch an Chrome (Remote Control gibt die PC-Ordner nicht frei).
