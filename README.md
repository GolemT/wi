# Work Items (WI)

WI soll eine kleine CLI Anwendung werden, mit der Tickets aus Systemen wie Azure DevOps, Jira oder Gitlab im Terminal eingesehen und bearbeitet werden können. Dabei soll das ganze so minimal wie möglich sein. Man spart sich das öffnen verschiedener Browserfenster und kann schnell Daten einsehen.

## Setup

1. Rust installieren
2. Projekt clonen
3. loslegen

## Roadmap/Plan

Plan ist es, das ganze über konfigurationen zu steuern. Bestenfalls kann das system duplikate aus verschiedenen systemen erkennen und zusammen pflegen. Wenn ich also ein Jira Ticket habe, was nach Azure DevOps exportiert wurde, dann sollten wir das erkennen und beim verschieben auf "Review" beide items auf einmal verschieben. Ansonsten wird es je nach plattform einen PAT brauchen denke ich. DFa das ganze ja keine Anwendung sondern CLI wird, also keine TUI hat, brauchen wir uns um caching oder fetching intervals keine sorgen machen. 

Poc wird würde ich sagen erstmal mit Jira gemacht. Also durch commands wie `wi mine` alle Jira aufgaben anzeigen die mir zugeordnet und nicht geschlossen sind. und das erweitern wir dann weiter. Commands die ich so sehe:

- mine -> Eigene Items
- mine -a -> Alle Items (auch geschlossene)
- show {id} -> Zeige genaue details des Items (Titel, beschreibung, AKs, comments)
- edit -> Nur Status veränderung fürs erste

Ich denke das reicht erstmal für einen poc. Wenn ich dadurch weniger browser nutze ist das super.
