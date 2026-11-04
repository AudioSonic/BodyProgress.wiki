# 02 – UI/UX Design

## 1. Design Philosophy

Body Progress verfolgt einen minimalistischen, modernen und datenorientierten Designansatz. Die Anwendung soll eine hochwertige, sportliche Ästhetik vermitteln, ohne überladen zu wirken.

**Grundprinzipien:**
- **Mobile First:** Smartphones sind die primäre Zielplattform.
- **Simplicity:** Wenige, klar strukturierte Informationsbereiche.
- **Consistency:** Einheitliche Gestaltung und Bedienung.
- **Accessibility:** Gute Lesbarkeit, Kontraste und ausreichend große Touchflächen.
- **Data Visualization:** Fortschritte und Statistiken verständlich darstellen.
- **User Feedback:** Aktionen und Änderungen erhalten Rückmeldungen.
- **Efficiency:** Häufig verwendete Funktionen sind schnell erreichbar.

## 2. Visual Design

### 2.1 Color Scheme

Body Progress verwendet ausschließlich ein dunkles Farbschema mit Schwarz und Gold als Hauptfarben. Gold dient als Akzent für Fortschritt, wichtige Aktionen und Hervorhebungen.

Ein Light Mode ist für Version 1.0 nicht vorgesehen.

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

Statusfarben werden ergänzend zur Gold-Akzentfarbe verwendet.

### 2.2 Typography und Components

- Schriftart: Inter oder system-ui.
- Klare Hierarchie zwischen Überschriften, Kennzahlen und Beschreibungen.
- Große Darstellung wichtiger Messwerte.
- Abgerundete Karten und dezente Rahmen.
- Einheitliche Abstände, Buttons, Eingabefelder und Icons.
- Wiederverwendbare Komponenten und konsistente Diagramme.

## 3. Application Navigation

Die Anwendung besitzt fünf Hauptbereiche:

| Bereich | Funktion |
|---|---|
| Dashboard | Aktuelle Werte und tägliche Ziele |
| Verlauf | Diagramme und Messhistorie |
| Milestones | Gewichtsmilestones |
| Fotos | Fortschrittsdokumentation |
| Übersicht | 365-Tage-Kalender |

**Navigation:**
- Smartphone: Bottom Navigation mit fünf Einträgen.
- Desktop: Vertikale Sidebar mit gleicher Navigationsstruktur.
- Die Funktion „Neue Messung“ erhält keinen eigenen Navigationseintrag. Sie wird über einen prominenten Button im Dashboard aufgerufen.

## 4. Main Views

### 4.1 Dashboard

