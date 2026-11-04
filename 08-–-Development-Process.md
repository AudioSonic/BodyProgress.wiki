# 08 – Development Process

## 1. Ziel und Grundprinzipien

Diese Seite definiert die verbindlichen Arbeitsweisen und Qualitätsstandards für die Entwicklung von Body Progress.

Ziel ist eine nachvollziehbare, wartbare Entwicklung, bei der gleichzeitig professionelle Entwicklungspraktiken erlernt und angewendet werden.

**Grundprinzipien:**
- **Eigenständigkeit:** Probleme zunächst selbstständig analysieren und Lösungsansätze entwickeln.
- **Nachvollziehbarkeit:** Änderungen über Commits, Issues und Dokumentation festhalten.
- **Kleine Schritte:** Aufgaben überschaubar gestalten.
- **Qualität:** Lesbarer, getesteter und wartbarer Code hat Vorrang.
- **Kontinuierliches Lernen:** Erkenntnisse und wichtige Entscheidungen dokumentieren.
- **Einfachheit:** Nur Werkzeuge und Prozesse einsetzen, die einen tatsächlichen Mehrwert bieten.

## 2. Git Workflow

Es wird ein vereinfachter Feature-Branch-Workflow verwendet.

| Branch | Zweck |
|---|---|
| `main` | Stabiler Entwicklungsstand |
| `feature/*` | Neue Funktionen |
| `fix/*` | Fehlerbehebungen |
| `refactor/*` | Technische Verbesserungen |
| `docs/*` | Dokumentationsänderungen |

Neue Arbeiten werden grundsätzlich in separaten Branches durchgeführt. Direkte Änderungen an `main` sollen vermieden werden.

**Branch-Namen:** Kurz, eindeutig und englisch, z. B. `feature/dashboard` oder `fix/bmi-calculation`.

**Commits:** Es gilt Conventional Commits im Format `type(scope): description`.

| Typ | Verwendung |
|---|---|
| `feat` | Neue Funktion |
| `fix` | Fehlerbehebung |
| `refactor` | Code-Verbesserung |
| `test` | Tests |
| `docs` | Dokumentation |
| `style` | Formatierung |
| `chore` | Wartung und Konfiguration |
| `build` | Build-System und Abhängigkeiten |
| `ci` | CI/CD |

**Pull Requests:** Auch im Einzelentwicklerprojekt werden Pull Requests verwendet. Nach Implementierung und Tests erfolgt eine eigene Code Review. Anschließend wird der Pull Request in `main` integriert und der Branch gelöscht.

**Regeln für `main`:**
- Jederzeit möglichst funktionsfähig halten.
- Keine ungetesteten Änderungen integrieren.
- Keine Zugangsdaten, Secrets, persönlichen Messdaten oder privaten Fotos committen.

## 3. Testing

Tests sind Bestandteil der Entwicklung und werden kontinuierlich durchgeführt, nicht erst vor dem Release.

**Testarten:**

| Testart | Zweck und Beispiele |
|---|---|
| Unit Tests | Einzelne Funktionen und Geschäftslogik, z. B. BMI- und Fortschrittsberechnung |
| Integrationstests | Zusammenspiel von API, Datenbank, Authentifizierung und Dateispeicherung |
| Frontend Tests | Komponenten, Formulare, Navigation und UI-Zustände |
| End-to-End Tests | Vollständige Benutzerabläufe wie Login, Messung erstellen oder Foto hochladen |

Der Schwerpunkt liegt auf kritischer Geschäftslogik, Datenverarbeitung, API-Endpunkten, Sicherheit und zentralen Benutzerabläufen. Manuelle Tests ergänzen die automatisierten Tests, insbesondere bei Layout, Responsiveness und Bedienbarkeit.

**Testregeln:**
- Neue wichtige Geschäftslogik erhält passende Tests.
- Fehlerbehebungen sollen nach Möglichkeit durch Regressionstests abgesichert werden.
- API-Endpunkte werden mit gültigen und ungültigen Eingaben geprüft.
- Tests müssen reproduzierbar sein und dürfen nicht von Produktivdaten abhängen.
- Relevante Tests werden vor jedem Pull Request ausgeführt.
- Vor dem Release müssen alle vorgesehenen Tests erfolgreich sein.

**Vorgesehene Werkzeuge:**
- Backend: xUnit und WebApplicationFactory
- Frontend: Vitest und React Testing Library
- End-to-End: Playwright
- API-Tests: Swagger UI

Die Werkzeuge werden schrittweise eingeführt, sobald sie benötigt werden.

## 4. Coding Guidelines

### Allgemeine Regeln
- Aussagekräftige Namen und klar abgegrenzte Funktionen verwenden.
- Doppelte Logik und unnötige Komplexität vermeiden.
- Komponenten und Funktionen überschaubar halten.
- Kommentare erklären das Warum.
- Ungenutzten Code und Abhängigkeiten entfernen.
- Keine Secrets oder persönlichen Daten im Quellcode hinterlegen.

### Namenskonventionen

| Element | Konvention |
|---|---|
| React Components | PascalCase |
| TypeScript Variablen und Funktionen | camelCase |
| TypeScript Types und Interfaces | PascalCase |
| C# Klassen, Methoden und Properties | PascalCase |
| Private C# Felder | `_camelCase` |

