## 1. Design Philosophy

Body Progress verfolgt einen minimalistischen, modernen und datenorientierten Designansatz.

Die Anwendung soll eine sportliche und hochwertige Ästhetik vermitteln, ohne überladen oder unnötig kompliziert zu wirken.

Der Schwerpunkt liegt auf einer intuitiven Bedienung, einer übersichtlichen Darstellung persönlicher Fortschritte und einer möglichst schnellen Erfassung täglicher Aktivitäten und Körpermessungen.

### Design Principles

| Prinzip | Beschreibung |
|---|---|
| Mobile First | Smartphones sind die primäre Zielplattform. |
| Simplicity | Wenige, klar strukturierte Informationsbereiche. |
| Consistency | Einheitliche Gestaltung und Bedienung aller Ansichten. |
| Accessibility | Gute Lesbarkeit, ausreichende Kontraste und große Touchflächen. |
| Data Visualization | Diagramme und Statistiken stehen im Mittelpunkt. |
| User Feedback | Aktionen und Änderungen erhalten verständliche Rückmeldungen. |
| Efficiency | Häufig verwendete Funktionen sind schnell erreichbar. |

## 2. Visual Design

### 2.1 Color Scheme

Body Progress verwendet ein ausschließlich dunkles Farbschema mit Schwarz und Gold als Hauptfarben.

Gold repräsentiert Fortschritt, wichtige Aktionen und positive Entwicklungen. Der dunkle Hintergrund sorgt für eine ruhige und kontrastreiche Darstellung.

Ein Light Mode ist für Version 1.0 nicht vorgesehen.

### Color Palette

| Element | Farbe | Hex |
|---|---|---|
| Primary | Gold | `#D8B45A` |
| Background | Near Black | `#090A0D` |
| Surface | Dark Navy | `#17191F` |
| Secondary Surface | Dark Grey | `#23262E` |
| Primary Text | Off White | `#E8E8EC` |
| Secondary Text | Grey | `#A9A9AD` |
| Border | Dark Grey | `#34302A` |
| Success | Green | `#36C98A` |
| Warning | Yellow | `#F5C451` |
| Error | Red | `#EF4444` |
| Information | Blue | `#438BF2` |

Gold ist die primäre Akzentfarbe. Die zusätzlichen Statusfarben dienen ausschließlich der Unterscheidung bestimmter Zustände.

### 2.2 Typography

- Primäre Schrift: Inter oder system-ui.
- Klare Hierarchie zwischen Überschriften, Kennzahlen und Beschreibungen.
- Große Schrift für wichtige Messwerte.
- Kleine, zurückhaltende Beschriftungen für ergänzende Informationen.

### 2.3 Components

Die Anwendung verwendet ein einheitliches Komponentendesign:

- Abgerundete Karten.
- Dezente Rahmen und Hintergrundunterschiede.
- Einheitliche Abstände.
- Wiederverwendbare Buttons und Eingabefelder.
- Einheitliche Icons.
- Konsistente Diagrammgestaltung.

## 3. Application Navigation

Die Anwendung besitzt fünf Hauptbereiche.

| Bereich | Funktion |
|---|---|
| Dashboard | Aktuelle Werte und tägliche Ziele |
| Verlauf | Diagramme und Messhistorie |
| Milestones | Gewichtsmilestones |
| Fotos | Fortschrittsdokumentation |
| Übersicht | 365-Tage-Kalender |

### Navigation Behavior

**Mobile:**
- Bottom Navigation mit fünf Einträgen.
- Aktiver Bereich wird visuell hervorgehoben.
- Navigation ist jederzeit erreichbar.

**Desktop:**
- Vertikale Sidebar.
- Gleiche Navigationsstruktur wie auf mobilen Geräten.

Die Funktion "Neue Messung" erhält keinen eigenen Navigationseintrag. Sie wird über einen prominenten Button im Dashboard aufgerufen.

