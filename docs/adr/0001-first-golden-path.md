# ADR 0001: The first golden path is a new HTTP service, built with team-checkout

Status: accepted
Date: 2026-11-15
Owner: platform team

## Context

New services wait about two weeks for a namespace, a pipeline and DNS, through four tickets (platform.yaml,
product-developer). Coding agents guess how to build and deploy each repo. Team-checkout starts two new services
next quarter and has asked for help. The platform team has three engineers and one product manager.

## Options considered

- A developer portal first, with a page for every existing ticket. Visible, but the tickets stay behind it.
- A golden path for a new HTTP service, built in collaboration with team-checkout, with AGENTS.md in the template.
- A managed Postgres service, the second most requested item. Useful, but no new service needs it on day one.

## Decision

Build the `new-service` golden path first, together with team-checkout, until they ship a service on it without
help. Then the interaction becomes X-as-a-Service. The portal shows the path; it does not replace it.

## Consequences

- Postgres stays planned for this quarter. Teams that need one now keep using the ticket.
- The platform team spends about half its time with team-checkout until 2027-02-28.
- Success is measured by path adoption and lead time in metrics/scorecard.yaml.