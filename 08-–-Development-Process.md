## 1. Ziel

Diese Seite definiert die verbindlichen Arbeitsweisen und Qualitätsstandards für die Entwicklung von Body Progress.

Sie legt fest, wie Änderungen versioniert, Funktionen entwickelt, Tests durchgeführt, Code strukturiert und Entwicklungsaufgaben organisiert werden.

Das Ziel ist eine nachvollziehbare und wartbare Entwicklung, bei der nicht nur eine funktionierende Anwendung entsteht, sondern auch professionelle Entwicklungspraktiken erlernt und angewendet werden.

### Grundprinzipien

- **Eigenständigkeit:** Technische Probleme und Lösungsansätze werden zunächst selbstständig analysiert.
- **Nachvollziehbarkeit:** Änderungen sollen anhand von Commits, Issues und Dokumentation nachvollziehbar sein.
- **Kleine Schritte:** Funktionen werden in überschaubaren Einheiten entwickelt.
- **Qualität:** Lesbarer, getesteter und wartbarer Code hat Vorrang vor schneller Implementierung.
- **Kontinuierliches Lernen:** Neue Erkenntnisse und technische Entscheidungen werden dokumentiert.
- **Einfachheit:** Es werden nur Werkzeuge und Prozesse eingeführt, die einen tatsächlichen Mehrwert bieten.

---

# 2. Git Workflow

## 2.1 Grundstruktur

Git wird zur Versionsverwaltung eingesetzt. GitHub dient als zentrale Plattform für Repository, Issues, Milestones und Projektdokumentation.

Es wird ein vereinfachter Feature-Branch-Workflow verwendet.

| Branch | Zweck |
|---|---|
| `main` | Stabiler, funktionsfähiger Entwicklungsstand |
| `feature/*` | Neue Funktionen |
| `fix/*` | Fehlerbehebungen |
| `refactor/*` | Technische Verbesserungen ohne neue Funktionalität |
| `docs/*` | Dokumentationsänderungen |

Direkte Änderungen an `main` sollen vermieden werden. Neue Arbeiten werden grundsätzlich in separaten Branches durchgeführt.

## 2.2 Branch-Namenskonvention

Branch-Namen werden kurz, eindeutig und in englischer Sprache formuliert.

Beispiele:

- `feature/measurement-management`
- `feature/dashboard`
- `fix/bmi-calculation`
- `refactor/api-client`
- `docs/update-architecture`

Jeder Branch sollte möglichst genau eine zusammenhängende Aufgabe behandeln.

## 2.3 Commit-Konvention

Commits sollen eine kurze und eindeutige Beschreibung der Änderung enthalten.

Es wird das Format **Conventional Commits** verwendet:

`type(scope): description`

| Typ | Verwendung |
|---|---|
| `feat` | Neue Funktion |
| `fix` | Fehlerbehebung |
| `refactor` | Code-Verbesserung ohne Funktionsänderung |
| `test` | Tests hinzufügen oder verändern |
| `docs` | Dokumentation |
| `style` | Formatierung und Code-Stil ohne Logikänderung |
| `chore` | Wartung und Konfiguration |
| `build` | Build-System und Abhängigkeiten |
| `ci` | CI/CD-Konfiguration |

Beispiele:

- `feat(measurements): add measurement creation`
- `fix(dashboard): correct progress calculation`
- `test(bmi): add calculation tests`
- `docs(api): update endpoint documentation`

Commits sollen klein genug sein, um einzelne Änderungen nachvollziehen zu können.

## 2.4 Pull Requests

Auch bei einem Einzelentwicklerprojekt werden Pull Requests verwendet.

Ablauf:

1. Feature-Branch erstellen.
2. Änderungen implementieren.
3. Tests ausführen.
4. Code selbst überprüfen.
5. Pull Request erstellen.
6. Änderungen und Testergebnisse überprüfen.
7. Pull Request nach erfolgreicher Prüfung in `main` integrieren.
8. Branch löschen.

Ein Pull Request benötigt keine zweite Person als Reviewer. Die eigene Code Review dient dazu, Änderungen bewusst zu prüfen, bevor sie in den stabilen Entwicklungsstand übernommen werden.

## 2.5 Regeln für main

- `main` soll jederzeit einen funktionsfähigen Stand enthalten.
- Keine ungetesteten Änderungen integrieren.
- Keine Zugangsdaten oder Secrets committen.
- Keine persönlichen Messdaten oder privaten Fortschrittsfotos committen.
- Fehlerhafte Änderungen nach Möglichkeit durch einen neuen Commit korrigieren, nicht durch unüberlegte Änderungen an der Git-Historie.