## 4. Main Views

### 4.1 Dashboard
<img width="1199" height="1312" alt="grafik" src="https://github.com/user-attachments/assets/f6fc5d17-a14e-497d-8490-b68a13c24063" />  

Das Dashboard ist die zentrale Startseite der Anwendung.

Die wichtigste Kennzahl ist der Körperfettanteil (KFA), da dieser unmittelbar mit dem eigentlichen Challenge-Ziel verbunden ist.

#### Layout

1. Aktueller KFA mit kreisförmiger Fortschrittsanzeige.
2. Aktuelles Gewicht mit horizontalem Fortschrittsbalken.
3. BMI und ergänzende Kennzahlen.
4. Tägliche Ziele.
5. Button "Neue Messung".
6. Nächster Gewichtsmilestone.
7. Letzte Messung.

#### KFA Progress Indicator

Der KFA wird über einen kreisförmigen Fortschrittsbalken dargestellt.

Der Balken zeigt den Fortschritt zwischen dem persönlichen Start-KFA und dem Ziel-KFA.

Beispiel bei einem Start-KFA von 36 % und einem Ziel-KFA von 20 %:

- 36 % KFA = 0 % Fortschritt.
- 28 % KFA = 50 % Fortschritt.
- 20 % KFA = 100 % Fortschritt.

Der aktuelle KFA wird zusätzlich als numerischer Wert angezeigt.

Die Fortschrittsberechnung basiert auf dem Start-KFA und dem Zielwert. Das Erreichen des Ziels erfordert weiterhin einen tatsächlichen KFA von unter 20 %.

#### Weight Progress Indicator

Das aktuelle Gewicht wird unterhalb der KFA-Anzeige dargestellt.

Ein kleinerer horizontaler Fortschrittsbalken visualisiert die Entwicklung zwischen Startgewicht und festgelegtem Zielgewicht.

Das Gewicht ist eine ergänzende Kennzahl und besitzt nicht dieselbe visuelle Priorität wie der KFA.

#### Daily Goals

Die drei täglichen Ziele werden direkt im Dashboard angezeigt:

- Kraftsport
- Ernährung
- Cardio

Jedes Ziel kann unabhängig abgehakt und wieder deaktiviert werden.

Die Bedienung soll mit möglichst wenigen Interaktionen möglich sein.

### 4.2 Progress & Statistics
<img width="1536" height="1024" alt="grafik" src="https://github.com/user-attachments/assets/de3ead65-170f-40b3-8047-bd0c2af9c027" />  

Die Verlaufsansicht visualisiert die Entwicklung aller erfassten Körperwerte.

#### Available Metrics

1. Gewicht
2. Körperfettanteil
3. BMI
4. Bauchumfang
5. Brustumfang
6. Bizepsumfang
7. Hüftumfang
8. Oberschenkelumfang

#### Chart Interaction

- Auswahl des gewünschten Messwerts.
- Auswahl eines Zeitraums.
- Darstellung der Messwerte als Liniendiagramm.
- Anzeige von Datum und Wert beim Antippen eines Messpunkts.
- Darstellung der zugrunde liegenden Messhistorie.

Mögliche Zeiträume:

- 1 Monat
- 3 Monate
- 6 Monate
- 1 Jahr
- Alle Messungen

Die Diagramme sollen übersichtlich bleiben und keine unnötigen Informationen darstellen.

### 4.3 Milestones
<img width="1536" height="1024" alt="grafik" src="https://github.com/user-attachments/assets/2c2bf242-5395-4e2f-8616-ba988dc81981" />  


Die Milestone-Ansicht stellt die vordefinierten Gewichtsetappen dar.

#### Layout

Die Milestones werden als vertikale Timeline dargestellt.

Jeder Eintrag enthält:

- Zielgewicht.
- Bezeichnung.
- Beschreibung.
- Ungefähres Erreichungsdatum.
- Status.

