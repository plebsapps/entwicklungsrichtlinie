# Entwicklungsrichtlinien

**Version 3.4**

## Zweck

Dieses Dokument steuert jede Änderung an unserer Software. Es wird jeder Aufgabe als Briefing vorangestellt, für Menschen und für KI-Systeme gleichermaßen. Im Entwicklungsprozess ist es Aufgabe der KI, jederzeit alle Regeln im Blick zu behalten und ausdrücklich darauf hinzuweisen, wenn eine menschliche Entscheidung nötig ist. Über Ausnahmen entscheidet immer die verantwortliche Person, nie die KI.

**Aufbau:**

- **Teil A, Änderungsbriefing:** gilt für jede einzelne Änderung, egal ob Mensch oder KI sie erstellt.
- **Teil B, Plattform und Betrieb:** Pflichten des Plattformteams. Für Autoren nur informativ.
- **Teil C, Definition of Done:** Abschlusskriterien und Abschlussbericht.
- **Anhänge:** Vorlagen, Prüfübersicht, Herkunft.

## So liest du die Regeln

Jede Regel trägt genau eine Kennzeichnung. Sie sagt dir, was du tun musst:

- **PFLICHT:** befolgen. Abweichen darfst du nur mit ausdrücklicher Freigabe der verantwortlichen Person, dokumentiert im Merge Request.
- **STOPP:** hier nicht selbst entscheiden. Arbeit unterbrechen, verantwortliche Person fragen, erst nach Klärung oder Freigabe weitermachen. Nicht raten, nichts annehmen.
- **EMPFEHLUNG:** im Regelfall befolgen. Abweichen ist erlaubt und wird kurz im Merge Request begründet.

Wie eine Regel geprüft wird (automatisch durch die Pipeline, erzwungen durch die Plattform oder durch Menschen im Review), steht nicht mehr an jeder Regel, sondern gesammelt in Anhang 3. Für dich als Autor gilt: Rechne bei jeder Regel mit menschlichem Review.

## Pflege dieses Dokuments

- Dieses Dokument ist die einzige verbindliche Quelle und liegt versioniert im Repository. Kopien in Wikis, Chats oder Präsentationen sind Zitate, keine Quellen.
- Änderungen erfolgen nur per Merge Request mit Review.
- Das Dokument trägt eine Versionsnummer nach semantischer Versionierung; jede Änderung wird in Anhang 4 dokumentiert.
- Regelnummern werden nie wiedervergeben.
- Mindestens einmal im Jahr wird das Dokument planmäßig überprüft.

# Teil A: Änderungsbriefing

## 1 Grundsätze (GR)

- **GR01** (PFLICHT): Verstehe vor Beginn drei Dinge: die fachliche Anforderung, den bestehenden Prozess und die Akzeptanzkriterien. Fehlt eines davon, greift GR03.
- **GR02** (PFLICHT): **Vorrangregel.** Bei einem Regelkonflikt gilt: Bestehendes Verhalten erhalten und die Änderung klein halten geht immer vor Stil- oder Strukturverbesserungen. Solche Verbesserungen werden nur gemeldet (AU04), nicht umgesetzt.
- **GR03** (STOPP): **Stoppregel.** Ist die Anforderung unklar oder löst GR02 einen Konflikt nicht, unterbrich die Arbeit und hole eine Klärung ein. Eigene Annahmen sind hier nicht zulässig.
- **GR04** (PFLICHT): Mache Annahmen, Risiken, offene Fragen und Auswirkungen sichtbar, spätestens im Abschlussbericht (Teil C).
- **GR05** (PFLICHT): Keine großflächigen oder schwer nachvollziehbaren Änderungen. Zerlege große Vorhaben in kleine Schritte, die einzeln prüfbar und einzeln rücknehmbar sind.
- **GR06** (EMPFEHLUNG): Melde verwaiste Dateien und vermutlich ungenutzten Code ausdrücklich. Ihre Entfernung wird zügig geprüft, erfolgt aber erst nach sicherem Nachweis der Nichtnutzung (VK05).

## 2 Auftrag und Umfang (AU)