---

# 3. Testing

## 3.1 Grundsatz

Tests sind Bestandteil der Entwicklung und werden nicht ausschließlich am Ende eines Milestones durchgeführt.

Jede wichtige Funktion soll entsprechend ihrer Komplexität und Kritikalität getestet werden.

Es wird zwischen automatisierten Tests und manuellen Tests unterschieden.

## 3.2 Testarten

### Unit Tests

Unit Tests überprüfen einzelne Funktionen oder Komponenten isoliert.

Beispiele:

- BMI-Berechnung
- Berechnung des KFA-Fortschritts
- Erkennung erreichter Meilensteine
- Validierung von Messwerten
- Berechnung des Status täglicher Ziele

Ziel ist es, die korrekte Funktionsweise wichtiger Logik unabhängig von der restlichen Anwendung sicherzustellen.

### Integrationstests

Integrationstests überprüfen das Zusammenspiel mehrerer Komponenten.

Beispiele:

- API-Endpunkt mit Datenbank
- Erstellen und Abrufen einer Messung
- Authentifizierung und Zugriffsschutz
- Foto-Upload und Speicherung
- Aktualisierung eines Tagesziels

### Frontend Tests

Frontend Tests überprüfen das Verhalten einzelner Komponenten und Benutzeroberflächen.

Beispiele:

- Formularvalidierung
- Anzeige von Messwerten
- Navigation
- Lade- und Fehlerzustände
- Interaktionen mit Diagrammen

### End-to-End Tests

End-to-End Tests überprüfen vollständige Benutzerabläufe aus Sicht eines Anwenders.

Beispiele:

- Login durchführen
- Neue Messung erstellen
- Messung bearbeiten
- Dashboard aufrufen
- Tagesziele dokumentieren
- Fortschrittsfoto hochladen

## 3.3 Teststrategie

Nicht jede einzelne UI-Komponente benötigt umfangreiche automatisierte Tests.

Der Schwerpunkt liegt auf:

1. Kritischer Geschäftslogik
2. Datenverarbeitung und Berechnungen
3. API-Endpunkten
4. Authentifizierung und Sicherheit
5. Zentralen Benutzerabläufen

Manuelle Tests ergänzen die automatisierten Tests, insbesondere bei Layout, Responsiveness und Bedienbarkeit.

## 3.4 Testregeln

- Neue wichtige Geschäftslogik erhält passende Unit Tests.
- Fehlerbehebungen sollen nach Möglichkeit durch einen Regressionstest abgesichert werden.
- API-Endpunkte werden auf erfolgreiche und fehlerhafte Eingaben geprüft.
- Tests müssen reproduzierbar sein.
- Tests dürfen nicht von zufälligen oder persönlichen Produktivdaten abhängen.
- Vor dem Zusammenführen eines Branches werden die relevanten Tests ausgeführt.
- Vor dem Release müssen alle vorgesehenen Tests erfolgreich sein.

## 3.5 Vorgesehene Werkzeuge

| Bereich | Werkzeug |
|---|---|
| Backend Unit Tests | xUnit |
| Backend Integrationstests | ASP.NET Core Testserver / WebApplicationFactory |
| Frontend Unit Tests | Vitest |
| Frontend Component Tests | React Testing Library |
| End-to-End Tests | Playwright |
| API-Tests während der Entwicklung | Swagger UI |

Die Werkzeuge werden schrittweise eingeführt, sobald sie im jeweiligen Milestone benötigt werden.

---

# 4. Coding Guidelines

## 4.1 Allgemeine Regeln

Der Code soll verständlich, konsistent und wartbar sein.

- Aussagekräftige Namen verwenden.
- Funktionen und Komponenten möglichst auf eine klar definierte Aufgabe beschränken.
- Doppelte Logik vermeiden.
- Komplexe Funktionen in kleinere Einheiten aufteilen.
- Keine unnötig komplizierten Architekturkonzepte einführen.
- Kommentare erklären das Warum, nicht lediglich das Was.
- Tote Codeabschnitte und ungenutzte Abhängigkeiten entfernen.
- Keine Secrets, Passwörter oder persönlichen Daten im Quellcode hinterlegen.

## 4.2 Namenskonventionen

