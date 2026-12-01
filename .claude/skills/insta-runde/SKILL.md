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
- Nächste freie Zeile: `get_values` auf `Verlauf!A:A` bzw. `Accounts!A:A`, Länge der zurückgegebenen Werte + 1. Achtung: das Feld `range` der Antwort nennt das Gitter-Ende, nicht die letzte belegte Zeile. Lieber die letzten 30 Zeilen gezielt lesen und nachsehen. Keine Leerzeilen erzeugen, `append_values` nicht blind nutzen (landet sonst hinter Leerzeilen). Meldet ein Schreiben „exceeds grid limits“: Zeilen per `appendDimension` an den Tab anhängen (Verlauf hat seit 30.11. rund 3.000 Zeilen Gitter).
- Nie ganze Zeilen in Accounts löschen (Zählerblock in H:J). Wenn gelöscht werden muss: `deleteRange` nur über A:G mit `shiftDimension: ROWS`, von unten nach oben.
- **Token-Falle:** Spalte F hält für jede Zeile den ganzen Nachrichtentext. `Accounts!A:G` am Stück sind über 300.000 Zeichen. Immer `Accounts!A:E` und `Accounts!G:G` lesen, F nur für die Zeilen, die gleich angeschrieben werden.

## Ablauf A: Screenshots eintragen (überall, kein Chrome nötig)