### Frontend – React und TypeScript
- Funktionale Komponenten und TypeScript verwenden.
- `any` möglichst vermeiden und Props typisieren.
- Wiederverwendbare Komponenten entwickeln.
- Geschäftslogik und Darstellung sinnvoll trennen.
- API-Kommunikation zentral organisieren.
- Lade-, Fehler- und Leerzustände berücksichtigen.
- React Hooks regelkonform einsetzen.
- Die Projektstruktur primär nach Funktionsbereichen organisieren.

### Backend – ASP.NET Core und C#
- Datenbankzugriffe asynchron durchführen.
- DTOs für die API-Kommunikation verwenden.
- Eingaben serverseitig validieren.
- HTTP-Statuscodes und ProblemDetails korrekt einsetzen.
- Geschäftslogik nicht unnötig in Controllern unterbringen.
- Dependency Injection und Entity Framework Core verwenden.
- Datenbankzugriffe effizient gestalten.
- Sicherheitsprüfungen serverseitig durchführen.

Controller, DTOs, Entities, DbContext und Services werden nach Verantwortung getrennt. Services kommen dort zum Einsatz, wo sie tatsächlich sinnvoll sind.

Repository Pattern, CQRS und Microservices sind für Version 1.0 nicht vorgesehen.

### Codequalität
- Einheitliche Formatierung und sinnvolles Linting einsetzen.
- TypeScript Strict Mode aktivieren.
- Compiler-Warnungen beachten.
- Komplexität regelmäßig überprüfen.
- Abhängigkeiten bewusst auswählen und aktuell halten.

## 5. Organisation und Aufgabenverwaltung

### GitHub Issues

Jede konkrete Entwicklungsaufgabe wird als GitHub Issue dokumentiert.

Ein Issue enthält:
- **Title:** Eindeutiger Aufgabentitel
- **Description:** Was soll umgesetzt werden?
- **Context:** Warum ist die Aufgabe notwendig?
- **Acceptance Criteria:** Wann ist sie erfüllt?
- **Milestone:** Zugehöriger Entwicklungsabschnitt
- **Labels:** Art der Aufgabe

Issues sollen klein und konkret genug sein, um eigenständig bearbeitet und abgeschlossen werden zu können.

### Labels

Vorgesehene Labels:

`frontend`, `backend`, `database`, `testing`, `documentation`, `bug`, `enhancement`, `refactoring`, `research`.

### Milestones

Milestones bilden größere Entwicklungsabschnitte ab und enthalten mehrere zusammengehörige Issues.

Ein Milestone gilt als abgeschlossen, wenn:
- Alle zugehörigen Issues abgeschlossen sind.
- Die Definition of Done erfüllt ist.
- Die Funktionalität überprüft wurde.
- Die notwendige Dokumentation aktualisiert wurde.

### Priorisierung

| Priorität | Bedeutung |
|---|---|
| P1 – Critical | Blockiert die Entwicklung oder betrifft kritische Sicherheit |
| P2 – High | Wichtig für den aktuellen Milestone |
| P3 – Medium | Sinnvoll, aber nicht unmittelbar erforderlich |
| P4 – Low | Optionale Verbesserung |

### Arbeitsablauf

1. Issue lesen und Ziel verstehen.
2. Voraussetzungen und offene Fragen klären.
3. Technische Konzepte recherchieren.
4. Eigenen Lösungsansatz erarbeiten.
5. Feature-Branch erstellen.
6. Implementierung durchführen.
7. Tests ausführen.
8. Änderungen selbst überprüfen.
9. Pull Request erstellen und integrieren.
10. Issue schließen.

## 6. Dokumentation und technische Entscheidungen

Das GitHub Wiki ist die zentrale Dokumentationsplattform. Es enthält Anforderungen, Architektur, Datenmodell, API-Referenz, Roadmap, Entwicklungsprozess, Glossar und wichtige Erkenntnisse.

**Decision Log:** Wichtige technische Entscheidungen werden mit Datum, Fragestellung, gewählter Lösung, Begründung, Alternativen und möglichen Konsequenzen dokumentiert.

**Knowledge Base:** Technische Erkenntnisse, Konzepte, Problemlösungen, hilfreiche Quellen und eigene Erfahrungen werden gesammelt.

Die Dokumentation wird während der Entwicklung aktuell gehalten.

## 7. Definition of Done

Eine Aufgabe gilt als abgeschlossen, wenn alle zutreffenden Kriterien erfüllt sind:

- Funktionalität ist implementiert.
- Code entspricht den Coding Guidelines.
- Relevante Tests wurden durchgeführt.
- Bestehende Funktionen wurden auf Regressionen überprüft.
- Fehler- und Ladezustände werden angemessen behandelt.
- Änderungen wurden selbst überprüft.
- Notwendige Dokumentation wurde aktualisiert.
- Code wurde in `main` integriert.
- Zugehöriges Issue wurde geschlossen.

Die Kriterien werden passend zum jeweiligen Aufgabentyp angewendet.

## 8. Persönlicher Entwicklungsprozess

Body Progress ist gleichzeitig ein praktisches Lernprojekt. Die eigenständige Entwicklung ist deshalb ein bewusstes Projektziel.

Bei technischen Problemen gilt folgende Reihenfolge:

1. Problem selbst analysieren und reproduzieren.
2. Fehlermeldungen und Logs untersuchen.
3. Offizielle Dokumentation und geeignete Quellen recherchieren.
4. Einen eigenen Lösungsansatz entwickeln.
5. Erst danach externe Unterstützung zur Überprüfung oder Erklärung nutzen.

Unterstützung soll primär dazu dienen, Zusammenhänge zu verstehen und eigene Lösungsansätze zu verbessern.

Ziel ist es, langfristig selbstständig professionelle Software entwickeln zu können.