- **AU01** (PFLICHT): Ändere nur, was die Aufgabe erfordert. Keine unbeauftragten Refactorings, keine Architekturumbauten nebenbei.
- **AU02** (EMPFEHLUNG): Benenne vor Beginn die voraussichtlich betroffenen Module oder Dateien. Weicht die Umsetzung deutlich ab, begründe das im Merge Request. Für die KI gilt die strengere Form KI01.
- **AU03** (PFLICHT): Halte den Umfang so klein, dass ein Review die Änderung vollständig verstehen kann (GV04).
- **AU04** (PFLICHT): Erkannte, aber nicht beauftragte Verbesserungsideen (Stil, Namen, Struktur, ungenutzte Pfade) kommen als Vorschlagsliste in den Abschlussbericht. Sie werden nicht nebenbei umgesetzt.

## 3 Verhalten und Kompatibilität (VK)

- **VK01** (PFLICHT): Erhalte bestehendes Verhalten, öffentliche Schnittstellen, Datenformate und Integrationen, sofern nicht ausdrücklich anders vereinbart. Im Zweifel gilt beobachtbares Verhalten als zugesichert, auch wenn es nirgends spezifiziert ist.
- **VK02** (STOPP): Willst oder musst du Verhalten ändern, brauchst du vorher eine Freigabe durch den Auftraggeber oder Product Owner. Ob etwas Fehler oder Feature ist, entscheidet diese Fachseite, nicht die Technik. Deklariere die Änderung im Commit (GV02).
- **VK03** (PFLICHT): Wahre Rückwärtskompatibilität bei APIs, Datenbanken, Importen, Exporten und bestehenden Kundenprozessen.
- **VK04** (EMPFEHLUNG): Kündige Schnittstellen geordnet ab: ankündigen mit Frist, als veraltet kennzeichnen, Übergangsbetrieb, abschalten erst nach Nachweis der Nichtnutzung.
- **VK05** (PFLICHT): Entferne toten oder irreführenden Code erst, wenn sicher geprüft ist, dass er ungenutzt ist, einschließlich Aufrufer, Konfiguration, Reflexion und externer Nutzung.

## 4 Codequalität (CQ)

- **CQ01** (PFLICHT): Arbeite nach KISS, YAGNI, DRY, Separation of Concerns und dem Prinzip der geringsten Überraschung. Bei Konflikt mit VK01 oder AU01 gilt GR02.
- **CQ02** (PFLICHT): Kein Überengineering: keine verfrühten Abstraktionen, God Classes, zusammenhanglosen Utility-Sammlungen oder tiefen Vererbungshierarchien.
- **CQ03** (PFLICHT): Verwende klare, fachlich aussagekräftige Namen für Klassen, Methoden, Variablen, APIs, Datenbankfelder und Tests.
- **CQ04** (PFLICHT): Jede Klasse, Komponente oder Methode hat genau eine erkennbare Verantwortung. Halte Einheiten klein und kohäsiv, halte Kopplung zwischen Modulen gering.
- **CQ05** (PFLICHT): Kapsle Implementierungsdetails. Öffentliche Schnittstellen bleiben klein, stabil und dokumentiert.
- **CQ06** (PFLICHT): Wende die SOLID-Prinzipien an. Bevorzuge Komposition vor Vererbung.
- **CQ07** (PFLICHT): Keine Magic Numbers, Magic Strings oder versteckten Seiteneffekte. Nutze benannte Konstanten und mache Effekte explizit.
- **CQ08** (EMPFEHLUNG): Kommentiere nur das Warum, also Entscheidungen und Hintergründe. Erkläre keinen offensichtlichen Code.
- **CQ09** (PFLICHT): Nutze eine einheitliche Fachsprache in Code, Tests, Dokumentation und Tickets.
- **CQ10** (PFLICHT): Formatierung, Linting und statische Analyse laufen für jede Änderung. Ihre Befunde sind verbindlich.

## 5 Architektur und Design (AD)

- **AD01** (PFLICHT): Trenne Fachlogik, Präsentation, Persistenz, Infrastruktur und externe Schnittstellen. Fachlogik gehört nicht in UI-Komponenten, Controller, Datenbankabfragen oder technische Adapter.
- **AD02** (PFLICHT): Folge der bestehenden Architektur des jeweiligen Systems und ihren Regeln, z. B. Schichtenarchitektur, Hexagonal, Clean Architecture, MVC, MVP, MVVM, Modular Monolith oder Microservices.
- **AD03** (PFLICHT): Richte Abhängigkeiten auf den Fachkern aus. Technische Details dürfen die Fachlogik nicht dominieren.
- **AD04** (EMPFEHLUNG): Setze Design Patterns nur bei echtem Nutzen ein, nicht als Selbstzweck (z. B. Factory, Builder, Strategy, Adapter, Facade, Repository, Dependency Injection, Observer, Command).
- **AD05** (EMPFEHLUNG): Modelliere fachliche Konzepte explizit, etwa als Entities, Value Objects, Aggregates, Domain Services, Repositories oder Domain Events.

