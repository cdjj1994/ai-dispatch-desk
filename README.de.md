[中文](README.md) · [English](README.en.md)

⚠ Diese Übersetzung entspricht teilweise einem älteren Stand. Aktueller Status: v1.2, in aktiver Entwicklung — siehe README auf vereinfachtem Chinesisch.


<p align="center">
  <img src="logo-full.png" alt="AI Dispatch Desk" width="640">
</p>

# AI Dispatch Desk

**Verwandle eine Gruppe von KIs in dein Team.**

AI Dispatch Desk ist ein „Integrator von Arbeitsplätzen": Er bringt große Modelle verschiedener Anbieter in einen gemeinsamen Raum, in dem du ihnen Aufgaben zuteilst, Regeln festlegst, das Kontobuch prüfst und Zusammenfassungen durchsiehst — wie bei der Führung eines Teams. Du sagst nur, welches Ergebnis du willst; Zuteilung, Koordination, Staffelübergaben und Abnahme übernimmt der Desk.

- **Neutral**: an keinen einzelnen Modellanbieter gebunden — nutze, wer am stärksten ist, oder wer am günstigsten ist
- **Mühelos**: ein Einstieg für alle Modelle, kein Hin- und Herwechseln zwischen mehreren Produkten
- **Deine Daten bleiben auf deinem Rechner**: Alle Daten werden nur lokal gespeichert, niemals in der Cloud

## So öffnest du es

Dieses Repository veröffentlicht ein **Frontend aus einer einzigen Datei**: Lade [`index.html`](index.html) herunter und öffne die Datei direkt im Browser.

- Keine Registrierung, keine Aktivierung, keine Cloud
- Keine Installation, kein Build, kein Server nötig
- Alle Daten liegen im lokalen Speicher des Browsers (localStorage / IndexedDB); Archive lassen sich exportieren und importieren

## Umgesetzte Funktionen (Demo-Edition)

- **Räume und Mitglieder**: mehrere völlig unabhängige Räume; Mitglieder und Admins werden pro Raum konfiguriert; jedes Mitglied hat Kontoname, Rolle und Aktivitätsstatus
- **Drei Zuteilungsmodi**: parallel, Staffel und Gleichaufgaben-Arena; Zuteilung per Eingabetaste; Aufgabenkarten mit Fortschritt, Wiederholung nach Fehlern und Abbruch
- **Koordinationsregeln**: Zuteilung + Bestätigung, Erfolgsquote zuerst, Diskussions-Abbruchschalter, Übernahme-Sperre, und die Entscheidung des Admins ist endgültig; Regeln lassen sich ein-/ausschalten und hinzufügen
- **Automatischer Quotenwechsel**: Stößt ein Mitglied mitten in einer Aufgabe an ein Quoten- oder Ratenlimit, geht die Arbeit automatisch an das nächste Mitglied der Ausweichkette — mit der ursprünglichen Aufgabe und dem bereits fertigen Teil
- **Kontobuch und Protokolle**: Jeder Aufruf wird verbucht; Aufrufprotokolle und Leistungsakten der Mitglieder sind einsehbar
- **Gedächtnis und Regeln**: eine gemeinsame Gedächtnisschicht, mit allen Mitgliedern synchronisiert; eine Regelübersicht plus die Basislinien des Desk (Fehler ehrlich melden, empfindliche Aktionen vorher genehmigen lassen, Daten nur lokal)
- **Skills und Konnektoren**: ein Skill-Katalog mit Suche, Kategorien, Installation und Deaktivierung; ein Konnektor-Katalog zur Verwaltung externer Dienstverbindungen
- **Informationszentrum** (die Suchleiste oben als Overlay): Modell-Ranglisten (fünf Listen + ein Mehrlinien-Trenddiagramm), Anbieter-News, offizielle Angebote, Skill-Vorschläge, Regel-Vorschläge und Konnektor-Empfehlungen
- **Live-Informationsband**: ein Laufband in der Untertitelzeile mit Vorlage nach Wahl (Beobachtungsliste / Live-Nachrichten / aus)
- **Visuelle Seite**: eine Mitglieder-Sternenkarte und eine Live-Datenzeile
- **Hilfsfunktionen**: To-do-Zentrale, Vorschlagsbox, Aufgabenvorlagen, Vorschaufenster rechts, Cloud-PC-Empfehlungen und -Bindung sowie Klangsignale für vier Ereignistypen
- **Erststart-Assistent**: erstes Modell verbinden → Verbindungstest → Erststart-Empfehlungen → Admin wählen → ersten Raum erstellen; dazu ein vollständig gekennzeichneter Rundgang-Modus

## Zur Demo (bitte zuerst lesen)

Dieses Repository ist eine **Frontend-Demo-Edition**, ehrlich gekennzeichnet:

- Modellantworten, Aufgabenausführung, Ranglistenwerte, Angebote, Kurse, Verbindungszustände und Ähnliches sind **Demodaten** und in der Oberfläche überall als „Demo" gekennzeichnet
- Es ist noch keine echte Anbieter-API angebunden; die geplante Anschlussform ist das „Einbetten" — der Desk ist Host und startet die offizielle CLI oder Webversion jedes Anbieters, mit dem eigenen Konto des Kunden; die Plattform leitet nichts durch und speichert keine Schlüssel in der Cloud
- Die Funktion „Nach Updates suchen" in den Einstellungen ist eine Demo-Prüfung und mit keiner echten Update-Quelle verbunden

Die Grenze zwischen festgelegten Funktionen und Demo-Verhalten richtet sich nach den Kennzeichnungen in der Oberfläche; diese README stellt nicht umgesetzte Fähigkeiten nicht als umgesetzt dar.

## Technische Hinweise

- Eine einzige HTML-Datei mit sämtlichem CSS und JavaScript, null Abhängigkeiten, null Build
- Dunkle Oberfläche; die Designsprache ist „Whispering Radiance": Das Licht folgt der Maus, Auswahl zeigt sich nur durch Aufhellen, ohne Rahmen und ohne Farbblöcke
- Die Desktop-Edition soll dieselbe HTML-Datei per Electron für Windows / macOS verpacken

## Logo

<p>
  <img src="logo-icon.png" alt="AI Dispatch Desk Logo" width="160">
</p>

Ein Logo aus einem Strich: Eine Linie kommt von links horizontal herein, läuft einen vollen Kreis und geht rechts wieder hinaus — Disposition heißt, alle Fähigkeiten auf einer einzigen Linie fließen zu lassen.

---

AI Dispatch Desk wird laufend weiterentwickelt, und dieses Repository wird mit jeder Version aktualisiert.
