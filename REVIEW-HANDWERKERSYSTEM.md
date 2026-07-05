# Review Handwerkersystem — „Projektplanung und Kalkulation V6.3"

**Datum:** 05.07.2026 · **Umfang:** Kompletter Testdurchlauf von `index.html` (55.310 Zeilen, 3,3 MB) im Chromium-Browser (Desktop 1440×900 + Mobile 390×844), alle 18 Haupttabs, Projekt-/Auftrags-Detailansichten, Einkauf-&-Lager-Subtabs, plus vollständige Code-Analyse des Datenmodells (Zeiterfassung, Materialfluss, Kalkulation, Auswertungen).

---

## 1. Testergebnis (Funktionsprüfung)

### ✅ Was einwandfrei funktioniert

| Bereich | Ergebnis |
|---|---|
| Laden & Start | Seite lädt in < 1 s, Demodaten (8 Projekte, 6 MA, 3 Rechnungen) werden automatisch angelegt |
| Login | Unified-Login (admin/admin) mit Rollenerkennung, Brute-Force-Schutz, funktioniert |
| Alle 18 Haupttabs | Dashboard, Kalender, Projekte, Kunden, Mitarbeiter, Kolonnen, Berichte, LV, Auswertungen, Cockpit, Angebote, Mängel, Tickets, Subunternehmer, Einkauf & Lager, Rechnungen, Archiv, Einstellungen — **alle rendern ohne einen einzigen JavaScript-Fehler** |
| Renderzeiten | Alle Tabs < 25 ms mit Demodaten — sehr schnell |
| Projekt-/Auftrags-Detail | Alle Sub-Tabs (Info, Gewerke, Pläne, Bilder, Lieferscheine, Berichte, Kalkulation, Auswertung, Bestellungen, Subunternehmer) öffnen fehlerfrei |
| Einkauf & Lager | Alle 12 Subtabs (Lieferanten, Materiallisten, Eingangsrechnungen, Bestellungen, Verbrauchsmaterial, Entsorgung, Lagerbestand, Werkzeug, Inventur, Bewegungen, Verbrauchsanalyse) funktionieren |
| Mobile | Responsive Layer greift: Bottom-Nav, FAB, Bottom-Sheet-Modals — Login + Dashboard funktionieren auf 390 px |
| Konsole | Keine Laufzeitfehler. Nur 404 für `manifest.webmanifest` und `icons/*.png` (Dateien fehlen im Repo) sowie erwartete fehlgeschlagene Server-Sync-Versuche (kein Backend erreichbar) |

### ⚠️ Gefundene Probleme

1. **Modal bleibt beim Tab-Wechsel offen (wichtigster UI-Bug).** Wechselt man mit geöffnetem Projekt-/Auftrags-Modal über die Sidebar den Tab (z. B. zu „Einkauf & Lager" oder „Rechnungen"), rendert der neue Tab **hinter** dem Modal — das Modal überdeckt weiter den Inhalt. `switchTab()` (Zeile 8992) sollte zu Beginn `closeModal()` aufrufen.
2. **Backup-Erinnerung überdeckt Bedienelemente.** Das gelbe Popup oben rechts liegt über den Quick-Action-Buttons des Dashboards und den Einkauf-Subtabs, bis es weggeklickt wird. Besser: als nicht überlappende Banner-Zeile oder Toast unten.
3. **Schwebender „Notizen"-Button überdeckt Tabelleninhalte** (z. B. Spalte „Σ BELEGT" in der Cockpit-Auslastungsmatrix, EP-Spalte im Lagerbestand). Lösung: `padding-bottom` am Content-Container oder Button einklappbar machen.
4. **Fehlende PWA-Dateien:** `manifest.webmanifest` und `icons/…` werden referenziert, liegen aber nicht im Repo → 404, kein Homescreen-Icon. Entweder Dateien beilegen oder Referenzen entfernen (das Inline-Data-URI-Manifest existiert ja bereits).
5. **Einrichtungs-Assistent erscheint vor dem Backup-Hinweis und zusammen mit weiteren Popups** (Backup-Erinnerung + Glocken-Badge gleichzeitig beim ersten Login) — Popup-Stau beim ersten Start. Empfehlung: nacheinander bzw. Onboarding zuerst, Rest erst nach Abschluss/Skip.
6. **Demodaten zeigen durchgängig tiefrote Zahlen** (Gewinn −2.818 €, Marge −36,8 %), weil die Kalender-Lohnkosten die Rohgewinne übersteigen. Für den ersten Eindruck/Verkauf des Systems wären realistische Demodaten mit positiver Marge besser — sonst wirkt das System „kaputt", obwohl es korrekt rechnet.