## 6 Robustheit und Korrektheit (RO)

- **RO01** (PFLICHT): Behandle Fehlerfälle, ungültige Eingaben, leere Werte, Nebenläufigkeit und Randfälle explizit und teste sie.
- **RO02** (PFLICHT): Validiere Eingaben an Systemgrenzen.
- **RO03** (PFLICHT): Gestalte kritische Operationen idempotent, wiederholbar und nachvollziehbar. Idempotent heißt: Die mehrfache Ausführung liefert dasselbe Ergebnis wie die einmalige, etwa wenn eine Zahlung versehentlich doppelt angestoßen wird.
- **RO04** (PFLICHT): Behandle Zeit sorgfältig: intern UTC oder eine bewusst gewählte Zeitzone, Zeitzonen- und Sommerzeitwechsel explizit berücksichtigen, keine naiven Datumsvergleiche, Zeitquellen für Tests injizierbar machen.
- **RO05** (PFLICHT): Behandle Geldbeträge korrekt: Dezimaltypen statt binärer Gleitkommazahlen, definierte Rundungsregeln je fachlichem Kontext, Währung immer mitführen.
- **RO06** (PFLICHT): Sichere externe Schnittstellen ab: angemessene Timeouts, begrenzte Wiederholungsversuche, Circuit Breaker, Rate Limits, nachvollziehbare Fehlerbehandlung.
- **RO07** (EMPFEHLUNG): Berücksichtige Performance, Skalierbarkeit, Verfügbarkeit, Datenintegrität und Fehlertoleranz. Kritische Pfade haben messbare Leistungsbudgets, bei Bedarf per Lasttest nachgewiesen.
- **RO08** (EMPFEHLUNG): Berücksichtige bei Benutzeroberflächen Barrierefreiheit (etwa WCAG) und Internationalisierung, sofern das Produkt mehrsprachig ist.

## 7 Daten und Persistenz (DB)

- **DB01** (PFLICHT): Behandle jede Datenbankänderung als risikoreich und prüfe sie besonders sorgfältig.
- **DB02** (PFLICHT): Verwende versionierte, reversible und getestete Migrationen.
- **DB03** (EMPFEHLUNG): Nutze für produktive Änderungen Expand and Contract: erst erweitern, Daten überführen, den alten Stand erst nach Nachweis der Nichtnutzung zurückbauen.
- **DB04** (STOPP): Lösche oder ändere produktive Datenstrukturen nie ohne freigegebenes Konzept für Migration, Backup und Rollback.
- **DB05** (STOPP): Kläre bei neuen oder geänderten personenbezogenen Feldern vorher Zweck, Rechtsgrundlage, Aufbewahrungsfristen und Löschkonzept. Beachte Datensparsamkeit.
- **DB06** (PFLICHT): Verwende ausschließlich synthetische oder nachweislich anonymisierte Testdaten. Echtdaten gehören nicht in Fixtures, Testdatenbanken oder lokale Umgebungen.
- **DB07** (EMPFEHLUNG): Halte das Datenmodell normalisiert (in der Regel bis zur dritten Normalform), damit jede Information nur einmal gespeichert wird und keine Widersprüche entstehen. Denormalisiere nur bewusst, begründet und dokumentiert, etwa aus Performancegründen.

## 8 Tests und Qualitätssicherung (TQ)