1. **Account klären:** Main (`maxkh_o`) oder Zweit (`maxkh.o`)? Aus dem Screenshot (eigener Profilname oben) ablesen. Nicht eindeutig: Max per Popup fragen, nicht raten.
2. Usernames und Anzeigenamen lesen. Status wie im Screenshot: `Gefolgt` oder `Angefragt`.
3. Abgleich: steht der Username schon in Accounts!A oder in Steuerung!A17:A? Dann nicht neu anlegen, in der Meldung als Duplikat nennen.
4. **Aussortieren** (kommt in „Nicht anschreiben“, nicht in Accounts), **nur ein Grund (Max, 01.12.2026): unter 18.**
   - minderjährig oder Verdacht darauf (Geburtsjahr ab 2008 im Namen wie `_08`, `_09`, `2011`, Alter unter 18 in der Bio, Schüler-Hinweise, Kinderbild). **Im Zweifel immer aussortieren**, nie einen möglichen Minderjährigen anschreiben.
   - Frau, kein Deutsch, kein Kampfsport-Bezug, Fitness statt Kampfsport: **kein** Ausschlussgrund mehr, die bekommen eine DM. Nicht mehr per Popup nachfragen.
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
3. **Kandidaten:** Accounts mit G = Account und C = `Angefragt` oder `Gefolgt`, deren Username nicht in Steuerung!A17:A steht. Reihenfolge: **Sheet-Reihenfolge, also älteste Einträge zuerst** (Entscheidung Max, 01.12.2026). Nicht nach Spalte D sortieren, D ändert sich bei jedem Status-Wechsel (z.B. Angefragt → Gefolgt). Der Main-Altbestand vom 13. bis 23.11. (56 Accounts, sababl995 … max.siebendrei) hat Max absichtlich übersprungen, er steht seit 01.12. komplett in „Nicht anschreiben“ und bekommt nie eine DM.
4. **Account wechseln** falls nötig: `https://www.instagram.com/direct/inbox/`, oben links auf den Account-Namen im Header klicken (etwa x 130 / y 46 bei ~991 px Breite), Dialog „Konto wechseln“, gewünschten Account anklicken. Die Reihenfolge im Dialog wechselt, deshalb vorher ein Screenshot mit `scale: 0.4`. Aktiven Account prüfen per Zoom auf den Header oder JS `document.body.innerText.slice(0,20)`. Kommt die Login-Seite: das gespeicherte Konto in der Liste anklicken. **Nie ein Passwort tippen, nie einen Code eingeben.** Klappt es nicht: Not-Aus (Abschnitt 3).
5. **Scan vor dem Senden**, bis 15 sendbare gefunden sind. Ohne Neuladen per SPA-Navigation, Ergebnis in `localStorage`. Der JS-Aufruf darf nicht länger als 45 s blockieren: async starten, dann mit `wait` warten und `localStorage._scan` auslesen, bis `localStorage._scandone == '1'`.
   ```js
   localStorage._scan=JSON.stringify({ok:[],no:[]});localStorage._scandone='';
   (async()=>{const S=ms=>new Promise(z=>setTimeout(z,ms));
   const users=[/* Kandidaten in Reihenfolge */];
   for(const u of users){const s0=JSON.parse(localStorage._scan);if(s0.ok.length>=15)break;
   document.querySelectorAll('[role=dialog]').forEach(d=>d.remove());
   history.pushState({},'','/'+u+'/');dispatchEvent(new PopStateEvent('popstate'));
   let r='?';
   for(let i=0;i<15;i++){await S(600);const h=document.querySelector('header');if(!h||!h.innerText.includes(u))continue;
    const b=[...document.querySelectorAll('div[role=button],button')].map(e=>e.innerText.trim());
    if(b.some(t=>/^(Nachricht senden|Nachricht)$/.test(t))){r='BTN';break}
    if(i>3){const o=[...document.querySelectorAll('svg[aria-label="Optionen"]')].pop();
     if(o){o.closest('[role=button],button').click();await S(1500);
      const d=document.querySelector('[role=dialog]');r=d&&d.innerText.includes('Nachricht senden')?'MENU':'NO';
      document.dispatchEvent(new KeyboardEvent('keydown',{key:'Escape',bubbles:true}));await S(500)}break}}
   const s=JSON.parse(localStorage._scan);(r=='BTN'||r=='MENU'?s.ok:s.no).push(u+':'+r);localStorage._scan=JSON.stringify(s)}
   localStorage._scandone='1'})();'started'
   ```
   - `BTN` = öffentlich oder folgt zurück, direkter Nachricht-Button: sendbar, Verlauf-Tag `[Browser]`.
   - `MENU` = privat, über „…“ (Optionen) → „Nachricht senden“, landet bei der Person unter Anfragen: sendbar, Verlauf-Tag `[Browser, Anfrage]`.
   - `NO` = nimmt keine Anfragen an: in „Nicht anschreiben“ eintragen, Grund `Kein Nachricht-Button beim Scan (NOMSG)`.
   - `?` = Profil-Header nie erschienen: Profil einzeln öffnen und ansehen. „Seite nicht verfügbar“: C = `Entfernt`, Verlauf `<alt> → Entfernt (Profil nicht gefunden)`. Sonst bei der nächsten Runde erneut versuchen.
   - **Falle (01.12.2026):** Nach einem gelöschten Profil („Diese Seite ist leider nicht verfügbar“) funktioniert die SPA-Navigation nicht mehr, alle folgenden Namen landen dann fälschlich auf `?`. Deshalb: sobald `?` auftaucht oder die Seite „nicht verfügbar“ zeigt, Seite per `navigate` neu laden und ab dem nächsten Namen weiterscannen. Manche Profile lösen auch ein komplettes Neuladen aus, der JS-Aufruf bricht dann mit „Inspected target navigated“ ab. Der Zwischenstand steht in `localStorage._scan`, einfach mit den restlichen Namen neu starten. Lange Scans lieber in Häppchen von etwa 8 Namen je JS-Aufruf.
   - NOMSG-Einträge, die älter als 7 Tage sind, einmal neu scannen (Anfrage kann inzwischen angenommen sein). Jetzt sendbar: Zeile in „Nicht anschreiben“ per `deleteRange` A:D entfernen und normal mitnehmen.
