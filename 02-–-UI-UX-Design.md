## 1. Design Philosophy

Body Progress verfolgt einen minimalistischen, modernen und datenorientierten Designansatz. Die Anwendung soll hochwertig und sportlich wirken, dabei übersichtlich und einfach bedienbar bleiben.

**Grundprinzipien:**
- Mobile First
- Klare und einheitliche Gestaltung
- Gute Lesbarkeit und ausreichende Kontraste
- Verständliche Rückmeldungen bei Aktionen
- Schneller Zugriff auf häufig verwendete Funktionen
- Übersichtliche Darstellung von Messwerten und Fortschritten

## 2. Visual Design

### Farben und Theme

Die Anwendung verwendet ausschließlich ein dunkles Farbschema mit Schwarz und Gold als Hauptfarben. Ein Light Mode ist für Version 1.0 nicht vorgesehen.

| Element | Farbe |
|---|---|
| Primary / Gold | `#D8B45A` |
| Background | `#090A0D` |
| Surface | `#17191F` |
| Secondary Surface | `#23262E` |
| Primary Text | `#E8E8EC` |
| Secondary Text | `#A9A9AD` |
| Border | `#34302A` |
| Success | `#36C98A` |
| Warning | `#F5C451` |
| Error | `#EF4444` |
| Information | `#438BF2` |

Gold dient als Akzentfarbe für Fortschritt und wichtige Aktionen. Statusfarben werden ausschließlich zur Kennzeichnung entsprechender Zustände verwendet.

### Typografie und Komponenten

- Schrift: Inter oder system-ui.
- Große Darstellung wichtiger Kennzahlen.
- Klare Hierarchie zwischen Überschriften und ergänzenden Informationen.
- Abgerundete Karten, dezente Rahmen und einheitliche Abstände.
- Wiederverwendbare Buttons, Eingabefelder und Icons.
- Einheitliche Diagrammgestaltung.

## 3. Navigation

Die Anwendung besitzt fünf Hauptbereiche:

| Bereich | Funktion |
|---|---|
| Dashboard | Aktuelle Werte und tägliche Ziele |
| Verlauf | Diagramme und Messhistorie |
| Milestones | Gewichtsetappen |
| Fotos | Fortschrittsdokumentation |
| Übersicht | 365-Tage-Kalender |

**Mobile:** Bottom Navigation mit fünf Einträgen.

**Desktop:** Vertikale Sidebar mit identischer Navigationsstruktur.

Die Funktion „Neue Messung“ wird über einen prominenten Button im Dashboard aufgerufen und erhält keinen eigenen Navigationseintrag.

## 4. Main Views

### 4.1 Dashboard

Das Dashboard ist die zentrale Startseite. Der Körperfettanteil (KFA) steht im Mittelpunkt.

Enthaltene Elemente:
- KFA mit kreisförmiger Fortschrittsanzeige
- Gewicht mit horizontalem Fortschrittsbalken
- BMI und ergänzende Kennzahlen
- Tägliche Ziele: Kraftsport, Ernährung und Cardio
- Button „Neue Messung“
- Nächster Gewichtsmilestone
- Letzte Messung

Der KFA-Fortschritt wird anhand von Start-KFA und Ziel-KFA berechnet. Bei 36 % Start-KFA und 20 % Ziel-KFA entsprechen 28 % einem Fortschritt von 50 %. Der tatsächliche Zielabschluss erfordert einen KFA unter 20 %.

Das Gewicht ist eine ergänzende Kennzahl und wird visuell weniger prominent dargestellt. Tägliche Ziele können unabhängig voneinander aktiviert und deaktiviert werden.

### 4.2 Verlauf und Statistiken

Die Verlaufsansicht visualisiert alle erfassten Körperwerte:

- Gewicht
- KFA
- BMI
- Bauchumfang
- Brustumfang
- Bizepsumfang
- Hüftumfang
- Oberschenkelumfang

Nutzer können Messwert und Zeitraum auswählen. Die Werte werden als Liniendiagramm dargestellt. Durch Antippen eines Messpunkts werden Datum und Wert angezeigt. Zusätzlich bleibt die zugrunde liegende Messhistorie einsehbar.

Verfügbare Zeiträume: 1 Monat, 3 Monate, 6 Monate, 1 Jahr und alle Messungen.

### 4.3 Milestones

Die vordefinierten Gewichtsetappen werden als vertikale Timeline dargestellt.

Jeder Eintrag enthält Zielgewicht, Bezeichnung, Beschreibung, ungefähres Erreichungsdatum und Status.

- Erreichte Milestones werden grün markiert.
- Der nächste Milestone wird hervorgehoben.
- Zukünftige Milestones bleiben neutral.
- Die automatische Erkennung erfolgt nach drei beliebigen Messungen, bei denen das jeweilige Zielgewicht erreicht oder unterschritten wurde.

### 4.4 Progress Photos

Pro Messung können bis zu vier optionale Fotos gespeichert werden:

- Gesicht frontal
- Gesicht seitlich
- Ganzkörper frontal
- Ganzkörper seitlich