- **TQ01** (PFLICHT): Schreibe oder aktualisiere Unit Tests für Fachlogik.
- **TQ02** (EMPFEHLUNG): Ergänze bei Bedarf Integrations-, API-, Contract-, End-to-End- und Regressionstests.
- **TQ03** (STOPP): Vor Eingriffen in Bestandscode ohne Testabdeckung: Friere zuerst das Istverhalten ein und lass es abnehmen, bevor du änderst (siehe KI04). Dafür dienen Charakterisierungstests (Tests, die das aktuelle Verhalten festhalten, ohne zu bewerten, ob es korrekt ist) oder Referenzvergleiche.
- **TQ04** (PFLICHT): Halte Tests schnell, reproduzierbar, unabhängig und deterministisch. Repariere flaky Tests (Tests, die ohne Codeänderung mal bestehen und mal fehlschlagen), statt sie zu ignorieren oder stummzuschalten.
- **TQ05** (PFLICHT): Teste besonders kritische Geschäftsregeln, Fehlerfälle, Berechtigungen und Datenmigrationen.
- **TQ06** (EMPFEHLUNG): Testabdeckung ist ein Hinweis, kein Qualitätsbeweis. Neue Änderungen senken die Abdeckung nicht.
- **TQ07** (EMPFEHLUNG): Prüfe die Aussagekraft neuer oder generierter Tests, etwa durch absichtlich eingebaute Fehler oder Mutationstests.

## 9 Sicherheit (SE)

- **SE01** (PFLICHT): Beachte Security by Design und die Grundsätze des OWASP (Open Worldwide Application Security Project, eine gemeinnützige Organisation für Standards zur Anwendungssicherheit).
- **SE02** (PFLICHT): Prüfe bei jeder betroffenen Änderung Authentisierung, Autorisierung, Rollen, Rechte, Mandantentrennung und Least Privilege.
- **SE03** (PFLICHT): Validiere und bereinige externe Eingaben. Verhindere Injection, XSS, CSRF, Path Traversal und unsichere Deserialisierung.
- **SE04** (PFLICHT): Keine Passwörter, Tokens, Zertifikate oder Secrets im Code, im Repository oder in Konfigurationsdateien. Nutze geschützte Umgebungsvariablen oder einen Secret Manager.
- **SE05** (PFLICHT): Prüfe neue Abhängigkeiten auf Sicherheitslücken, Wartbarkeit, Lizenz und Notwendigkeit.
- **SE06** (EMPFEHLUNG): Halte Abhängigkeiten gepflegt: verbindliche Lockfiles (Dateien, die die exakten Versionen aller verwendeten Bibliotheken festschreiben, z. B. package-lock.json), regelmäßige geplante Updates statt Notfallaktionen, Sicherheitsupdates zuerst.
- **SE07** (EMPFEHLUNG): Erzeuge eine SBOM (Software Bill of Materials, eine maschinenlesbare Stückliste aller enthaltenen Softwarebestandteile und Bibliotheken) und signiere Artefakte, wo Anforderungen an die Lieferkette es rechtfertigen.
- **SE08** (PFLICHT): Logs, Fehlermeldungen und Telemetrie enthalten keine ungeschützten personenbezogenen Daten, Secrets oder vertraulichen Geschäftsdaten.

## 10 Dokumentation (DO)

- **DO01** (PFLICHT): Dokumentiere Architekturentscheidungen mit langfristiger Wirkung als ADR (Architecture Decision Record, ein kurzes Dokument, das eine Entscheidung, ihren Anlass und ihre Folgen festhält).
- **DO02** (PFLICHT): Aktualisiere README, Installationsanleitung, API-Dokumentation, Datenmodell, Betriebsdokumentation und Changelog, wenn die Änderung sie berührt. Die README.md im Quelltext wird immer sofort mitgezogen, nie in einem separaten Nachgang.
- **DO03** (EMPFEHLUNG): Halte Dokumentation im Repository nah am Code, damit sie mit der Änderung versioniert und reviewt wird.
- **DO04** (PFLICHT): Jedes Repository hat eine README.md als Einstiegspunkt. Mindestinhalt: Zweck des Systems in wenigen Sätzen, Voraussetzungen und Installation, wie Build und Tests gestartet werden, Verweise auf weiterführende Dokumentation (Architektur, ADRs, diese Richtlinie) und Ansprechpartner. Wer eine Änderung macht, die einen dieser Punkte berührt, pflegt die README mit (DO02). Eine veraltete README gilt als Fehler, nicht als Schönheitsmangel.
- **DO05** (PFLICHT): Dokumentation im Quelltext (Kommentare, Docstrings, API-Beschreibungen, README.md) wird bei jeder Änderung mitgepflegt und darf dem tatsächlichen Verhalten nie widersprechen. Kannst du eine Aussage nicht mehr garantieren, lösche sie: Keine Doku ist besser als widersprüchliche. Widersprüchliche Doku gilt als Fehler und wird wie ein Fehler behandelt.

