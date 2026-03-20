# Entwicklungsrichtlinien

**Version 2.0, Entwurf**

## Zweck und Anwendung

Dieses Dokument ist die verbindliche Grundlage für alle Änderungen an unserer Software. Es dient zugleich als Projektbriefing: Es wird jeder Bearbeitung vorangestellt, unabhängig davon, ob ein Mensch die Änderung schreibt oder ein KI Assistent sie unterstützt oder ausführt.

**Ablage und Pflege:** Die maßgebliche Fassung liegt als Markdown im Repository (zum Beispiel unter docs/entwicklungsrichtlinien.md). Änderungen an dieser Richtlinie erfolgen ausschließlich über Merge Request mit Review. PDF Fassungen sind reine Exporte ohne eigene Gültigkeit.

**Aufbau:**

* **Teil A, Änderungsbriefing:** gilt für jede einzelne Änderung und richtet sich an die Person oder das System, das die Änderung erstellt.
* **Teil B, Plattform und Betrieb:** beschreibt die Pflichten des Plattformteams (GitLab, Pipeline, Runner, Backups). Für Autorinnen und Autoren ist dieser Teil informativ.
* **Teil C, Definition of Done:** die Abschlusskriterien und der Abschlussbericht für jede Änderung.
* **Anhänge:** Vorlagen für Commits und Merge Requests, Herkunft des Dokuments.

**Verbindlichkeitsstufen:**

* **MUSS:** verbindlich. Abweichung nur mit ausdrücklicher Freigabe der fachlich verantwortlichen Person, dokumentiert im Merge Request.
* **SOLL:** erwartet. Begründete Abweichung ist zulässig und wird im Merge Request dokumentiert.
* **KANN:** empfohlen. Einsatz nach Abwägung.

**Prüfvermerk:** Jede Regel trägt einen Vermerk, wie ihre Einhaltung geprüft wird: **Pipeline** (automatisch in CI/CD), **System** (durch Plattformeinstellungen erzwungen, etwa geschützte Branches) oder **Review** (durch Menschen im Code Review). Der Vermerk zeigt, wo Verlass automatisiert ist und wo Menschen hinschauen müssen.

---

# Teil A: Änderungsbriefing

## 1 Grundsätze (GR)

* **GR01** (MUSS, Review): Verstehe vor Beginn die fachliche Anforderung, den bestehenden Prozess und die Akzeptanzkriterien. Fehlt eines davon, greift die Stoppregel GR03.
* **GR02** (MUSS, Review): **Vorrangregel.** Bei Konflikten zwischen Regeln dieses Dokuments gelten Verhaltenserhalt (VK01) und minimaler Scope (AS01) vor allen Stil und Strukturprinzipien. Erkannte Verbesserungsmöglichkeiten werden gemeldet, nicht umgesetzt (AS04).
* **GR03** (MUSS, Review): **Stoppregel.** Bei Unklarheit über die Anforderung, bei Regelkonflikten, die GR02 nicht auflöst, oder bei drohender Überschreitung des vereinbarten Scopes wird die Arbeit angehalten und nachgefragt, statt Annahmen zu treffen.
* **GR04** (MUSS, Review): Mache Annahmen, Risiken, offene Fragen und Auswirkungen explizit sichtbar, spätestens im Abschlussbericht (Teil C).
* **GR05** (MUSS, Review): Führe keine großflächigen oder nicht nachvollziehbaren Änderungen durch. Zerlege große Vorhaben in kleine, einzeln prüfbare und einzeln rücknehmbare Schritte.

## 2 Auftrag und Scope (AS)

* **AS01** (MUSS, Review): Ändere nur das, was für die Aufgabe notwendig ist. Vermeide nicht beauftragte Refactorings und Architekturumbauten.
* **AS02** (SOLL, Review): Benenne vor Beginn die voraussichtlich betroffenen Module oder Dateien. Weicht die Umsetzung deutlich davon ab, wird das im Merge Request begründet. Für KI Einsatz gilt die verschärfte Form KI01.
* **AS03** (MUSS, Review): Halte den Umfang so klein, dass die Änderung in einem Review vollständig verstanden werden kann (siehe GV04).
* **AS04** (MUSS, Review): Erkannte, aber nicht beauftragte Verbesserungsmöglichkeiten (Stil, tote Pfade, Benennung, Struktur) werden als Vorschlagsliste im Abschlussbericht gemeldet und nicht nebenbei umgesetzt (siehe auch KI02).

