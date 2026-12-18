# Titan Signal
**Durable event intelligence and distributed coordination.**
Status: parked, documentation only. Titan Zero remains priority.
## Recovered foundation
Historical Signal Engine v0.20.0-rc.8.4 (September 22 2026); code map also references rc.8.1. SignalEvent, durable delivery scheduling/leases, SignalAnomaly and versioned anomaly schema. Capabilities signal.emit, signal.query, signal.history.query, signal.correlate, signal.health. Command → accepted mutation → Signal → Assurance/evidence. Signal is evidence, never authority.
## Product direction
Reliable event fabric for applications, AI agents and devices: typed envelopes, provenance, correlation/causation, durable delivery, retry/deduplication, corrections/supersession, replay safety, anomaly detection and observability. Distributed node identity, federation, edge routing and mesh communication are broader historical concept leads, not verified implementations.
## Proposed contracts
Tenant, event ID, producer identity, schema version, occurred/recorded time, correlation/causation, classification and payload reference. Transactional outbox, at-least-once delivery, idempotent consumers, leases with fencing, bounded retries, dead letters, ordering scoped to stream, backpressure and replay isolation. Corrections append evidence rather than silently rewrite history. No global exactly-once promise. Authentication, tenant isolation, signed envelopes where needed, key rotation and consent for federation.
## Boundaries
Command bus authorises intent; domain owns mutation; Signal reports accepted facts; Rewind reconstructs; Assurance evaluates; Governance authorises; Data Engine may preserve reusable intelligence. No agent may infer permission from an event. Start co-located, offload broker only when justified.
## Recovery plan
Find original rc.8.4 and rc.8.1 archives and source map FINDING-LIB-018/ACTION-LIB-015. Verify lineage, dependencies, licensing and tests. Recover detailed mesh/node specifications before finalising architecture. Test duplicate delivery, lease loss, cross-tenant access, replay, schema evolution and partition recovery. No implementation authorised.