## 11 Versionskontrolle und Review (GV)

- **GV01** (PFLICHT): Arbeite nie direkt auf geschützten Branches wie main, master oder release. Nutze Feature Branches und Merge Requests.
- **GV02** (PFLICHT): Erstelle kleine, logisch zusammenhängende Commits mit klaren Messages. Jeder Commit deklariert: verhaltenserhaltend oder verhaltensändernd. Nie beides mischen; reine Formatierung als eigener Commit (Anhang 1).
- **GV03** (PFLICHT): Beschreibe in jedem Merge Request Ziel, fachlichen Kontext, technische Umsetzung, Risiken, Tests und Auswirkungen (Anhang 2).
- **GV04** (PFLICHT): Halte Merge Requests klein: in einer Sitzung von unter 30 Minuten vollständig prüfbar. Sonst aufteilen.
- **GV05** (PFLICHT): Jede Änderung wird reviewt. Reviewhinweise werden nachvollziehbar beantwortet oder umgesetzt.
- **GV06** (PFLICHT): Beachte die CODEOWNERS-Datei und notwendige Freigaben für kritische Bereiche. Die CODEOWNERS-Datei legt im Repository fest, welche Personen Änderungen an bestimmten Dateien oder Bereichen freigeben müssen. Diese Code Owner sind technisch Verantwortliche für den Code und nicht zu verwechseln mit dem Product Owner, der fachlich verantwortet, was das Produkt tun soll (VK02).
- **GV07** (PFLICHT): main bleibt jederzeit baubar und deploybar.
- **GV08** (PFLICHT): Verwende semantische Versionierung und nachvollziehbare Releases. Semantische Versionierung heißt: Versionsnummern nach dem Schema MAJOR.MINOR.PATCH (z. B. 2.4.1), wobei MAJOR bei inkompatiblen Änderungen steigt, MINOR bei neuen, kompatiblen Funktionen und PATCH bei reinen Fehlerkorrekturen. Nachvollziehbar heißt: Jedes Release hat einen Git-Tag mit dieser Versionsnummer und einen Changelog-Eintrag, aus dem hervorgeht, was sich geändert hat.

## 12 Auslieferung und Beobachtbarkeit (BB)

- **BB01** (PFLICHT): Konfiguration gehört nicht in den Code. Nutze Umgebungsvariablen oder zentrale Konfiguration.
- **BB02** (EMPFEHLUNG): Rolle risikoreiche Änderungen hinter Feature Flags oder gestuft aus. Gestuft heißt: Canary (die neue Version erhält zunächst nur ein kleiner Nutzerkreis), Blue-Green (zwei identische Umgebungen laufen parallel, umgeschaltet wird erst, wenn die neue nachweislich funktioniert) oder Rolling (die Server werden nacheinander statt alle gleichzeitig aktualisiert). Der Plan steht im Merge Request.
- **BB03** (PFLICHT): Jedes Feature Flag bekommt bei Anlage ein Ablaufdatum oder ein Aufräumticket. Abgelaufene Flags werden entfernt. Grund: Vergessene Flags hinterlassen tote Codepfade und ungetestete Kombinationen und machen den Code mit der Zeit unübersichtlich und riskant.
- **BB04** (PFLICHT): Implementiere für neue oder geänderte Komponenten Logging, Metriken, Tracing, Health Checks und Readiness Checks. Stimme Alerting mit dem Betrieb ab.
- **BB05** (PFLICHT): Liefere zu jeder produktiven Änderung Hinweise für Rollback und Smoke Tests (Teil C).

## 13 Zusatzregeln bei KI-Einsatz (KI)

Dieser Abschnitt richtet sich direkt an KI-Assistenten und -Agenten und kann eigenständig als Arbeitsanweisung übernommen werden. Er verschärft einige Regeln aus Teil A gegen typische Fehlmuster von KI-Systemen. Für menschliche Autoren gelten sie genauso.