6. **Senden, eine Person nach der anderen**, Schritte a bis f in einem `browser_batch` (ein JS-Fehler stoppt den Batch von selbst):
   - a. `navigate` → `https://www.instagram.com/<username>/`
   - b. JS „Chat öffnen“:
     ```js
     const S=ms=>new Promise(r=>setTimeout(r,ms));await S(2500);
     let b=[...document.querySelectorAll('div[role=button],button')].find(e=>/^(Nachricht senden|Nachricht)$/.test(e.innerText.trim()));
     if(!b){const o=[...document.querySelectorAll('svg[aria-label="Optionen"]')].pop();if(!o)throw new Error('NOOPT');
      o.closest('[role=button],button').click();await S(1500);
      b=[...document.querySelectorAll('[role=dialog] button,[role=dialog] [role=button]')].find(e=>e.innerText.trim()==='Nachricht senden');
      if(!b)throw new Error('NOMSG');}
     b.click();await S(5000);
     const t=document.querySelector('[contenteditable=true][role=textbox]');
     if(!t)throw new Error('NOBOX');if(t.innerText.trim())throw new Error('NOTEMPTY');
     const tb=t.getBoundingClientRect();
     const prior=[...document.querySelectorAll('div[dir=auto]')].filter(e=>{const r=e.getBoundingClientRect();return !t.contains(e)&&e.innerText.trim()&&r.width>0&&r.y<tb.y&&r.y>90&&r.x>=tb.x-120&&r.right<=tb.right+80});
     if(prior.length)throw new Error('HASCHAT '+prior.length);
     t.focus();'READY '+location.pathname
     ```
     `NOTEMPTY` heißt: im Feld steht schon ein Entwurf, nicht senden, Person überspringen und melden.
     `HASCHAT` heißt: mit der Person läuft schon ein Chat (Max hat selbst geschrieben, Fall philip.stph am 01.12.). Nie die Vorlage hineinschicken. Person überspringen, in „Nicht anschreiben“ eintragen (Grund `Chat lief schon, Max schreibt selbst`), in der Meldung nennen. Die Prüfung ist am 01.12. getestet: leerer Chat 0, bestehender Chat > 0, für Profil-Mini-Chat und `/direct/t/`.
   - c. Text ist F dieser Zeile, exakt (nur diese Zeilen aus F lesen, siehe Token-Falle). Mit `computer` → `type` Zeile für Zeile tippen, dazwischen `key` `shift+Return`, vor der letzten Zeile `shift+Return shift+Return`.
   - d. JS-Check vor dem Absenden (7 Textzeilen, Anrede, Schluss):
     ```js
     const t=document.querySelector('[contenteditable=true][role=textbox]');const l=t.innerText.split('\n');
     const n=l.filter(x=>x.trim()).length;
     if(n!==7||!l[0].startsWith('Jo ')||!t.innerText.includes('komplett okay'))throw new Error('BAD '+n);'OK'
     ```
     Zusätzlich prüfen: der Name in Zeile 1 ist E (oder „Bro“).
   - e. `key` `Return` (senden), `wait` 4 s.
   - f. JS „gesendet und zustellbar?“, nur die rechte Chat-Spalte (x > 400), sonst Fehlalarm durch Vorschauen in der Chatliste:
     ```js
     const t=document.querySelector('[contenteditable=true][role=textbox]');if(t&&t.innerText.trim())throw new Error('NOTSENT');
     const u=[...document.querySelectorAll('*')].some(e=>e.children.length==0&&e.getBoundingClientRect().x>400&&(e.innerText||'').includes('nicht erhalten'));
     'SENT'+(u?' UNDELIV':'')
     ```
   - **Sofort danach die Sheet**, bevor die nächste Person drankommt: C = `DM gesendet`, D = heutiges Serial, Verlauf `<alt> → DM gesendet [Browser]` bzw. `[Browser, Anfrage]` (Tag aus dem Scan), bei `UNDELIV` zusätzlich ` (nicht zustellbar)`, Steuerung C13/C14 + 1. So weiß die nächste Runde auch nach einem Absturz genau, wer schon dran war.
   - Zwischen zwei DMs 20 bis 60 Sekunden zufällig warten (Entscheidung Max, 30.11.2026; die alten 8 bis 12 s aus der Cowork-Zeit gelten nicht mehr). Gleichmäßiges Tempo im Sekundentakt sieht für Instagram nach Bot aus.
   - Um 23:00 abbrechen, egal wie weit.

