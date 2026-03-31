# Gemini Skill Routing

Routing rules for skill invocation in Gemini.

## Routing Strategy
- Named skill invocation via API
- Alias support through configuration
- Context-aware skill selection

## Implementation
Skills are implemented as custom Gemini tools via the Tools API.

## Limitations
- Tool context limited by Gemini's parameter constraints
- Output size subject to response limits
- Mission overlays applied at inference time