- **KI01** (STOPP): **Umfangsvertrag zuerst.** Benenne vor der ersten Änderung die Dateien und Bereiche, die du ändern wirst. Für alles darüber hinaus: erst fragen. Ohne ausdrücklichen Auftrag tabu sind: Secrets und deren Verwaltung, CI/CD-Konfiguration, Berechtigungen und Rollen, generierte Dateien, Migrationshistorie sowie Module außerhalb des Auftrags.
- **KI02** (PFLICHT): **Keine stillen Mitverbesserungen.** Auffälligkeiten wie Stilmängel, tote Pfade oder unglückliche Namen kommen als Vorschlagsliste in den Abschlussbericht, auch wenn die Verbesserung objektiv sinnvoll wäre (AU04).
- **KI03** (PFLICHT): **Verhaltensdeklaration.** Deklariere jeden Commit als verhaltenserhaltend oder verhaltensändernd (GV02). Im Zweifel gilt: verhaltensändernd, und damit freigabepflichtig (VK02).
- **KI04** (STOPP): **Ungetesteten Bestand zuerst einfrieren.** Erzeuge vor Eingriffen in Code ohne Testabdeckung Charakterisierungstests oder Referenzvergleiche für das Istverhalten und lass sie abnehmen, bevor du änderst (TQ03).
- **KI05** (PFLICHT): **Nichts erfinden.** Verifiziere APIs, Parameter, Konfigurationsschlüssel und Bibliotheksverhalten gegen die tatsächliche Codebasis und die Versionsstände im Lockfile. Kennzeichne Unsicherheit ausdrücklich als Unsicherheit.
- **KI06** (PFLICHT): **Tests sind unantastbar.** Schwäche Tests nie ab, lösche, überspringe oder verbiege sie nie, um ein grünes Ergebnis zu erreichen. Melde fehlschlagende Tests.
- **KI07** (PFLICHT): **Echte statt behaupteter Ergebnisse.** Führe Linter und Tests tatsächlich aus und übernimm die realen Ausgaben in den Abschlussbericht. Nicht Ausführbares kennzeichnest du als ungeprüft.
- **KI08** (PFLICHT): **Datenschutz im Kontext.** Gib keine Echtkundendaten, personenbezogenen Daten oder Secrets an externe KI-Dienste, weder im Prompt noch als Datei. Es gelten die freigegebenen Werkzeuge und Datenklassen der Firmenrichtlinie.
- **KI09** (PFLICHT): **Kennzeichnung.** Weise KI-Beteiligung im Commit und im Merge Request aus (Anhang 1).
- **KI10** (PFLICHT): **Menschliches Review bleibt Pflicht.** KI-gestützte Reviews sind zusätzlich erlaubt, ersetzen aber nie die menschliche Freigabe. Für Änderungen von Agenten gilt erhöhte Reviewsorgfalt, da kein menschliches Vorverständnis existiert.
- **KI11** (STOPP): **Erst planen, dann ändern.** Jeder Auftrag läuft in festen Schritten: 1. Der Mensch erteilt den Auftrag. 2. Die KI prüft ihn und erstellt einen Plan: Verständnis des Auftrags, betroffene Dateien und Bereiche (KI01), Vorgehen, Risiken, offene Fragen. 3. Der Mensch prüft den Plan, bei Bedarf in mehreren Iterationen. 4. Erst nach Freigabe des Plans setzt die KI den Auftrag um. 5. Am Ende steht Merge nach Review (KI10) oder Rollback. Ohne freigegebenen Plan wird nicht geändert.

# Teil B: Plattform und Betrieb (PL)

Verantwortlich ist das Plattformteam, also die Administratoren und DevOps-Verantwortlichen, die Repository, CI/CD und Infrastruktur betreiben. Autoren und KI-Systeme setzen diese Regeln nicht um und dürfen sie nicht umgehen oder verändern (KI01). Alle PL-Regeln sind PFLICHT für das Plattformteam.