![Dashboard](https://github.com/user-attachments/assets/c54281ae-9dd3-4857-94c1-8491f6230329)

Das Dashboard ist die zentrale Startseite. Der Körperfettanteil (KFA) besitzt die höchste visuelle Priorität, da er unmittelbar mit dem Challenge-Ziel verbunden ist.

**Inhalte:**
1. Aktueller KFA mit kreisförmiger Fortschrittsanzeige.
2. Aktuelles Gewicht mit horizontalem Fortschrittsbalken.
3. BMI und ergänzende Kennzahlen.
4. Tägliche Ziele.
5. Button „Neue Messung“.
6. Nächster Gewichtsmilestone.
7. Letzte Messung.

**KFA Progress Indicator**

Der Kreis zeigt den Fortschritt zwischen Start-KFA und Ziel-KFA.

Beispiel bei 36 % Start-KFA und 20 % Ziel-KFA:
- 36 % = 0 % Fortschritt.
- 28 % = 50 % Fortschritt.
- 20 % = 100 % Fortschritt.

Der aktuelle KFA wird zusätzlich numerisch angezeigt. Das tatsächliche Challenge-Ziel gilt erst bei einem KFA von unter 20 % als erreicht.

**Weight Progress Indicator**

Das Gewicht wird ergänzend über einen kleineren horizontalen Fortschrittsbalken zwischen Startgewicht und Zielgewicht dargestellt.

**Daily Goals**

Drei unabhängig voneinander erfassbare Tagesziele:
- Kraftsport
- Ernährung (Kalorienziel erreicht)
- Cardio

Die Erfassung soll mit möglichst wenigen Interaktionen möglich sein.

### 4.2 Progress & Statistics

![Progress & Statistics](https://github.com/user-attachments/assets/de3ead65-170f-40b3-8047-bd0c2af9c027)

Die Verlaufsansicht visualisiert die Entwicklung aller erfassten Körperwerte.

**Verfügbare Messwerte:**
1. Gewicht
2. Körperfettanteil
3. BMI
4. Bauchumfang
5. Brustumfang
6. Bizepsumfang
7. Hüftumfang
8. Oberschenkelumfang

**Diagramm-Funktionen:**
- Messwert auswählen.
- Zeitraum auswählen.
- Darstellung als Liniendiagramm.
- Datum und Wert durch Antippen eines Messpunkts anzeigen.
- Zugrunde liegende Messhistorie einsehen.

**Zeiträume:**
- 1 Monat
- 3 Monate
- 6 Monate
- 1 Jahr
- Alle Messungen

### 4.3 Milestones

![Milestones](https://github.com/user-attachments/assets/2c2bf242-5395-4e2f-8616-ba988dc81981)

Die Milestone-Ansicht stellt die vordefinierten Gewichtsetappen als vertikale Timeline dar.

Jeder Eintrag enthält:
- Zielgewicht
- Bezeichnung und Beschreibung
- Ungefähres Erreichungsdatum
- Status

Erreichte Milestones werden grün gekennzeichnet. Der nächste Milestone wird hervorgehoben, zukünftige bleiben neutral.

Ein Milestone gilt als erreicht, wenn das Zielgewicht bei drei beliebigen Messungen erreicht oder unterschritten wurde. Der Abschluss bleibt dauerhaft bestehen.

### 4.4 Progress Photos

![Progress Photos](https://github.com/user-attachments/assets/6e9633de-7f47-4726-bafa-9550599e575d)

Die Fotoansicht dokumentiert körperliche Veränderungen über den gesamten Challenge-Zeitraum.

**Foto-Kategorien:**

| Kategorie | Perspektive |
|---|---|
| Face Front | Gesicht frontal |
| Face Side | Gesicht seitlich |
| Body Front | Ganzkörper frontal |
| Body Side | Ganzkörper seitlich |

Pro Messung können maximal vier Fotos gespeichert werden. Alle Fotos sind optional.

**Gallery Layout:**
- Gruppierung nach Messdatum.
- Anzeige von Datum, Gewicht und KFA.
- Sortierung nach Perspektive.
- Einzelne Fotos können vergrößert betrachtet werden.

Ein automatischer Vergleich verschiedener Messzeitpunkte ist nicht Bestandteil von Version 1.0.

**Photo Alignment Guide**

Bei der Aufnahme wird eine transparente Silhouette als Orientierungshilfe über das Kamerabild gelegt.

- Eigene SVG-Vorlage für jede der vier Perspektiven.
- Standardmäßig aktiviert.
- Manuell deaktivierbar.
- Transparenz einstellbar.
- Orientierungslinien zur Positionierung.
- Overlay wird nicht in das gespeicherte Foto eingebrannt.

Es findet keine KI-gestützte Analyse oder automatische Bilderkennung statt.

### 4.5 New Measurement

![New Measurement](https://github.com/user-attachments/assets/a36f7b71-8e8b-452e-be1d-136febed0aa1)

Das Messformular wird über den Button „Neue Messung“ im Dashboard geöffnet.

**Formularinhalte:**

1. **Datum**
   - Messdatum.

2. **Körperwerte**
   - Gewicht.
   - Körperfettanteil.
   - BMI (automatisch berechnet).

3. **Körperumfänge**
   - Bauch.
   - Brust.
   - Bizeps.
   - Hüfte.
   - Oberschenkel.

4. **Fortschrittsfotos**
   - Gesicht frontal.
   - Gesicht seitlich.
   - Ganzkörper frontal.
   - Ganzkörper seitlich.

**Formularverhalten:**
- BMI wird anhand der hinterlegten Körpergröße berechnet.
- Pflichtfelder und optionale Felder sind klar erkennbar.
- Eingaben werden vor dem Speichern validiert.
- Erfolgreiches Speichern und Fehler werden verständlich kommuniziert.

### 4.6 Year Overview

![Year Overview](https://github.com/user-attachments/assets/d4c57620-8eef-4506-a4ab-7b5815aa12f5)

Die Jahresübersicht stellt die täglichen Ziele über den gesamten Challenge-Zeitraum dar.

**Layout:**
- 365 Tageskästchen.
- Chronologische Anordnung.
- Gruppierung nach Monaten.
- Jeder Tag erhält eine Statusfarbe.

**Statusfarben:**

| Farbe | Bedeutung |
|---|---|
| Grün | Alle drei Ziele erreicht |
| Gelb | Ein oder zwei Ziele erreicht |
| Rot | Kein Ziel erreicht, sofern ein Eintrag existiert |
| Neutral | Vergangener Tag ohne Eintrag |
| Grau | Tag liegt in der Zukunft |

Beim Antippen eines vergangenen Tages werden die zugehörigen Tagesziele angezeigt.

Der Zeitraum reicht vom 01.11.2026 bis zum 31.10.2027.

## 5. Responsive Design

Die Anwendung wird für drei Bildschirmkategorien optimiert.

**Smartphone**
- Bottom Navigation.
- Einspaltiges Layout.
- Große Bedienelemente.
- Optimierte Formulare und Diagramme.

**Tablet**
- Flexible Kartenanordnung.
- Optional zweispaltiges Layout.
- Größere Diagramme und angepasste Navigation.

**Desktop**
- Vertikale Sidebar.
- Mehrspaltiges Dashboard.
- Größere Diagramme.
- Optimierte Darstellung von Messhistorie und Statistiken.

Die Funktionalität bleibt auf allen Geräten identisch.

## 6. UX Guidelines

1. Häufig verwendete Aktionen müssen schnell erreichbar sein.
2. Das Dashboard priorisiert den KFA.
3. Tagesziele müssen unkompliziert erfassbar sein.
4. Neue Messungen sollen schnell eingetragen werden können.
5. Diagramme müssen auch bei wenigen Messwerten sinnvoll funktionieren.
6. Fehlende Daten werden durch sinnvolle Leerzustände dargestellt.
7. Alle Aktionen erhalten verständliches Feedback.
8. Statusfarben sind nicht das einzige Unterscheidungsmerkmal.
9. Persönliche Fotos und Messdaten sind ausschließlich für den autorisierten Benutzer zugänglich.
10. Alle Ansichten müssen mobil komfortabel bedienbar sein.

## 7. Out of Scope – UI/UX Version 1.0

Nicht Bestandteil der ersten Version sind:
- Light Mode.
- Automatischer Fotovergleich.
- KI-gestützte Fotoanalyse.
- Automatische Körpererkennung.
- Komplexe Animationen.
- Individuell konfigurierbare Dashboards.
- Umfangreiche Designpersonalisierung.
- Zusätzliche Navigationsbereiche für zukünftige Funktionen.

## 8. Definition of Done

Das UI/UX-Konzept gilt als abgeschlossen, wenn:
- Das visuelle Grunddesign und die Farbpalette definiert sind.
- Die Navigationsstruktur festgelegt ist.
- Alle sechs Hauptansichten beschrieben und mit Referenzbildern dokumentiert sind.
- Die wichtigsten Interaktionen dokumentiert sind.
- Das Responsive-Verhalten definiert ist.
- Die Fotoaufnahme inklusive Alignment Guide spezifiziert ist.
- UX-Richtlinien und der Funktionsumfang für Version 1.0 festgelegt sind.