---

## 2. Architektur-Befund: Wie Zeit, Material und Kosten heute fließen

Das System ist durchgängig **auftrags- und kalendertag-zentriert**:

- **Zeit:** Es gibt keine direkte Stundeneingabe. Ist-Stunden werden aus Kalender-Zuweisungen berechnet (`assignments` + `dayFractions`, anteilige Tage × Tagessoll). Ergebnis: Ist-Lohn **pro Auftrag** — nie pro LV-Position, und in € statt in Soll/Ist-Stunden.
- **Material:** Lagerentnahmen (`warehouseMovements`) werden korrekt mit `projectId` **und** `orderId` gebucht — aber ohne LV-Positionsbezug. Eingangsrechnungen fließen exakt zu (über Bestellung→Auftrag) oder werden **anteilig nach LV-Summe** auf Aufträge verteilt. Verbrauchsmaterial (Kleinmaterial) ist eine **reine rechnerische Jahres-Umlage nach Auftragssumme** — keine echte Buchung.
- **Nachkalkulation:** existiert (`postCalc` mit eigenem Plan/Ist-Vergleich, Verschnitt-Analyse, Cockpit) — ist aber **erst nach Auftragsabschluss möglich** (Hinweis im Auswertung-Tab: „…kann erst durchgeführt werden, wenn der Auftrag abgeschlossen ist"). Das Cockpit zeigt für laufende Aufträge Σ-Ist = 0 €, nur Lohn-Ist läuft live mit.
- **Auswertungen** (Wochen-, Gewerk-, Kunden-, Kolonnen-Auswertung, Trends): konsistent, aber alle basieren auf denselben Tages-/Umsatz-Verteilschlüsseln statt auf echten Positionsdaten.

Das erklärt die zentrale Schwäche: **Während der Laufzeit eines Auftrags sieht man Kosten nur geschätzt, und nach Abschluss nur auf Auftragsebene — nie pro Position.**

---

## 3. UI/UX-Verbesserungen (konkret)

1. **Modal-Verhalten reparieren** (siehe Bug 1) — `switchTab()` schließt offene Modals.
2. **Popup-Hygiene beim Start:** Onboarding → danach Backup-Hinweis → danach Bericht-Reminder, nie gleichzeitig.
3. **Zahlen-Ampel entschärfen:** Negative Gewinne aktuell in mehreren Rottönen an 5 Stellen gleichzeitig (Dashboard-Tabelle, Cockpit-Kacheln, KPI-Kacheln im Auftrag). Eine klare Ampel-Logik mit **einer** Warnfarbe + Erklärungs-Tooltip („Warum negativ? → Kalendertage × Tagessatz übersteigen Rohgewinn") wäre verständlicher.
4. **Begriffs-Konsistenz:** „Auswertungen" (Sidebar) = Tab `wochen`, „Auswertung" (im Auftrag) = Nachkalkulation, „Kundenauswertung"/„Gewerkauswertung" = Dashboard-Buttons. Vier verschiedene Dinge mit fast gleichem Namen. Vorschlag: „Wochenbericht", „Nachkalkulation", „Analysen".
5. **Dashboard-Workflow-Kacheln:** sehr gut! Aber Kachel 3 „Aufträge planen: 7" und Kachel 5 „Berichte schreiben: 2" öffnen Popups — besser direkt in gefilterte Listen springen (weniger Klicks).
6. **Cockpit-Zeitraumfilter:** native Date-Inputs ohne Beschriftung des erwarteten Formats; Schnellwahl („Aktueller Monat/Quartal/Jahr") ist gut, aber der aktive Zustand ist nicht erkennbar — aktiven Button hervorheben.
7. **Lange Listen im Lagerbestand:** Gruppierung nach Lieferant ist gut; eine Sticky-Kopfzeile und eine Summenzeile je Gruppe (Lagerwert je Lieferant steht nur im Gruppenkopf) würden das Scannen erleichtern.
8. **Tastatur/Power-User:** ⌘K-Palette existiert — super. Es fehlen: `N` = neues Projekt, `G dann R` = Rechnungen o. ä.; und in Tabellen Pfeiltasten-Navigation.
9. **Druck-/PDF-Ausgaben** sind stark (Briefkopf, DIN 5008, Vektor-PDF) — ein zentraler „Dokumente"-Bereich pro Projekt (alle erzeugten PDFs chronologisch) fehlt aber; heute sind sie über Tabs verstreut.
10. **Barrierefreiheit:** Viele Buttons sind reine Emoji-Buttons ohne `aria-label`/`title` (z. B. +/−/⚙ im Lager). Screenreader- und Tooltip-Texte ergänzen.

---

## 4. Fehlende Funktionen (Lückenliste)

**Datenmodell / Betrieb:**
1. **Stunden je LV-Position** — größte Lücke (Details + Lösungsvorschlag in Abschnitt 5).
2. **Materialentnahme je LV-Position** — `warehouseMovements` um optionales `lvPosId` erweitern.
3. **Fahrt-/Rüstzeiten**: keinerlei Struktur vorhanden. Vorschlag: je Auftrag „Anfahrt (min) × Einsätze" als eigener Kostenblock (Plan + Ist aus Kalendertagen automatisch: Einsatztage × Anfahrtspauschale).
4. **Geräte-/Maschinenkosten**: Werkzeug existiert nur als Lagerbestand. Vorschlag: Werkzeug mit Tagessatz/Stundensatz versehen und im Kalender auf Aufträge buchbar machen (analog Mitarbeiter) → fließt in Nachkalkulation.
5. **Nachträge/Änderungsaufträge** als eigenes Objekt mit Status (angeboten/beauftragt/abgelehnt), eigener Nummer und getrennter Auswertung. Heute gibt es nur Regie-Freitext — Nachträge sind aber im Handwerk der häufigste Margenkiller.
6. **Live-Nachkalkulation** für laufende Aufträge (heute erst nach Abschluss — s. Abschnitt 5).
7. **Abschlags-/Teilrechnungen mit Zahlungsplan** (falls nicht vorhanden: kumulierte Abschlagslogik nach VOB mit Sicherheitseinbehalt).
8. **Angebots-Nachfassen**: Wiedervorlage existiert generisch (Notiz-Center), aber kein automatisches „Angebot seit X Tagen offen → nachfassen" im Workflow-Board.
9. **Urlaubskonto/Stundenkonto** je Mitarbeiter (Urlaub wird erfasst, aber ein Saldo-Überblick Resturlaub/Überstunden fehlt).
10. **Mehrgeräte-Sync**: Server-Integration (IIS/REST) existiert, aber ohne Konflikt-Anzeige („Wer hat wann was geändert" gibt es nur im Audit-Log). Ein sichtbarer Sync-Status je Datensatz wäre für Mehrbenutzer-Betrieb wichtig.

**Komfort:**
11. **E-Mail-Versand direkt aus dem System** (Angebot/Rechnung als PDF an Kunde, mailto mit Anhang geht nicht — mindestens „PDF + E-Mail-Text in Zwischenablage").
12. **DATEV-/CSV-Export für Ausgangsrechnungen** (Buchhaltungs-Material-Export existiert — das Pendant für Erlöse/OPOS fehlt).
13. **Foto-Pflichtfelder je Berichtstyp** (z. B. „mind. 1 Vorher/Nachher-Foto") für Beweissicherung.

---

## 5. Dedizierte Vorschläge: Überblick über Material, Kosten, Zeit je Auftrag/Position

Das ist der Kern der Anfrage — hier die konkreten Ausbauvorschläge in Prioritätsreihenfolge:

### P1 — Live-Baustellencockpit je Auftrag (laufende Aufträge!)
**Problem:** Nachkalkulation erst nach Abschluss; Cockpit zeigt Ist = 0 € für laufende Aufträge.
**Vorschlag:** Den Auswertung-Tab für laufende Aufträge freischalten als **Read-only-Live-Ansicht**:
- Ist-Lohn läuft bereits live über den Kalender → anzeigen.
- Ist-Material live aus `warehouseMovements` (orderId) + zugeordneten Eingangsrechnungen → beide Quellen existieren schon (`calcOrderMaterialDeductions`, `matInvoice`).
- Dazu **Fertigstellungsgrad** (%) je Auftrag als manuelle Schätzung oder aus abgehakten LV-Positionen → daraus „Hochrechnung bei Fertigstellung" (Earned Value: Plankosten × Fortschritt vs. Ist-Kosten). Die Forecast-Heuristik im Cockpit (Burn-Rate über Materialfortschritt) existiert bereits — sie braucht nur den Fortschrittsgrad als besseren Anker.
- **Ampel je Auftrag im Projektbaum**: grün (Ist < Plan × Fortschritt), gelb (±10 %), rot (drüber). So sieht man Kostenüberschreitung **während** der Ausführung, nicht 4 Wochen später.

### P2 — Positionsgenaue Ist-Daten mit minimalem Erfassungsaufwand
**Problem:** Weder Stunden noch Material sind LV-Positionen zugeordnet → kein „Welche Position frisst uns auf?".
**Vorschlag (bewusst niedrigschwellig, praxistauglich):**
- **Tagesbericht um Positions-Verteilung ergänzen:** Beim Bericht-Schreiben zeigt die App die LV-Positionen des Auftrags als Chips; der MA verteilt seinen Tag grob per Schieberegler/Prozent (z. B. „60 % Wände spachteln, 40 % Türen lackieren"). Kein Pflichtfeld — Default 100 % auf „allgemein".
- **Lagerentnahme:** im Entnahme-Dialog (`bookLagerVerbrauch`) optionales Feld „LV-Position" (Dropdown der Positionen des gewählten Auftrags) → `warehouseMovements.lvPosId`.
- Damit wird die vorhandene **Verschnitt-Analyse** (heute nur projektweit) automatisch positionsscharf: Soll (LV-Menge × Verschnittfaktor) vs. Ist je Position.
- **Neue Auswertung „Positionsrenner/-verlierer":** über alle abgeschlossenen Aufträge je LV-Stammposition: Ø Ist-Stunden/Einheit vs. kalkulierte Stunden/Einheit, Ø Materialkosten/Einheit. → Das ist die Datenbasis, mit der die **Vorkalkulation von Projekt zu Projekt besser wird** (Kalkulationsansätze aus Ist-Werten vorschlagen: „Diese Position hast du zuletzt 3× mit Ø 0,8 h/m² geschafft — kalkuliert sind 0,5 h/m²").

### P3 — Soll/Ist-Stunden in Stunden (nicht nur €)
Wochenauswertung und Cockpit rechnen alles in €. Für die Bauleitung sind **Stunden** die Führungsgröße:
- Je Auftrag: Plan-Stunden (aus `calcActors`: Tage × Tagesstunden) vs. Ist-Stunden (aus Kalender) als Balken mit Restbudget („noch 12 h Puffer").
- Der vorhandene „Restpuffer Kalender"-Indikator im Auftragskopf zeigt das schon in € — eine Stunden-Variante daneben kostet wenig und ist auf der Baustelle verständlicher.

### P4 — Nachträge & Regie sichtbar machen
- Regieeinträge existieren, tauchen aber in keiner Ertragsauswertung getrennt auf. Neue Kachel je Auftrag: „Regie erfasst: 14 h / davon abgerechnet: 8 h" → **nicht abgerechnete Regie ist verlorenes Geld** und gehört als Workflow-Kachel ins Dashboard („Regie abrechnen: 3 Aufträge").
- Nachtrags-Objekt (s. Lücke 5) mit eigener Plan/Ist-Spur, damit Hauptauftrag und Nachträge in Cockpit/Gewerkauswertung getrennt ausgewiesen werden.

### P5 — Verbrauchsmaterial von Umlage auf Belegbasis heben (optional)
Die Jahres-Umlage nach Auftragssumme ist pragmatisch, verwässert aber die Auftragsergebnisse. Kompromiss: Umlage als Default beibehalten, aber pro Eingangsrechnungs-Position optional „direkt Auftrag X zuordnen" — je mehr direkt zugeordnet wird, desto kleiner der Umlagetopf (der Code trennt beide Wege bereits sauber; es fehlt nur die UI-Option an der Eingangsrechnung).

### P6 — Ein „Projektergebnis auf einen Blick"-PDF
Es gibt Projektmappe, Auftragsmappe, Kunden-/Gewerkauswertung. Was fehlt: **eine A4-Seite pro Projekt** — Auftragssumme, Nachträge, Ist-Lohn, Ist-Material, Fremdleistung, Ergebnis, Marge, Std.-Vergleich, Top-3-Abweichungen. Das ist das Blatt, das man nach Projektende ablegt bzw. mit dem man Preise fürs nächste Angebot begründet.

### P7 — Betriebsablauf-Effizienz (Quick Wins)
1. **„Bestellungen aus Kalkulation"** existiert — ergänzen um Bestellvorschlag aus **Mindestbestand** (kritische Lagerpositionen → Sammelbestellung je Lieferant mit einem Klick; der Button „Sammelbestellung erstellen" existiert, sollte aber direkt aus der roten Dashboard-Kachel „Bestellungen: Lagerbestand kritisch" erreichbar sein).
2. **Wochenplanung:** Drag & Drop-Kalender ist stark. Ergänzen: „Vorwoche kopieren" je Kolonne und Konflikt-Warnung, wenn ein MA auf 2 Aufträge am selben Tag > 1,0 Tagesanteil gezogen wird (wird derzeit still auf 1,0 skaliert — das sollte sichtbar sein).
3. **Berichts-Disziplin:** Der Bericht-Reminder nach Login existiert — zusätzlich eine Spalte „Bericht fehlt seit X Tagen" in der Auftragsliste, damit die Bauleitung es ohne Popup sieht.
4. **Rechnungs-Durchlaufzeit:** Workflow-Kachel „Abschließen & abrechnen" existiert — ergänzen um KPI „Ø Tage von Auftragsabschluss bis Rechnungsstellung" im Cockpit (Cash-Hebel Nr. 1 im Handwerk).
5. **OPOS/Mahnwesen:** vorhanden — auf dem Dashboard fehlt aber eine Kachel „Überfällige Forderungen: X € (davon > 30 Tage: Y €)" neben der Finanzübersicht.

---

## 6. Priorisierte Roadmap-Empfehlung

| Prio | Maßnahme | Aufwand | Wirkung |
|---|---|---|---|
| 1 | Bug: Modal schließen bei Tab-Wechsel | sehr klein | UI-Grundvertrauen |
| 2 | Live-Ist-Ansicht für laufende Aufträge (P1) | klein (Daten existieren) | Kostenkontrolle in Echtzeit |
| 3 | Stunden-Soll/Ist je Auftrag in h (P3) | klein | Führungsgröße für Bauleitung |
| 4 | Regie-/Nachtrags-Transparenz (P4) | mittel | direkte Mehrerlöse |
| 5 | Positions-Verteilung in Tagesbericht + Lagerentnahme (P2) | mittel | bessere Kalkulation über Zeit |
| 6 | Projektergebnis-PDF (P6) | klein | Abschluss-Routine, Wissensaufbau |
| 7 | Quick Wins Betriebsablauf (P7) | klein–mittel | weniger Klicks, schnellere Rechnung |
| 8 | Fahrtzeiten & Gerätekosten | mittel | vollständigere Nachkalkulation |
| 9 | Verbrauchsmaterial Belegbasis (P5) | mittel | genauere Auftragsergebnisse |

---

## 7. Nachtrag: Testrunde 2 — End-to-End-Workflow, Lasttest, Fixes (05.07.2026)

### End-to-End-Geschäftsablauf (alles im echten Browser durchgespielt)

| Schritt | Ergebnis |
|---|---|
| Projekt-Wizard (4 Schritte: Kunde → HV → WE → Stammdaten+Gewerke) | ✅ Projekt + Auftrag angelegt; saubere Validierung (Warnung bei fehlendem Auftrags-PDF) |
| Kalkulation | ✅ LV-Position 10 m² × 85 € → Summe 850 €, Material 40 % = 340 €, Rohgewinn 510 € — korrekt |
| Kalender-Zuweisung | ✅ Montags-Zuweisung erzeugt Ist-Lohn 226 € (Lisa Müller); Sonntag korrekt 0 € (Tagessoll So = 0) |
| Auftrags-Abschluss | ✅ Prozess-Gate greift: ohne unterschriebenen Bericht wird der Abschluss verweigert; mit Bericht klappt es |
| Nachkalkulation | ✅ Übernimmt Vorkalkulation, Lohn automatisch aus Kalender (gesperrt), tatsächlicher Gewinn korrekt |
| Rechnung | ✅ „Aus Vorkalkulation übernehmen" → RE-2026-0004, 850 € netto / 1.011,50 € brutto, fortlaufende Nummer; Validierung „Kein Kunde am Projekt" verhindert Speichern ohne Kunde |
| Rechnungs-PDF | ✅ (nach lib/-Fix, s.u.) sauberes DIN-5008-Vektor-PDF mit Briefkopf, PSP/Auftrags-/Bestellnummern |
| Mitarbeiter-Login | ✅ Admin setzt Passwort, l.mueller kann sich anmelden, MA-Ansicht (Kalender/Meine Projekte/Berichte) funktioniert |
| Lasttest 300 Projekte / 616 Aufträge / ~1.200 Kalendertage | State nur 692 KB, Speichern 27 ms; Tabs Rechnungen/Einkauf/LV weiter < 25 ms |

### In Testrunde 2 gefundene und BEHOBENE Probleme

1. **`lib/`-Ordner fehlte im Repository (kritisch).** `index.html` lädt alle Bibliotheken lokal („KOMPLETT OFFLINE"), aber das Repo enthielt nur die HTML-Datei. Folge: PDF-Export („PDF-Bibliotheken nicht geladen"), ZIP-Voll-Backup, Eingangsrechnungs-PDF-Vorschau und QR-Codes waren komplett funktionsunfähig. → jsPDF, html2canvas, html2pdf, JSZip, pdf.js, qrcodejs ergänzt; Rechnungs-PDF im Browser verifiziert. **Noch offen:** `lib/tesseract/` (OCR-Texterkennung für Eingangsrechnungen) fehlt weiterhin — bei Bedarf ergänzen.
2. **„Auswertungen"-Tab: 15,4 s → 1,1 s** bei 300 Projekten. Ursachen: `resolveAssignmentRef` durchsuchte pro Aufruf alle Projekte×Aufträge (jetzt Index-Map mit Cache-Invalidierung) und `buildWeekAggregates` wiederholte die komplette Auftragsberechnung pro Mitarbeiter (jetzt einmal pro Auftrag). Ergebniswerte mit Demodaten (KW 27) auf Cent-Gleichheit verifiziert.
3. **Globale Suche stürzte ab** (`e.username` existiert am Mitarbeiter nicht — Feld heißt `login`) — jede Suche über das Legacy-Suchfeld warf einen TypeError. Behoben.
4. **Tippfehler im Rechnungs-PDF:** „Rechnungnummer" → „Rechnungsnummer".
5. (Aus Runde 1, ebenfalls gefixt: Modal bleibt bei Tab-Wechsel offen; Notizen-FAB verdeckt Tabellenzeilen.)

### Verbleibende Beobachtungen aus Testrunde 2

- **Renderzeiten bei 300+ Projekten:** Dashboard ~2,5 s, Projekte ~3,0 s, Cockpit ~3,5 s (Kalender 0,1 s, übrige Tabs < 25 ms). Für die Zielgröße eines Einzelbetriebs (< 100 aktive Projekte) unkritisch; wer mehr Historie ansammelt, profitiert von Archivierung (existiert) oder einer weiteren Memoisierung der Verbrauchsmaterial-Umlage.
- **PDF-Anrede:** Bei Firmenkunden wird „Frau/Herr" vor dem Firmennamen gedruckt (Anrede des Ansprechpartners auf die Firma angewandt) — Anrede nur bei Personen ausgeben.
- **Fehlermeldung PDF:** „bitte Internetverbindung prüfen" ist irreführend, da die Bibliotheken lokal liegen — besser: „lib/-Ordner fehlt/unvollständig".
- Der in einem Testlauf beobachtete plötzliche „GESPERRT"-Zustand war ein Race in der Test-Automatisierung (Login-Klick vor fertigem State-Load), **kein App-Fehler** — im Leerlauf und über alle Abläufe blieb die Admin-Session stabil.

---

*Testumgebung: Chromium (Playwright), lokaler HTTP-Server. Demodaten der App (loadDemoIfEmpty). Zeilenangaben: `index.html` Stand Commit 97dd6ee (Runde 1) bzw. 1a5f141 (Runde 2).*