- **PL01:** Development, Test, Staging und Production sind konsequent getrennt.
- **PL02:** Build, Tests, Sicherheitsprüfungen, Packaging und Deployment laufen automatisiert über CI/CD.
- **PL03:** Die Pipeline enthält mindestens: validate, lint, test, build, security scan, package, publish, deploy test, smoke test, deploy staging, approval, deploy production.
- **PL04:** In der Pipeline laufen mindestens Linting, Unit Tests, Integrationstests soweit sinnvoll, SAST (Static Application Security Testing, eine automatische Sicherheitsanalyse des Quelltexts ohne dessen Ausführung), Dependency Scanning, Secret Detection und Container Scanning.
- **PL05:** Artefakte werden genau einmal gebaut. Dasselbe Artefakt wird durch Test, Staging und Production befördert.
- **PL06:** Builds verwenden versionierte Build Images und sind reproduzierbar.
- **PL07:** Pakete, Artefakte und Container Images liegen versioniert in einer Registry.
- **PL08:** Geschützte Branches, Tags und CI/CD-Variablen sind eingerichtet.
- **PL09:** Runner sind nach Sicherheitszonen getrennt. Privilegierte Runner nur, wenn technisch zwingend. Produktivdeployments nur über abgesicherte, geschützte Runner.
- **PL10:** 2FA ist aktiviert. Zugriffsrechte folgen Least Privilege. Tokens, Deploy Keys und CI/CD-Variablen haben Ablaufdaten und werden regelmäßig rotiert.
- **PL11:** Git, Datenbanken, Artefakte, Registry und Konfiguration werden automatisiert gesichert. Wiederherstellungen werden regelmäßig getestet, nicht nur Backups.
- **PL12:** Für jedes produktive Deployment existieren Rollbackplan, Monitoring, Alerting und Smoke Tests. Gestufte Deploymentstrategien stehen bereit (siehe BB02).
- **PL13:** Runbooks, Fehlerbehebung, Backup, Recovery und Incident Response sind dokumentiert und aktuell.

# Teil C: Definition of Done und Abschlussbericht

Eine Änderung ist erst fertig, wenn jede Position bestätigt ist. Die Checkliste ist Teil des Merge Requests.

- Auftrag erfüllt, Akzeptanzkriterien nachweislich eingehalten (GR01).
- Umfang eingehalten, Abweichungen begründet (AU01, AU02, KI01).
- Verhalten erhalten, oder Änderung ausdrücklich freigegeben und deklariert (VK01, VK02, GV02).
- Tests grün: neue und bestehende, mit echten Ausführungsnachweisen (TQ01, KI06, KI07).
- Istverhalten eingefroren, wo ungetesteter Bestand berührt wurde (TQ03, KI04).
- Pipeline vollständig grün, keine umgangenen Prüfungen (PL03, PL04).
- Dokumentation aktualisiert, ADR erstellt, wo nötig, Quelltext-Doku widerspruchsfrei (DO01, DO02, DO05).
- Plan vor der Umsetzung freigegeben, bei KI-Aufträgen (KI11).
- Migrationen versioniert, reversibel und getestet (DB02, DB04).
- Keine Secrets, keine Echtdaten, Datenschutz geprüft (SE04, DB06, KI08).
- Reviews durchgeführt, Freigaben erteilt (GV05, GV06, KI10).
- Abschlussbericht liegt vor (siehe unten).

**Der Abschlussbericht enthält:**

- geänderte Dateien und Bereiche,
- fachliche Wirkung der Änderung,
- technische Entscheidungen, mit Verweis auf ADRs,
- durchgeführte Tests mit realen Ergebnissen,
- Risiken und offene Punkte,
- Vorschlagsliste nicht umgesetzter Verbesserungen (AU04, KI02),
- Hinweise für Rollback und Smoke Test (BB05),
- Kennzeichnung des KI-Anteils (KI09).

# Anhang 1: Commitkonvention

```
typ(bereich): kurze Beschreibung im Imperativ

Verhalten: erhaltend | ändernd (Freigabe: Ticket <Nummer>)
Umfang: eingehalten | Abweichung, begründet im MR
KI: keine | assistiert | agentisch (Review: Name)
```

Imperativ heißt Befehlsform: Schreibe „füge Validierung hinzu" oder „korrigiere Rundungsfehler", nicht „Validierung hinzugefügt" oder „Rundungsfehler wurde korrigiert".

Zulässige Typen: feat, fix, refactor, test, docs, chore, perf, build.

Hinweise: Verhaltenserhaltende und verhaltensändernde Anteile nie im selben Commit. Reine Formatierung als eigener Commit vom Typ chore. Der Trailer KI folgt der Firmenkonvention und kann um das verwendete Werkzeug ergänzt werden.

# Anhang 2: Merge-Request-Vorlage (Kurzform)

- **Ziel und fachlicher Kontext:** Ticket, Anforderung, Akzeptanzkriterien.
- **Umfangsvertrag:** geplante gegenüber tatsächlich geänderten Bereichen, Begründung bei Abweichung.
- **Verhaltensdeklaration:** erhaltend oder ändernd, mit Freigabe.
- **Technische Umsetzung:** Kurzbeschreibung, Entscheidungen, ADR-Verweise.
- **Tests und Nachweise:** Testarten, reale Ausgaben angehängt.
- **Risiken und Auswirkungen:** inklusive Rollback und Smoke Test.
- **Offene Punkte und Vorschlagsliste.**
- **KI-Anteil und Reviewer.**

