# ADR 0002: Self-service cost visibility for product teams

Status: proposed

Date: 2026-12-07

Owner: platform team

## Context

Product team leads are responsible for cloud and AI spending but cannot see their team's individual costs. Finance currently provides only an aggregated monthly report.

As AI adoption increases, teams need better cost visibility to make informed decisions and manage their budgets independently.

## Options considered

- Continue using monthly reports from the finance team. Simple, but provides limited visibility and creates delays.
- Provide self-service cost reporting through the platform API and developer portal. Teams can monitor their spending independently.
- Build a separate financial management platform. Provides advanced functionality but increases development and maintenance costs.

## Decision

Use the existing `cost-report` capability to provide self-service cloud and AI cost reporting.

Pilot the capability with team-checkout before expanding it to other product teams.

Keep the capability in beta until the accuracy of the reports and their usefulness have been validated.

Existing agent budgets and security policies remain unchanged.

Measure success using `cost-per-change` from `metrics/scorecard.yaml`.

## Consequences

- Product teams gain better visibility into their cloud and AI spending.
- Team leads can make informed decisions without waiting for finance reports.
- The platform team must maintain accurate cost attribution and reporting.
- Additional integration with cloud providers and AI services is required.
- Advanced financial management features remain outside the initial scope.
- Cost improvements must not come at the expense of delivery speed or reliability.