## 3 Verhalten und Kompatibilität (VK)

* **VK01** (MUSS, Review und Pipeline): Erhalte bestehendes Verhalten, öffentliche Schnittstellen, Datenformate und Integrationen, sofern nicht ausdrücklich anders vereinbart. Beobachtbares Verhalten gilt im Zweifel als zugesichert, auch wenn es nirgends spezifiziert ist.
* **VK02** (MUSS, Review): Verhaltensändernde Eingriffe erfordern eine ausdrückliche fachliche Freigabe und werden als solche deklariert (GV02). Die Entscheidung, ob etwas Fehler oder Feature ist, trifft die Fachseite, nicht die Technik.
* **VK03** (MUSS, Review): Berücksichtige Rückwärtskompatibilität bei APIs, Datenbanken, Importen, Exporten und bestehenden Kundenprozessen.
* **VK04** (SOLL, Review): Für das Abkündigen von Schnittstellen gilt ein geregelter Ablauf: Ankündigung mit Frist, Kennzeichnung als veraltet, Übergangsbetrieb, kontrollierte Abschaltung erst nach Nachweis, dass keine Nutzung mehr erfolgt.
* **VK05** (MUSS, Review): Entferne toten, ungenutzten oder irreführenden Code nur nach sicherer Prüfung, dass er tatsächlich ungenutzt ist (Aufrufer, Konfiguration, Reflexion, externe Nutzung).

## 4 Codequalität (CQ)

* **CQ01** (MUSS, Review): Arbeite nach KISS, YAGNI, DRY, Separation of Concerns und dem Prinzip der geringsten Überraschung. Bei Konflikt mit VK01 oder AS01 gilt die Vorrangregel GR02.
* **CQ02** (MUSS, Review): Vermeide Überengineering, zu frühe Abstraktionen, God Classes, God Objects, zusammenhanglose Utility Sammlungen und tiefe Vererbungshierarchien.
* **CQ03** (MUSS, Review): Verwende klare, fachlich aussagekräftige Namen für Klassen, Methoden, Variablen, APIs, Datenbankfelder und Tests.
* **CQ04** (MUSS, Review): Eine Klasse, Komponente oder Methode hat eine klar erkennbare Verantwortung. Halte Einheiten überschaubar und kohäsiv, reduziere Kopplung zwischen Modulen und erhöhe den inneren Zusammenhalt.
* **CQ05** (MUSS, Review): Kapsle Implementierungsdetails. Halte öffentliche Schnittstellen klein, stabil und dokumentiert.
* **CQ06** (MUSS, Review): Wende die SOLID Prinzipien an (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion). Bevorzuge Komposition gegenüber Vererbung.
* **CQ07** (MUSS, Pipeline und Review): Verwende keine Magic Numbers, Magic Strings oder versteckten Seiteneffekte. Nutze benannte Konstanten und mache Effekte explizit.
* **CQ08** (SOLL, Review): Schreibe Kommentare nur für Entscheidungen, Hintergründe und das Warum. Erkläre keinen offensichtlichen Code.
* **CQ09** (MUSS, Review): Verwende eine einheitliche fachliche Sprache in Code, Tests, Dokumentation und Tickets.
* **CQ10** (MUSS, Pipeline): Automatische Formatierung, Linting und statische Codeanalyse laufen für jede Änderung und ihre Befunde sind verbindlich.

## 5 Architektur und Design (AD)

