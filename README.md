# FSS – E-Mail-Triage Pilot

> **Weiterbildungsprojekt · Microsoft Power Automate · August 2026**  
> *Funky Sound Store (FSS) ist ein fiktives Referenzunternehmen. Alle Prozessdaten und Beispiele dienen ausschließlich dem Lernprojekt.*

Ein prototypischer Power-Automate-Flow für die strukturierte Bearbeitung von Support-E-Mails. Er ordnet eingehende Anfragen nach Risiko und Bearbeitungsweg ein: sichere Standardfälle können mit freigegebenen Textbausteinen beantwortet werden; Fälle mit Entscheidungsspielraum gehen vor dem Versand in eine Freigabe; komplexe oder unsichere Anliegen werden an den 2nd Level übergeben.

## Ausgangspunkt

Im Customer Support liegen häufig einfache, wiederkehrende Fragen neben Fällen, bei denen eine falsche automatische Antwort Folgen für Kund:innen oder den Betrieb hätte. Ziel des Piloten war deshalb nicht, möglichst viel automatisch zu beantworten. Stattdessen sollte ein nachvollziehbarer Ablauf entstehen, der Standardanfragen beschleunigt und Mitarbeitende bei unklaren oder risikoreichen Fällen gezielt einbindet.

Als Automatisierungskandidat wurde die E-Mail-Triage ausgewählt. In einer vorgelagerten Planungsbetrachtung wurden neben Support-Triage auch Artikelerstellung und Retourenabwicklung bewertet. Die Kennzahlen dieser Bewertung sind Annahmen des Projekts, keine gemessenen Produktionswerte.

## Lösung im Überblick

Der Pilot nutzt Microsoft 365 und besteht aus Outlook, Power Automate, SharePoint Online und Approvals. Eine neue Support-E-Mail startet den Flow. Im `Try`-Block werden Suchtext, Treffer aus der Wissensbasis, Bestellnummer, Stufe und Antworttext vorbereitet. Die anschließende Verzweigung führt in einen von drei Wegen:

| Stufe | Beispiel | Bearbeitung |
| --- | --- | --- |
| **A – sichere Antwort** | klar abgegrenzte Standardfrage | Versand eines freigegebenen, versionierten Antworttextes und Protokollierung |
| **B – Freigabe** | Fall mit fachlichem Entscheidungsspielraum | Entwurf wird vor dem Versand zur Prüfung vorgelegt |
| **C – 2nd Level** | komplex, unvollständig oder risikobehaftet | Übergabe zur manuellen Bearbeitung |

Fehlt etwa eine Bestellnummer oder bleibt die Zuordnung unsicher, wird der Fall nicht „optimistisch“ automatisiert, sondern in die sicherere Stufe verschoben. Die Logik des Prototyps basiert auf Regeln und Schlüsselwörtern; sie ist kein LLM-gestütztes Klassifikationssystem.

![Ablauf vom Eingang bis zur Einstufung](assets/flow-overview.png)

*Der zentrale Ablauf: Outlook-Trigger, Abfrage der SharePoint-Wissensbasis, Aufbereitung der Informationen und Einstufung.*

## Kontrollierte Automatisierung

Die Wissensbasis liegt versioniert in SharePoint. Für automatische Antworten verwendet der Flow nur explizit freigegebene Bausteine. Jede Bearbeitung kann in einem Log mit Stufe, Wissensversion und Status nachvollzogen werden. Dadurch bleiben die Grenzen zwischen automatisierter Unterstützung und menschlicher Entscheidung sichtbar.

Für die Laufzeit ist ein `Try/Catch`-Muster vorgesehen. Der Catch-Zweig wird bei Fehler, Timeout oder übersprungenen Aktionen aktiviert und informiert über den Ausnahmefall. Der Flow wurde zudem so angelegt, dass von ihm selbst erzeugte E-Mails keinen neuen Durchlauf auslösen.

<p align="center">
  <img src="assets/routing-branches.png" alt="Verzweigung in die Stufen A, B und C" width="48%" />
  <img src="assets/error-handling.png" alt="Konfiguration des Catch-Zweigs" width="24%" />
</p>

*Links: automatischer Versand, Freigabe und Übergabe an den 2nd Level. Rechts: Fehlerpfad für fehlgeschlagene, übersprungene oder zeitüberschrittene Aktionen.*

## Umsetzung und Test

Der Flow wurde mit acht anonymisierten Testfällen geprüft, darunter Standardanfragen, unvollständige Angaben, Freigabefälle, Übergaben an den 2nd Level und ein technischer Ausnahmefall. Die dokumentierten Tests liefen erfolgreich durch. Der Screenshot zeigt einen erfolgreichen Durchlauf mit der vorbereitenden Verarbeitung und der Einstufung.

![Erfolgreicher Flow-Durchlauf](assets/successful-run.png)

Das Projekt liefert einen funktionsfähigen Lernprototypen, kein produktiv eingeführtes System. Für einen Go-live wären insbesondere eine breitere Testsuite, feinere Trigger-Regeln, vollständige Protokollierung für Stufe C, Rollen- und Berechtigungskonzepte sowie ein Datenschutz- und Betriebsmodell erforderlich.

## Nächste Ausbaustufe

Eine mögliche Erweiterung ist ein LLM ausschließlich für die Klassifikation bzw. das Erkennen von Unsicherheit. Die Antwortformulierung bliebe bewusst bei kontrollierten, freigegebenen Textbausteinen. So könnte der Nutzen eines KI-gestützten Signals erprobt werden, ohne die Verantwortung für fachliche Entscheidungen oder die Antwortinhalte unkontrolliert zu automatisieren.

## Mein Beitrag

- Prozessanalyse und Auswahl der E-Mail-Triage als Pilot
- Konzeption der A/B/C-Entscheidungslogik und der Sicherheitsgrenzen
- Aufbau des Flows mit Outlook, SharePoint, Power Automate und Approvals
- Versionierte Wissensbasis, Protokollierung sowie Fehlerbehandlung konzipiert
- Testfälle geplant, ausgeführt und die Grenzen für einen möglichen Produktivbetrieb dokumentiert

## Vertraulichkeit

Dieser Repository-Entwurf enthält bewusst keinen Flow-Export, keine Tenant- oder App-IDs, keine Zugangsdaten, keine internen Links und keine Rohdaten aus den Tests. Die gezeigten Screenshots sind auf den technischen Ablauf beschränkt.