**Funktioniert NICHT, nicht versuchen:** `execCommand('insertText')` (verliert die Zeilenumbrüche), ig.me-Links (Fehlerseite), Suche im Dialog „Neue Nachricht“ (findet private Accounts nicht), `fetch` auf die Instagram-API (blockiert), Profile in iframes (blockiert).

**Tokensparend:** Batching, wenige Screenshots (und dann mit `scale`), JS statt Klicks.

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

**Stand 01.12.2026, 17:00 (PC-Session): Einrichtung fertig.** Schritt 3 und 6: geplante Aufgabe `insta-runde` in der Claude-App angelegt (Max' OK im Chat), Cron `7 9,12,15,18,21 * * *`, frische Session je Lauf, Auto-Modus, Arbeitsordner Vault; erster Lauf 01.12. 18:07. Das Modell lässt sich beim Anlegen nicht setzen (läuft mit dem App-Standard, auf sonnet umstellen im Aufgaben-Editor der App). Ein Probelauf nur mit Schritt 0 entfiel, weil der Auto-Modus das Anlegen ohne Max' OK blockte, der erste echte Lauf ist der Test. Schritt 8: Eintrag in `hub_config.json` (`mock_loops`, kind `agent-cron`), Hub lief beim Eintragen nicht, Anzeige ab dem nächsten Hub-Start. Offen bleibt nur die Abschluss-Nachricht an die Cowork-Session (Max).

**Stand 30.11.2026, 21:45 (PC-Session):** Schritte 1, 2, 4, 5 und 7 erledigt. Schritt 2: Technik aus der Downloads-Datei eingearbeitet (Scan-, Chat-, Prüf- und Sende-JS, Account-Wechsel, „Funktioniert nicht“), Max hat die Widersprüche entschieden (Altbestand als Stufe 2, 20 bis 60 s Abstand, Sheet nach jeder DM, Geflaggte nur in „Nicht anschreiben“, Verlauf-Tag je nach Scan). Schritt 7: erste Runde unter Aufsicht 21:10 bis 21:40, Main 15 DMs (phil.tzs nicht zustellbar), Zweit 5 DMs (jakob.rsft nicht zustellbar), 5 neue NOMSG. Bewährt: der Ablauf oben läuft so durch, öffentliche Profile öffnen den Chat als Mini-Fenster auf der Profilseite (URL bleibt `/<username>/`), das ist normal. **Offen:** Schritt 3 und 6 (geplante Aufgabe: Anlegen wurde im Auto-Modus blockiert, braucht Max' ausdrückliches OK), Schritt 8 (Hub, erst wenn die Aufgabe steht), Abschluss-Nachricht an die Cowork-Session (aus der PC-Session nicht erreichbar, Max schickt sie selbst). Zweit hat keine Kandidaten mehr, Main noch 38 in Stufe 1 und rund 56 in Stufe 2.

**Stand 30.11.2026, 19:45 (Cloud-Session):** Schritt 1 und 5 erledigt (Main B13 29.11. 21:12 mit 15 DMs, Zweit B14 29.11. 23:20 mit 11 DMs, beide fällig, B4 `AN`, B5 und B6 leer, Sheet-Connector aus der Cloud geprüft). Schritt 4 erledigt bis auf eins: Cowork sendet und plant nichts mehr, geplante Aufgaben gibt es keine, nach der ersten neuen Runde bekommt die Cowork-Session „Google Sheets Instagram Status“ noch eine kurze Abschluss-Nachricht. Am 30.11. ist noch keine DM rausgegangen, laut Cowork hat Zweit kaum noch Kandidaten außer geflaggten. Offen und nur am PC: Schritte 2, 3, 6, 7, 8. Die Cloud kommt weder an `C:\Users\maxlk\Downloads` noch an Chrome (Remote Control gibt die PC-Ordner nicht frei).