* **AD01** (MUSS, Review): Trenne Fachlogik, Präsentation, Persistenz, Infrastruktur und externe Schnittstellen sauber. Lege Fachlogik nicht in UI Komponenten, Controller, Datenbankabfragen oder technische Adapter.
* **AD02** (MUSS, Review): Berücksichtige die bestehende Architektur des jeweiligen Systems (Schichtenarchitektur, Hexagonal Architecture, Clean Architecture, Modular Monolith oder Microservices) und deren Regeln.
* **AD03** (MUSS, Review): Richte Abhängigkeiten auf den Fachkern aus. Technische Details dürfen die Fachlogik nicht dominieren.
* **AD04** (SOLL, Review): Setze Design Patterns nur bei echtem Nutzen ein, nicht als Selbstzweck. Kandidaten sind unter anderem Factory, Builder, Strategy, Adapter, Facade, Repository, Unit of Work, Dependency Injection, DTO, Specification, Observer und Command.
* **AD05** (SOLL, Review): Modelliere fachliche Konzepte explizit, beispielsweise als Entities, Value Objects, Aggregates, Domain Services, Repositories und Domain Events.

## 6 Robustheit und Korrektheit (RO)

* **RO01** (MUSS, Review und Pipeline): Behandle Fehlerfälle, ungültige Eingaben, leere Werte, Nebenläufigkeit und Randfälle explizit und teste sie.
* **RO02** (MUSS, Review): Validiere Eingaben an Systemgrenzen.
* **RO03** (MUSS, Review): Gestalte kritische Operationen idempotent, wiederholbar und nachvollziehbar.
* **RO04** (MUSS, Review): Behandle Zeit sorgfältig: intern UTC oder eine bewusst gewählte Zeitzone, Zeitzonen und Sommerzeitwechsel explizit berücksichtigen, keine naiven Vergleiche von Datum und Uhrzeit, Zeitquellen für Tests injizierbar machen.
* **RO05** (MUSS, Review): Behandle Geldbeträge und präzise Größen korrekt: Dezimaltypen statt binärer Gleitkommazahlen, definierte Rundungsregeln je fachlichem Kontext, Währung explizit mitführen.
* **RO06** (MUSS, Review): Prüfe bei externen Schnittstellen Timeouts, begrenzte Wiederholungen, Circuit Breaker, Rate Limits und definierte Fehlerbehandlung.
* **RO07** (SOLL, Review): Berücksichtige Performance, Skalierbarkeit, Verfügbarkeit, Datenintegrität und Fehlertoleranz. Für kritische Pfade gelten messbare Leistungsbudgets, die bei Bedarf durch Lasttests nachgewiesen werden.
* **RO08** (SOLL, Review): Berücksichtige bei Benutzeroberflächen Barrierefreiheit nach anerkannten Standards (etwa WCAG) sowie Internationalisierung, sofern das Produkt mehrsprachig ist.

## 7 Daten und Persistenz (DB)

* **DB01** (MUSS, Review): Prüfe Datenbankänderungen besonders sorgfältig. Sie gelten grundsätzlich als risikoreich.
* **DB02** (MUSS, Pipeline und Review): Verwende versionierte, reversible und getestete Migrationen.
* **DB03** (SOLL, Review): Bevorzuge für produktive Änderungen das Muster Expand and Contract: erst erweitern, Daten überführen, den alten Stand erst nach Nachweis der Nichtnutzung zurückbauen.
* **DB04** (MUSS, Review): Lösche oder ändere produktive Datenstrukturen nicht ohne Konzept für Migration, Backup und Rollback.
* **DB05** (MUSS, Review): Kläre bei neuen oder geänderten personenbezogenen Feldern Zweck und Rechtsgrundlage, Aufbewahrungsfristen und Löschkonzept. Beachte Datensparsamkeit.
* **DB06** (MUSS, Review): Verwende ausschließlich synthetische oder nachweislich anonymisierte Testdaten. Echtdaten gehören nicht in Fixtures, Testdatenbanken oder lokale Umgebungen.

## 8 Tests und Qualitätssicherung (TQ)