Erreichte Milestones werden mit einem grünen Status gekennzeichnet.

Der nächste Milestone wird visuell hervorgehoben.

Zukünftige Milestones bleiben neutral dargestellt.

Die automatische Erkennung basiert auf drei beliebigen Messungen, bei denen das entsprechende Zielgewicht erreicht oder unterschritten wurde.

### 4.4 Progress Photos
<img width="1536" height="1024" alt="grafik" src="https://github.com/user-attachments/assets/6e9633de-7f47-4726-bafa-9550599e575d" />  

Die Fotoansicht dokumentiert körperliche Veränderungen über den gesamten Challenge-Zeitraum.

#### Photo Categories

Pro Messung können maximal vier Fotos gespeichert werden:

| Kategorie | Perspektive |
|---|---|
| Face Front | Gesicht frontal |
| Face Side | Gesicht seitlich |
| Body Front | Ganzkörper frontal |
| Body Side | Ganzkörper seitlich |

Alle Fotos sind optional.

#### Gallery Layout

- Fotos werden nach Messdatum gruppiert.
- Jede Gruppe zeigt Datum, Gewicht und KFA.
- Fotos werden innerhalb einer Gruppe nach Perspektive sortiert.
- Einzelne Fotos können vergrößert betrachtet werden.

Ein automatischer Vergleich verschiedener Messzeitpunkte ist nicht Bestandteil von Version 1.0.

#### Photo Alignment Guide

Bei der Aufnahme wird eine transparente Silhouette als Orientierungshilfe über das Kamerabild gelegt.

Für jede der vier Perspektiven existiert eine eigene Vorlage.

Funktionalitäten:

- Silhouette standardmäßig aktiviert.
- Overlay kann manuell deaktiviert werden.
- Transparenz kann angepasst werden.
- Orientierungslinien unterstützen die Positionierung.
- Das Overlay wird nicht in das gespeicherte Foto eingebrannt.

Die Umsetzung erfolgt ohne KI oder automatische Bilderkennung.

### 4.5 New Measurement
<img width="1536" height="1024" alt="grafik" src="https://github.com/user-attachments/assets/a36f7b71-8e8b-452e-be1d-136febed0aa1" />  

Das Messformular wird über den Button "Neue Messung" im Dashboard geöffnet.

#### Form Structure

**1. Date**
- Messdatum.

**2. Body Measurements**
- Gewicht.
- Körperfettanteil.
- BMI (automatisch berechnet).

**3. Body Circumferences**
- Bauch.
- Brust.
- Bizeps.
- Hüfte.
- Oberschenkel.

**4. Progress Photos**
- Gesicht frontal.
- Gesicht seitlich.
- Ganzkörper frontal.
- Ganzkörper seitlich.

Fotos sind optional.

#### Form Behavior

- BMI wird automatisch anhand der hinterlegten Körpergröße berechnet.
- Pflichtfelder und optionale Felder werden klar unterschieden.
- Eingaben werden vor dem Speichern validiert.
- Erfolgreiches Speichern wird bestätigt.
- Fehler werden verständlich angezeigt.

### 4.6 Year Overview
<img width="1536" height="1024" alt="grafik" src="https://github.com/user-attachments/assets/d4c57620-8eef-4506-a4ab-7b5815aa12f5" />  

Die Jahresübersicht stellt die täglichen Ziele über den gesamten Challenge-Zeitraum dar.

#### Layout

- 365 Tageskästchen.
- Chronologische Anordnung.
- Gruppierung nach Monaten.
- Jeder Tag besitzt eine eigene Statusfarbe.

#### Color States

| Farbe | Bedeutung |
|---|---|
| Gold/Grün | Alle drei Ziele erreicht |
| Gelb | Ein oder zwei Ziele erreicht |
| Rot | Kein Ziel erreicht |
| Neutral | Vergangener Tag ohne Eintrag |
| Grau | Tag liegt in der Zukunft |

#### Interaction

