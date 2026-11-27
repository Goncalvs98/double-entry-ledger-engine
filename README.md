# Double-Entry Financial Ledger Engine

![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![Stack](https://img.shields.io/badge/.NET-C%23-512BD4)
![Architecture](https://img.shields.io/badge/Architecture-Clean%20Architecture-informational)

> [!IMPORTANT]
> **Status: Active Engineering Development (Target Freeze: 2027-03-14)**
> Core domain invariants, concurrency controls, and stress test suites are under active implementation.

## Overview
High-integrity financial ledger engine built with Clean Architecture in .NET, enforcing strict accounting invariants, API idempotency, and race-condition resilience under concurrent load.

## Domain Invariants
1. **Zero-Sum Double-Entry:** Every transaction requires at least one debit and one credit whose algebraic sum equals strictly zero.
2. **Immutability:** Confirmed entries cannot be mutated; corrections require explicit reversing entries.
3. **Strict Balance Enforcement:** Debit-strict accounts reject transactions that result in a negative balance.
4. **Currency Safety:** `Money` Value Object encapsulates `decimal` precision and `Currency`, forbidding cross-currency arithmetic.

## Reliability & Concurrency Controls
- **Concurrency:** Optimistic concurrency via PostgreSQL `xmin` with explicit `DbUpdateConcurrencyException` handling and deterministic account-ID ordering to prevent deadlocks.
- **Idempotency:** `Idempotency-Key` HTTP header middleware preventing duplicate ledger postings on retries.
- **Stress Verification:** Integration tests using `Task.WhenAll` + Testcontainers against a single contested account.

## Milestones
- [ ] Clean Architecture skeleton + `Money` and `JournalEntry` domain unit tests
- [ ] PostgreSQL persistence with `xmin` concurrency tokens and deadlock-safe ordering
- [ ] HTTP `Idempotency-Key` middleware
- [ ] Concurrent stress tests (`Task.WhenAll`) passing in GitHub Actions CI