* **TQ01** (MUSS, Pipeline): Schreibe oder aktualisiere Unit Tests für Fachlogik.
* **TQ02** (SOLL, Pipeline): Ergänze bei Bedarf Integrationstests, API Tests, Contract Tests, End to End Tests und Regressionstests.
* **TQ03** (MUSS, Review): Friere vor verhaltensrelevanten Eingriffen in Bestandscode ohne Testabdeckung zuerst das Istverhalten ein, durch Charakterisierungstests oder Golden Master Vergleiche (siehe auch KI04).
* **TQ04** (MUSS, Pipeline und Review): Halte Tests schnell, reproduzierbar, unabhängig und deterministisch. Beseitige flaky Tests, statt sie zu ignorieren oder stummzuschalten.
* **TQ05** (MUSS, Review): Teste insbesondere kritische Geschäftsregeln, Fehlerfälle, Berechtigungen und Datenmigrationen.
* **TQ06** (SOLL, Pipeline): Behandle Testabdeckung als Hinweis, nicht als alleinigen Qualitätsnachweis. Neue Änderungen senken die Abdeckung nicht.
* **TQ07** (SOLL, Review): Prüfe die Aussagekraft neuer oder generierter Tests, etwa durch Stichproben mit absichtlich eingebauten Fehlern oder durch Mutationstests.

## 9 Sicherheit (SE)

* **SE01** (MUSS, Review): Beachte Security by Design und die OWASP Grundsätze.
* **SE02** (MUSS, Review und Pipeline): Prüfe bei jeder betroffenen Änderung Authentisierung, Autorisierung, Rollen, Rechte, Mandantentrennung und Least Privilege.
* **SE03** (MUSS, Pipeline und Review): Validiere und bereinige externe Eingaben. Verhindere Injection, XSS, CSRF, Path Traversal und unsichere Deserialisierung.
* **SE04** (MUSS, Pipeline): Speichere keine Passwörter, Tokens, Zertifikate oder Secrets im Code, im Repository oder in Konfigurationsdateien. Verwende geschützte Umgebungsvariablen oder einen Secret Manager.
* **SE05** (MUSS, Review und Pipeline): Prüfe neue Abhängigkeiten auf Sicherheitslücken, Wartbarkeit, Lizenz und Notwendigkeit.
* **SE06** (SOLL, Pipeline): Halte bestehende Abhängigkeiten gepflegt: verbindliche Lockfiles, regelmäßige geplante Updates statt Notfallaktionen, priorisierte Sicherheitsupdates.
* **SE07** (KANN, Pipeline): Erzeuge eine Stückliste der Softwarebestandteile (SBOM) und signiere Artefakte, wo Anforderungen an die Lieferkette es rechtfertigen.
* **SE08** (MUSS, Review): Stelle sicher, dass Logs, Fehlermeldungen und Telemetrie keine ungeschützten personenbezogenen Daten, Secrets oder vertraulichen Geschäftsdaten enthalten.

## 10 Dokumentation (DO)

* **DO01** (MUSS, Review): Dokumentiere neue oder geänderte Architekturentscheidungen mit langfristiger Wirkung als ADR.
* **DO02** (MUSS, Review): Aktualisiere README, Installationsanleitung, API Dokumentation, Datenmodell, Betriebsdokumentation und Changelog, wenn die Änderung sie berührt.
* **DO03** (SOLL, Review): Halte Dokumentation im Repository nah am Code, damit sie gemeinsam mit der Änderung versioniert und reviewt wird.

## 11 Versionskontrolle und Review (GV)

* **GV01** (MUSS, System): Arbeite nicht direkt auf geschützten Hauptbranches wie main, master oder release. Verwende Feature Branches und Merge Requests.
* **GV02** (MUSS, Review): Erstelle kleine, logisch zusammenhängende Commits mit klaren Commit Messages. Jeder Commit deklariert, ob er verhaltenserhaltend oder verhaltensändernd ist. Beides wird nicht gemischt, reine Formatierung läuft als eigener Commit (Format siehe Anhang 1).
* **GV03** (MUSS, Review): Beschreibe in jedem Merge Request Ziel, fachlichen Kontext, technische Umsetzung, Risiken, Tests und mögliche Auswirkungen (Vorlage siehe Anhang 2).
* **GV04** (MUSS, Review): Halte Merge Requests klein und reviewbar. Richtwert: in einer Sitzung von unter 30 Minuten vollständig prüfbar. Sonst aufteilen.
* **GV05** (MUSS, Review): Führe Code Reviews durch. Reviewhinweise werden nachvollziehbar beantwortet oder umgesetzt.
* **GV06** (MUSS, System): Beachte CODEOWNERS und notwendige Freigaben für kritische Bereiche.
* **GV07** (MUSS, Pipeline): Stelle sicher, dass main jederzeit baubar und deploybar bleibt.
* **GV08** (MUSS, Review): Verwende semantische Versionierung und nachvollziehbare Releases.

