# ZES – Zeiterfassungssystem (Prototyp)

Klickbarer Prototyp eines Zeiterfassungssystems für die fiktive **Innotec Engineering AG**.
Entstanden im Modul **M306 «Kleinprojekte abwickeln»** an der GBS St. Gallen.

> ⚠️ Prototyp zur Veranschaulichung – kein produktives System. Alle Personen, Projekte und Zahlen sind erfunden.

**Live-Demo:** https://amaribraimi.github.io/zes-prototyp/

## Funktionen

| Ansicht | Was man sieht |
|---|---|
| **Mitarbeitende** | Zeit auf Projekte erfassen, Stempeluhr, mobile Ansicht, automatische Pausenprüfung nach Arbeitsgesetz (Art. 15 ArG) |
| **Projektleitung** | Stunden pro Projekt, Budgetwarnung ab 80 %, Stunden nach Mitarbeitenden |
| **Personalbüro** | Gleitzeitsaldo, Absenzen, Ferienanträge, Monatsabschluss per Klick |
| **Kiosk** | Dashboards für die Bildschirme von Personalbüro, Entwicklungsleitung und Projektleitung |

Weitere Funktionen:
- Beim Öffnen gibt man den eigenen Namen ein. Danach führt eine kurze Tour in 5 Schritten durch die Pausenprüfung (jederzeit wieder über «Tour starten»).
- Ein QR-Code-Generator für den Messestand ist eingebaut.
- «Zurücksetzen» stellt den Ausgangszustand der Demo wieder her.

## Demo ausprobieren

1. Die Live-Demo aufrufen oder `index.html` im Browser öffnen.
2. Namen eingeben.
3. In der Ansicht «Mitarbeitende» auf **«Demo: 8 h ohne Pause»** und danach auf **«Buchen»** klicken: Das System weist die Buchung wegen fehlender Pause ab.

## Technik

- Eine einzige HTML-Datei (HTML, CSS und JavaScript).
- Keine externen Bibliotheken oder Dienste, läuft auch offline.
- Responsive für Desktop, Tablet und Smartphone.
- Eingaben werden nur lokal im Browser gespeichert (localStorage).
- «Meine Woche» beginnt jeden Montag neu mit frischen Beispieldaten.
- Link-Vorschau (Open Graph) und App-Icon für Smartphones.
- Bedienbar mit Tastatur: Pfeiltasten in den Tabs, Fokus bleibt in offenen Dialogen.

## Team

- Leonit Dautaj – Projektleiter
- David Gataric – Qualitätsverantwortlicher
- Amar Ibraimi – Business Analyst

## Hinweis zur KI-Nutzung

Der Prototyp wurde mit Unterstützung von Claude (Anthropic) erstellt und vom Projektteam geprüft und angepasst.

## Präsentation

Die Projektpräsentation liegt als [ZES_Projektpraesentation_M306.pptx](ZES_Projektpraesentation_M306.pptx) im Repository.