# Anhang 3: Prüfübersicht

Standard ist die Prüfung durch Menschen im Code Review. Das gilt für alle Regeln, die hier nicht aufgeführt sind. Zusätzlich oder stattdessen automatisch geprüft werden:

| Prüfart | Bedeutung | Regeln |
|---|---|---|
| Pipeline | automatisch in CI/CD geprüft | VK01, CQ07, CQ10, RO01, DB02, TQ01, TQ02, TQ04, TQ06, SE02–SE07, GV07, KI06, PL02–PL06 |
| System | durch Plattformeinstellungen erzwungen (z. B. geschützte Branches) | GV01, GV06, PL01, PL07–PL13 |

Diese Übersicht dient dem Plattformteam und den Reviewern. Für Autoren und KI-Systeme ändert sie nichts: Jede Regel wird befolgt, als würde sie im Review geprüft.

# Anhang 4: Herkunft und Änderungen

**Version 3.4:** erklärt semantische Versionierung und nachvollziehbare Releases (GV08) sowie die CODEOWNERS-Datei samt Abgrenzung Code Owner gegenüber Product Owner (GV06) und formuliert AU02 direkter („Für die KI gilt"). Dieser Stand umfasst die Teile A, B und C mit den Regelgruppen GR, AU, VK, CQ, AD, RO, DB, TQ, SE, DO, GV, BB, KI und PL sowie die Anhänge 1 bis 4; er ist die in diesem Buch abgedruckte Fassung.

**Version 3.3:** ergänzt den Auftrags-Workflow für KI-Agenten (KI11: Auftrag, Plan, menschliche Freigabe, Umsetzung, Merge oder Rollback), die Pflege der Quelltext-Dokumentation (DO05: Doku nie im Widerspruch zum Verhalten, README immer mitziehen, DO02 verschärft) sowie Kurzerklärungen für ADR (DO01), Idempotenz (RO03), Charakterisierungstest (TQ03), Lockfile (SE06) und SAST (PL04).

**Version 3.2:** ergänzt den Abschnitt „Pflege dieses Dokuments" im Vorspann (eine verbindliche Quelle im Repository, Änderungen nur per Merge Request mit Review, Versionierung mit Historie, keine Wiedervergabe von Regelnummern, jährliche Überprüfung) sowie die neue Regel DO04: Jedes Repository hat eine gepflegte README.md mit definiertem Mindestinhalt.

**Version 3.1:** arbeitete die Anmerkungen aus dem Review der Ebook-Fassung ein: Rolle der KI im Zweck geschärft, „Scope" durch „Umfang" ersetzt (AS in AU umbenannt), Gedankenstriche entfernt, Freigabe durch Auftraggeber oder Product Owner konkretisiert (VK02), Architekturbeispiele um MVC, MVP, MVVM ergänzt (AD02), neue Regel zur Normalisierung (DB07), Begriffe kurz erklärt (flaky Tests, OWASP, SBOM, Canary, Blue-Green, Rolling, Imperativ), Begründung für Feature-Flag-Ablaufdaten (BB03), Plattformteam definiert (Teil B).

**Version 3.0:** vereinfachte Version 2 sprachlich und ersetzte das zweidimensionale Marker-System (MUSS, SOLL, KANN plus Prüfvermerk) durch genau eine handlungsleitende Kennzeichnung je Regel: PFLICHT, STOPP oder EMPFEHLUNG. Prüfvermerke stehen seither gesammelt in Anhang 3. Version 2 restrukturierte die flache Regelliste der Version 1 in die Teile A, B und C mit referenzierbaren Regelnummern.

Die Volltexte der Versionen vor 3.4 sind nicht vollständig erhalten; ihre Änderungen sind in den Einträgen dieser Historie je Version beschrieben.

Jede künftige Änderung dieses Dokuments wird hier als eigener Eintrag dokumentiert: Versionsnummer (semantische Versionierung, siehe „Pflege dieses Dokuments"), Datum, betroffene Regeln und Anlass der Änderung. Regelnummern werden nie wiedervergeben; entfällt eine Regel, bleibt ihre Nummer für immer gesperrt.