## 12 Auslieferung und Beobachtbarkeit (BB)

* **BB01** (MUSS, Review): Konfiguration gehört nicht in den Code. Verwende Umgebungsvariablen oder zentrale Konfiguration.
* **BB02** (SOLL, Review): Rolle risikoreiche Änderungen hinter Feature Flags oder über gestufte Auslieferung aus (Canary, Blue Green, Rolling). Der Plan steht im Merge Request.
* **BB03** (MUSS, Review): Jedes Feature Flag erhält bei Anlage ein Ablaufdatum oder ein Aufräumticket. Abgelaufene Flags werden entfernt.
* **BB04** (MUSS, Review): Implementiere für neue oder geänderte Komponenten Logging, Metriken, Tracing, Health Checks und Readiness Checks. Stimme Alerting mit dem Betrieb ab.
* **BB05** (MUSS, Review): Liefere zu jeder produktiven Änderung Hinweise für Rollback und Smoke Tests (Teil C).

## 13 Zusätzliche Regeln für Änderungen mit KI Einsatz (KI)

Dieser Abschnitt adressiert typische Fehlmuster von KI Assistenten und Agenten. Er ist bewusst so geschrieben, dass er eigenständig als Arbeitsanweisung in einen Assistenten oder Agenten übernommen werden kann. Einige Regeln bekräftigen deshalb allgemeine Regeln aus Teil A in verschärfter Form. Menschlichen Autorinnen und Autoren stehen sie ebenso gut zu Gesicht.

* **KI01** (MUSS, Review): **Scopevertrag vor Beginn.** Der Assistent benennt vor der ersten Änderung die voraussichtlich zu ändernden Dateien und Bereiche. Für alles darüber hinaus holt er eine Rückfrage ein. Ohne ausdrücklichen Auftrag tabu sind: Secrets und deren Verwaltung, CI/CD Konfiguration, Berechtigungen und Rollen, generierte Dateien, Migrationshistorie sowie Module außerhalb des Auftrags.
* **KI02** (MUSS, Review): **Keine stillen Mitverbesserungen.** Auffälligkeiten wie Stilmängel, tote Pfade oder unglückliche Benennung werden als Vorschlagsliste im Abschlussbericht gemeldet, nicht nebenbei umgesetzt, auch dann nicht, wenn die Verbesserung objektiv sinnvoll wäre (AS04).
* **KI03** (MUSS, Review): **Verhaltensdeklaration.** Jeder Commit wird gemäß GV02 als verhaltenserhaltend oder verhaltensändernd deklariert. Im Zweifel gilt eine Änderung als verhaltensändernd und braucht eine Freigabe (VK02).
* **KI04** (MUSS, Review): **Ungetesteten Bestand zuerst einfrieren.** Vor Eingriffen in Code ohne Testabdeckung erzeugt der Assistent Charakterisierungstests oder Golden Master Vergleiche für das Istverhalten und lässt sie abnehmen, bevor er ändert (TQ03).
* **KI05** (MUSS, Review): **Nichts erfinden.** APIs, Parameter, Konfigurationsschlüssel und Bibliotheksverhalten werden gegen die tatsächliche Codebasis und die Versionsstände im Lockfile verifiziert. Unsicherheit wird ausdrücklich als Unsicherheit gekennzeichnet.
* **KI06** (MUSS, Pipeline und Review): **Tests sind unantastbar.** Tests werden nicht abgeschwächt, gelöscht, übersprungen oder an fehlerhaftes Verhalten angepasst, um ein grünes Ergebnis zu erreichen. Fehlschlagende Tests werden gemeldet.
* **KI07** (MUSS, Review): **Echte statt behaupteter Ergebnisse.** Wo Ausführung möglich ist, werden Linter und Tests tatsächlich ausgeführt und die realen Ausgaben in den Abschlussbericht übernommen. Nicht Ausführbares wird als ungeprüft gekennzeichnet.
* **KI08** (MUSS, Review): **Datenschutz im Kontext.** Keine Echtkundendaten, personenbezogenen Daten oder Secrets werden an externe KI Dienste gegeben, weder im Prompt noch als Datei. Es gelten die freigegebenen Werkzeuge und Datenklassen der Firmenrichtlinie.
* **KI09** (MUSS, Review): **Kennzeichnung.** KI Beteiligung wird gemäß Firmenkonvention im Commit und im Merge Request ausgewiesen (Anhang 1).
* **KI10** (MUSS, Review): **Menschliches Review bleibt Pflicht.** KI gestützte Reviews sind zusätzlich zulässig, ersetzen aber nie die menschliche Freigabe. Für von Agenten erstellte Änderungen gilt erhöhte Reviewsorgfalt, da kein menschliches Vorverständnis existiert.

