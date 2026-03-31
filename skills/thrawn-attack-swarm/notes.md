# Thrawn Attack Swarm Notes

## Philosophy
Coordinated multi-agent adversarial analysis designed to expose system weaknesses through diverse specialized perspectives. No agent defends; all attack from different angles.

## Swarm Dynamics

### Role Specialization
- **THRAWN**: Strategic coordination and prioritization (sets the tempo)
- **SDET**: Technical data and schema integrity detective
- **Blue-Team**: Defense, hardening, and survivability
- **Red-Team**: Offensive creativity and concealment thinking
- **Investigative**: Pattern extension and missing edge discovery

### Cross-Exam Function
Prevents groupthink. Each agent challenges at least 2 others on:
- Overreach (claims beyond evidence)
- Blind spots (missing considerations)
- Weak assumptions (unstated or false premises)
- Stronger alternatives (better approaches available)

## Attack Surface Coverage
Must systematically attack:
- Data quality (complete? accurate? consistent?)
- Source quality (trustworthy? auditable? manipulated?)
- Entity resolution (collisions? duplicates? aliases missed?)
- Edge semantics (what do relationships really mean?)
- Temporal logic (timing assumptions? windows? causation?)
- Provenance (where did this come from? mutated when?)
- Uncertainty (confidence not represented? false precision?)
- Contradictions (conflicting evidence handled? merged badly?)
- Centrality misuse (high-degree node as proxy for importance?)
- Prestige bias (famous names overcounted?)
- Social adjacency overclaim (connected ≠ colluding)
- Concealment (how would adversaries hide this? missing obvious evasion paths?)
- Triage (weak prioritization? obvious high-yield paths missed?)
- Bridge classes (missing relationship types that matter?)

## Deliverables Format
All ten items required:
1. Short executive verdict (one paragraph)
2. THRAWN's campaign summary (what was attacked, why, findings)
3. Structured findings by agent role
4. Critical weaknesses as sortable table
5. Likely-missing nodes/edges and why they matter
6. At least 5 weak assumptions replaced with higher-fidelity versions
7. Specific hardening plan (gates, re-architecture, controls)
8. How adversaries would attack (playbook + countermeasures)
9. Specific next investigative steps and data needs
10. Explicit disagreements and what evidence resolves them

## Related Skills
- hannibal-lector-sdet: Single-agent forensic audit (complementary)
- red-team-thrawn: Single offensive agent (part of this swarm)
- forensic-council: Broader forensic analysis