Die Galerie gruppiert Fotos nach Messdatum und zeigt zusätzlich Gewicht und KFA an. Einzelne Fotos können vergrößert betrachtet werden.

**Photo Alignment Guide:**
- SVG-Silhouette als Orientierungshilfe während der Aufnahme.
- Eigene Vorlage für jede Perspektive.
- Standardmäßig aktiviert, aber deaktivierbar.
- Transparenz einstellbar.
- Zusätzliche Orientierungslinien.
- Overlay wird nicht in das gespeicherte Foto eingebrannt.

Automatischer Fotovergleich, KI-Analyse und Körpererkennung sind nicht Bestandteil von Version 1.0.

### 4.5 Neue Messung

Das Messformular wird über das Dashboard geöffnet.

**Eingaben:**
- Messdatum
- Gewicht und KFA
- Bauch-, Brust-, Bizeps-, Hüft- und Oberschenkelumfang
- Bis zu vier optionale Fortschrittsfotos

Der BMI wird automatisch anhand der hinterlegten Körpergröße berechnet.

Pflichtfelder und optionale Angaben werden klar unterschieden. Eingaben werden vor dem Speichern validiert. Erfolgreiche Aktionen und Fehler erhalten verständliche Rückmeldungen.

### 4.6 Jahresübersicht

Die Jahresübersicht visualisiert die täglichen Ziele über alle 365 Tage vom 01.11.2026 bis zum 31.10.2027.

- Chronologische Darstellung mit Gruppierung nach Monaten.
- Jeder Tag wird durch ein eigenes Kästchen dargestellt.
- Vergangene Tage können angetippt werden, um ihre Zielerfüllung einzusehen.

| Status | Bedeutung |
|---|---|
| Grün | Alle drei Ziele erreicht |
| Gelb | Ein oder zwei Ziele erreicht |
| Rot | Kein Ziel erreicht, aber Eintrag vorhanden |
| Neutral | Vergangener Tag ohne Eintrag |
| Grau | Tag liegt in der Zukunft |

## 5. Responsive Design

Die Anwendung unterstützt Smartphone, Tablet und Desktop.

- **Smartphone:** Einspaltiges Layout, Bottom Navigation, große Bedienelemente und optimierte Formulare.
- **Tablet:** Flexible Kartenanordnung und optional zweispaltige Layouts.
- **Desktop:** Sidebar, mehrspaltiges Dashboard und größere Diagramme.

Die Funktionalität bleibt auf allen Geräten identisch.

## 6. UX Guidelines

1. Häufig verwendete Aktionen müssen schnell erreichbar sein.
2. Das Dashboard priorisiert den KFA.
3. Tägliche Ziele müssen unkompliziert erfassbar sein.
4. Neue Messungen sollen schnell eingetragen werden können.
5. Diagramme müssen auch bei wenigen Messwerten sinnvoll dargestellt werden.
6. Fehlende Daten erhalten sinnvolle Leerzustände.
7. Aktionen erhalten verständliches Feedback.
8. Statusfarben sind nicht das einzige Unterscheidungsmerkmal.
9. Persönliche Messdaten und Fotos sind ausschließlich für den autorisierten Benutzer zugänglich.
10. Alle Ansichten müssen mobil komfortabel bedienbar sein.

## 7. Out of Scope – Version 1.0

- Light Mode
- Automatischer Fotovergleich
- KI-gestützte Fotoanalyse oder Körpererkennung
- Komplexe Animationen
- Individuell konfigurierbare Dashboards
- Umfangreiche Design-Personalisierung
- Zusätzliche Navigationsbereiche

## 8. Design Decisions Summary

| Bereich | Entscheidung |
|---|---|
| Design | Minimalistisch, modern, datenorientiert |
| Farbschema | Schwarz und Gold |
| Theme | Dark Mode |
| Navigation | Fünf Hauptbereiche |
| Mobile Navigation | Bottom Navigation |
| Desktop Navigation | Sidebar |
| Dashboard-Fokus | KFA |
| KFA-Anzeige | Kreisförmiger Fortschrittsbalken |
| Gewichtsanzeige | Horizontaler Fortschrittsbalken |
| Neue Messung | Dashboard-Button |
| Fotoaufnahme | SVG-Silhouetten-Overlay |
| Fotovergleich | Nicht in Version 1.0 |
| Responsive Design | Smartphone, Tablet und Desktop |

## 9. Definition of Done

Das UI/UX-Konzept gilt als abgeschlossen, wenn:

- Das visuelle Grunddesign und die Farbpalette definiert sind.
- Die Navigationsstruktur festgelegt ist.
- Alle sechs Hauptansichten beschrieben sind.
- Die wichtigsten Interaktionen dokumentiert sind.
- Das Responsive-Verhalten definiert ist.
- Die Fotoaufnahme inklusive Alignment Guide spezifiziert ist.
- Die UX-Richtlinien festgelegt sind.
- Der Funktionsumfang für Version 1.0 abgegrenzt ist.