---

# Teil B: Plattform und Betrieb (PL)

Verantwortlich ist das Plattformteam. Autorinnen, Autoren und Assistenten müssen diese Regeln nicht umsetzen, dürfen sie aber auch nicht umgehen oder verändern (siehe KI01).

* **PL01** (MUSS, System): Development, Test, Staging und Production sind konsequent getrennt.
* **PL02** (MUSS, Pipeline): Build, Tests, Sicherheitsprüfungen, Packaging und Deployment laufen automatisiert über CI/CD.
* **PL03** (MUSS, Pipeline): Die GitLab Pipeline enthält mindestens die Stufen validate, lint, test, build, security scan, package, publish, deploy test, smoke test, deploy staging, approval und deploy production.
* **PL04** (MUSS, Pipeline): In der Pipeline laufen mindestens Linting, Unit Tests, Integrationstests soweit sinnvoll, SAST, Dependency Scanning, Secret Detection und Container Scanning.
* **PL05** (MUSS, Pipeline): Artefakte werden genau einmal gebaut. Dasselbe Artefakt wird durch Test, Staging und Production befördert.
* **PL06** (MUSS, Pipeline): Builds verwenden versionierte Build Images und sind reproduzierbar.
* **PL07** (MUSS, System): Pakete, Artefakte und Container Images liegen versioniert in einer Registry.
* **PL08** (MUSS, System): Geschützte Branches, geschützte Tags und geschützte CI/CD Variablen sind eingerichtet.
* **PL09** (MUSS, System): Runner sind nach Sicherheitszonen und Berechtigungen getrennt. Privilegierte Runner nur, wenn technisch zwingend erforderlich. Produktivdeployments laufen ausschließlich über abgesicherte, geschützte Runner.
* **PL10** (MUSS, System): Anmeldung mit zweitem Faktor (2FA) ist aktiviert. Zugriffsrechte folgen Least Privilege. Access Tokens, Deploy Keys und CI/CD Variablen haben Ablaufdaten und werden regelmäßig geprüft und rotiert.
* **PL11** (MUSS, System): GitLab, Datenbanken, Artefakte, Container Registry und Konfiguration werden automatisiert gesichert. Wiederherstellungen werden regelmäßig getestet, nicht nur Backups.
* **PL12** (MUSS, System): Für jedes produktive Deployment existieren Rollbackplan, Monitoring, Alerting und Smoke Tests. Gestufte Deploymentstrategien (Canary, Blue Green, Rolling) stehen bereit.
* **PL13** (MUSS, System): Betriebsabläufe, Runbooks, Fehlerbehebung, Backup, Recovery und Incident Response sind dokumentiert und werden aktuell gehalten.

---

# Teil C: Definition of Done und Abschlussbericht

Eine Änderung gilt erst als fertig, wenn jede Position bestätigt ist. Die Checkliste ist Teil des Merge Requests.

1. Auftrag erfüllt, Akzeptanzkriterien nachweislich eingehalten (GR01).
2. Scope eingehalten, Abweichungen begründet (AS01, AS02, KI01).
3. Verhalten erhalten oder Änderung ausdrücklich freigegeben und deklariert (VK01, VK02, GV02).
4. Tests grün: neue und bestehende, mit echten Ausführungsnachweisen (TQ01, KI06, KI07).
5. Istverhalten eingefroren, wo ungetesteter Bestand berührt wurde (TQ03, KI04).
6. Pipeline vollständig grün, keine umgangenen Prüfungen (PL03, PL04).
7. Dokumentation aktualisiert, ADR erstellt, wo nötig (DO01, DO02).
8. Migrationen versioniert, reversibel und getestet (DB02, DB04).
9. Keine Secrets, keine Echtdaten, Datenschutz geprüft (SE04, DB06, KI08).
10. Reviews durchgeführt, Freigaben erteilt (GV05, GV06, KI10).
11. Abschlussbericht liegt vor (siehe unten).

