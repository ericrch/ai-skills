# Codex Skill Routing

Routing and orchestration rules for Codex agents.

## Agent-Based Routing
Skills map to autonomous agents with independent execution.

## Message Protocol
Agents communicate via standardized message format:
```
{
  "agent": "skill-name",
  "action": "execute",
  "context": {...},
  "mission": "optional-mission-overlay",
  "output_template": "optional-template"
}
```

## Orchestration Patterns
- Sequential execution
- Parallel analysis
- Feedback loops
- Escalation protocols