| Element | Konvention | Beispiel |
|---|---|---|
| React Components | PascalCase | `MeasurementForm` |
| TypeScript Variablen | camelCase | `currentWeight` |
| Funktionen | camelCase | `calculateBmi()` |
| Interfaces / Types | PascalCase | `MeasurementDto` |
| Konstanten | camelCase | `targetBodyFat` |
| C# Klassen | PascalCase | `MeasurementService` |
| C# Methoden | PascalCase | `GetMeasurements()` |
| C# Properties | PascalCase | `BodyFat` |
| Private C# Felder | `_camelCase` | `_dbContext` |

## 4.3 Frontend Guidelines

**React und TypeScript**

- Funktionale React-Komponenten verwenden.
- TypeScript konsequent einsetzen.
- `any` möglichst vermeiden.
- Props über klar definierte Typen beschreiben.
- Wiederverwendbare Komponenten entwickeln.
- Komponenten nicht unnötig groß werden lassen.
- Geschäftslogik möglichst von der Darstellung trennen.
- API-Kommunikation zentral organisieren.
- Lade-, Fehler- und Leerzustände berücksichtigen.
- React Hooks entsprechend ihren Regeln verwenden.

**Projektstruktur**

Die Struktur soll sich primär an den Funktionen der Anwendung orientieren.

Beispielhafte Feature-Bereiche:

- Dashboard
- Measurements
- Statistics
- DailyGoals
- Milestones
- Photos
- Profile

Gemeinsam verwendete UI-Komponenten und technische Hilfsfunktionen werden zentral organisiert.

## 4.4 Backend Guidelines

**ASP.NET Core und C#**

- Asynchrone Datenbankzugriffe verwenden.
- DTOs für die Kommunikation mit dem Frontend einsetzen.
- Eingaben serverseitig validieren.
- HTTP-Statuscodes korrekt verwenden.
- Fehler einheitlich über ProblemDetails zurückgeben.
- Geschäftslogik nicht unnötig in Controller schreiben.
- Dependency Injection für Abhängigkeiten verwenden.
- Entity Framework Core für Datenbankzugriffe einsetzen.
- Datenbankzugriffe möglichst effizient gestalten.
- Sicherheitsprüfungen serverseitig durchführen.

**Architektur**

Die Backend-Struktur soll übersichtlich und nicht unnötig komplex sein.

Controller, DTOs, Entities, DbContext und Services werden nach ihrer jeweiligen Verantwortung getrennt.

Services werden dort eingesetzt, wo Geschäftslogik oder wiederverwendbare Abläufe dies sinnvoll machen.

Repository Pattern, CQRS und Microservices sind für Version 1.0 nicht vorgesehen.

## 4.5 Formatierung und Codequalität

- Einheitliche Formatierung verwenden.
- Automatische Formatierung und Linting einsetzen, wo sinnvoll.
- TypeScript Strict Mode aktivieren.
- Compiler-Warnungen ernst nehmen.
- Backend- und Frontend-Code regelmäßig auf unnötige Komplexität überprüfen.
- Abhängigkeiten bewusst auswählen und aktuell halten.

---

# 5. Organisation und Aufgabenverwaltung

## 5.1 GitHub Issues

Jede konkrete Entwicklungsaufgabe wird als GitHub Issue dokumentiert.

Ein Issue sollte folgende Informationen enthalten:

- **Title:** Eindeutiger Aufgabentitel
- **Description:** Was soll umgesetzt werden?
- **Context:** Warum ist die Aufgabe notwendig?
- **Acceptance Criteria:** Wann ist die Aufgabe erfüllt?
- **Milestone:** Zu welchem Milestone gehört sie?
- **Labels:** Welche Art von Aufgabe liegt vor?

Issues sollen klein und konkret genug sein, um eigenständig bearbeitet und abgeschlossen werden zu können.

## 5.2 Labels

Folgende Labels werden verwendet:

| Label | Bedeutung |
|---|---|
| `frontend` | Frontend-Aufgabe |
| `backend` | Backend-Aufgabe |
| `database` | Datenbank-Aufgabe |
| `testing` | Testaufgabe |
| `documentation` | Dokumentation |
| `bug` | Fehler |
| `enhancement` | Verbesserung oder Erweiterung |
| `refactoring` | Technische Überarbeitung |
| `research` | Recherche oder technische Klärung |

## 5.3 Milestones

Milestones bilden die größeren Entwicklungsabschnitte ab.

Jeder Milestone enthält mehrere zusammengehörige Issues.

Ein Milestone gilt erst dann als abgeschlossen, wenn:

- Alle zugehörigen Issues abgeschlossen sind.
- Die Definition of Done erfüllt ist.
- Die Funktionalität überprüft wurde.
- Notwendige Dokumentationen aktualisiert wurden.