**Der Abschlussbericht enthält:**

* geänderte Dateien und Bereiche,
* fachliche Wirkung der Änderung,
* technische Entscheidungen, mit Verweis auf ADRs,
* durchgeführte Tests mit realen Ergebnissen,
* Risiken und offene Punkte,
* Vorschlagsliste nicht umgesetzter Verbesserungen (AS04, KI02),
* Hinweise für Rollback und Smoke Test (BB05),
* Kennzeichnung des KI Anteils (KI09).

---

# Anhang 1: Commitkonvention

```
typ(bereich): kurze Beschreibung im Imperativ

Verhalten: erhaltend | ändernd (Freigabe: Ticket 4711)
Scope: eingehalten | Abweichung, begründet im MR
KI: keine | assistiert | agentisch (Review: Name)
```

Zulässige Typen: feat, fix, refactor, test, docs, chore, perf, build.

Hinweise: Verhaltenserhaltende und verhaltensändernde Anteile nie im selben Commit. Reine Formatierung als eigener Commit vom Typ chore. Der Trailer KI folgt der Firmenkonvention und kann bei Bedarf um das verwendete Werkzeug ergänzt werden.

# Anhang 2: Merge Request Vorlage (Kurzform)

* **Ziel und fachlicher Kontext:** Ticket, Anforderung, Akzeptanzkriterien.
* **Scopevertrag:** geplante gegenüber tatsächlich geänderten Bereichen, Begründung bei Abweichung.
* **Verhaltensdeklaration:** erhaltend oder ändernd, mit Freigabe.
* **Technische Umsetzung:** Kurzbeschreibung, Entscheidungen, ADR Verweise.
* **Tests und Nachweise:** Testarten, reale Ausgaben angehängt.
* **Risiken und Auswirkungen:** inklusive Rollback und Smoke Test.
* **Offene Punkte und Vorschlagsliste.**
* **KI Anteil und Reviewer.**

# Anhang 3: Herkunft und Änderungen gegenüber Version 1

Version 2.0 restrukturiert die flache Regelliste der Version 1, ohne deren Substanz zu verwerfen. Wesentliche Änderungen:

* **Struktur:** Gliederung in Teil A (Änderungsbriefing), Teil B (Plattform und Betrieb) und Teil C (Definition of Done). Regeln tragen Nummern und sind damit in Reviews und Vorlagen referenzierbar.
* **Verbindlichkeit und Prüfung:** Einführung der Stufen MUSS, SOLL, KANN sowie des Prüfvermerks Pipeline, System oder Review.
* **Neue Querschnittsregeln:** Vorrangregel (GR02) und Stoppregel (GR03).
* **Zusammengeführte Dubletten:** Kohäsion und Kopplung (jetzt CQ04), mehrfach genannte automatische Prüfungen (jetzt CQ10 und PL04).
* **Ausgegliedert:** Plattform und Betriebsregeln, die der Autor einer Änderung nicht umsetzen kann, stehen jetzt in Teil B.
* **Neu aufgenommen:** Abkündigungsprozess (VK04), Zeitbehandlung (RO04), Geld und Rundung (RO05), Leistungsbudgets (RO07), Barrierefreiheit und Internationalisierung (RO08), personenbezogene Felder (DB05), Testdaten (DB06), Einfrieren von Istverhalten (TQ03), Abdeckung sinkt nicht (TQ06), Aussagekraft von Tests (TQ07), Pflege bestehender Abhängigkeiten (SE06), SBOM und Signierung (SE07), Lebenszyklus von Feature Flags (BB03), Verhaltensdeklaration im Commit (GV02), der komplette Abschnitt KI sowie Teil C als formale Checkliste.