Beim Antippen eines vergangenen Tages werden dessen tägliche Ziele angezeigt.

Die Übersicht beginnt am 01.11.2026 und endet am 31.10.2027.

## 5. Responsive Design

Body Progress wird für drei Bildschirmkategorien optimiert.

### Smartphone

- Bottom Navigation.
- Einspaltiges Layout.
- Große Bedienelemente.
- Optimierte Formulare.
- Diagramme mit angepasster Darstellung.

### Tablet

- Flexible Kartenanordnung.
- Optional zweispaltiges Layout.
- Größere Diagramme.
- Angepasste Navigation.

### Desktop

- Vertikale Sidebar.
- Mehrspaltige Dashboard-Anordnung.
- Größere Diagramme.
- Optimierte Darstellung von Messhistorie und Statistiken.

Die Funktionalität bleibt auf allen Geräten identisch.

## 6. UX Guidelines

Für die gesamte Anwendung gelten folgende Regeln:

1. Häufig verwendete Aktionen müssen schnell erreichbar sein.
2. Das Dashboard priorisiert den KFA.
3. Die tägliche Zielerfassung muss unkompliziert funktionieren.
4. Neue Messungen sollen möglichst schnell eingetragen werden können.
5. Diagramme müssen auch bei wenigen Messwerten sinnvoll dargestellt werden.
6. Fehlende Daten werden durch sinnvolle Leerzustände dargestellt.
7. Alle Aktionen erhalten verständliches Feedback.
8. Statusfarben werden nicht als einziges Unterscheidungsmerkmal verwendet.
9. Persönliche Fotos und Messdaten sind ausschließlich für den autorisierten Benutzer zugänglich.
10. Alle Ansichten müssen auf mobilen Geräten komfortabel bedienbar sein.

## 7. Out of Scope – UI/UX Version 1.0

Folgende Funktionen sind ausdrücklich nicht Bestandteil der ersten Version:

- Light Mode.
- Automatischer Fotovergleich.
- KI-gestützte Fotoanalyse.
- Automatische Körpererkennung.
- Komplexe Animationen.
- Individuell konfigurierbare Dashboards.
- Umfangreiche Personalisierung des Designs.
- Zusätzliche Navigationsbereiche für zukünftige Funktionen.

Diese Funktionen können zu einem späteren Zeitpunkt evaluiert werden.

## 8. Design Decisions Summary

| Bereich | Entscheidung |
|---|---|
| Design | Modern, minimalistisch, datenorientiert |
| Farbschema | Schwarz und Gold |
| Theme | Dark Mode |
| Primärfarbe | Gold `#D8B45A` |
| Navigation | Fünf Hauptbereiche |
| Navigation mobil | Bottom Navigation |
| Navigation Desktop | Sidebar |
| Dashboard-Fokus | KFA |
| KFA-Anzeige | Kreisförmiger Fortschrittsbalken |
| Gewichtsanzeige | Horizontaler Fortschrittsbalken |
| Neue Messung | Dashboard-Button |
| Fotoaufnahme | SVG-Silhouetten-Overlay |
| Foto-Overlay | Standardmäßig aktiv, deaktivierbar |
| Fotovergleich | Nicht in Version 1.0 |
| Responsive Design | Smartphone, Tablet und Desktop |

## 9. Definition of Done

Das UI/UX-Konzept gilt als abgeschlossen, wenn:

- Das visuelle Grunddesign definiert ist.
- Die Farbpalette festgelegt ist.
- Die Navigationsstruktur definiert ist.
- Alle sechs Hauptansichten beschrieben sind.
- Die wichtigsten Interaktionen dokumentiert sind.
- Das Responsive-Verhalten definiert ist.
- Die Fotoaufnahme inklusive Alignment Guide spezifiziert ist.
- Die UX-Richtlinien festgelegt sind.
- Der Funktionsumfang für Version 1.0 abgegrenzt ist.