## 5.4 Priorisierung

Aufgaben werden nach ihrer Bedeutung für den Projektfortschritt priorisiert.

| Priorität | Bedeutung |
|---|---|
| `P1 – Critical` | Blockiert die Entwicklung oder betrifft kritische Sicherheit |
| `P2 – High` | Wichtig für den aktuellen Milestone |
| `P3 – Medium` | Sinnvolle Aufgabe, aber nicht unmittelbar erforderlich |
| `P4 – Low` | Optionale Verbesserung |

Die Priorisierung soll verhindern, dass optionale Verbesserungen wichtige Kernfunktionen verdrängen.

## 5.5 Arbeitsablauf

Für jede Aufgabe gilt folgender Ablauf:

1. Issue lesen und Ziel verstehen.
2. Voraussetzungen und offene Fragen klären.
3. Benötigte technische Konzepte recherchieren.
4. Lösungsansatz eigenständig erarbeiten.
5. Feature-Branch erstellen.
6. Implementierung durchführen.
7. Tests ausführen.
8. Änderungen selbst überprüfen.
9. Pull Request erstellen und integrieren.
10. Issue schließen.

---

# 6. Dokumentation und technische Entscheidungen

## 6.1 Wiki

Das GitHub Wiki ist die zentrale Dokumentationsplattform des Projekts.

Dort werden folgende Informationen gepflegt:

- Anforderungen
- Architektur
- Datenmodell
- API-Referenz
- Roadmap
- Entwicklungsprozess
- Technische Grundlagen und Glossar
- Wichtige Entscheidungen
- Erkenntnisse und bekannte Einschränkungen

Die Dokumentation soll während der Entwicklung aktuell gehalten werden.

## 6.2 Decision Log

Wichtige technische Entscheidungen werden dokumentiert.

Eine Entscheidung sollte enthalten:

- Datum
- Fragestellung
- Gewählte Lösung
- Begründung
- Alternativen
- Mögliche Konsequenzen

Nicht jede kleine Implementierungsentscheidung muss dokumentiert werden. Relevant sind insbesondere Entscheidungen, die Architektur, Datenmodell, Sicherheit oder zukünftige Erweiterbarkeit beeinflussen.

## 6.3 Knowledge Base

Neue technische Erkenntnisse werden in der Knowledge Base gesammelt.

Dazu gehören beispielsweise:

- Erklärungen wichtiger Konzepte
- Probleme und deren Lösungen
- Nützliche Dokumentationsquellen
- Technische Besonderheiten
- Eigene Erkenntnisse aus der Implementierung

Die Knowledge Base soll langfristig als persönliches Nachschlagewerk für die erlernten Technologien dienen.

---

# 7. Definition of Done

Eine Aufgabe gilt erst dann als abgeschlossen, wenn alle zutreffenden Kriterien erfüllt sind:

- Die geforderte Funktionalität ist implementiert.
- Der Code ist verständlich und entspricht den Coding Guidelines.
- Relevante Tests wurden durchgeführt.
- Bestehende Funktionen wurden auf Regressionen überprüft.
- Fehler und Ladezustände werden angemessen behandelt.
- Änderungen wurden selbst überprüft.
- Notwendige Dokumentation wurde aktualisiert.
- Der Code wurde erfolgreich in `main` integriert.
- Das zugehörige Issue wurde geschlossen.

Nicht jedes Kriterium ist bei jeder Dokumentations- oder Konfigurationsaufgabe relevant. Die Kriterien werden entsprechend dem Aufgabentyp angewendet.

---

# 8. Persönlicher Entwicklungsprozess

Body Progress ist gleichzeitig ein praktisches Lernprojekt.

Die eigenständige Entwicklung ist deshalb ein bewusstes Projektziel.

Bei technischen Problemen gilt folgende Reihenfolge:

1. Problem selbst analysieren und reproduzieren.
2. Fehlermeldungen und Logs untersuchen.
3. Offizielle Dokumentation und geeignete Quellen recherchieren.
4. Einen eigenen Lösungsansatz entwickeln.
5. Erst danach externe Unterstützung zur Überprüfung oder Erklärung nutzen.

Unterstützung soll primär dazu dienen, Zusammenhänge zu verstehen und eigene Lösungsansätze zu verbessern.

Die eigenständige Problemlösung ist ein wichtiger Teil des Lernprozesses. Es geht nicht darum, jede Herausforderung möglichst schnell zu umgehen, sondern langfristig selbstständig professionelle Software entwickeln zu können.