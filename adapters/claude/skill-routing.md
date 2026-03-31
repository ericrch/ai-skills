# Claude Skill Routing

Routing rules for skill invocation in Claude.

## Routing Strategy

### Primary Routing
- Skill name as exact match
- Aliases checked in order
- First match wins

### Context Detection
- Mission overlays detected from user message
- Automatic overlay application
- Explicit mission selection supported

## Integration Pattern

```
User Input -> Claude -> Skill Selection -> SKILL.md -> Output Template
                              ↓
                        Mission Overlay (if needed)
```

## Skill Availability
All skills in the skills.json registry are available when properly configured in Claude's system prompt.

## Error Handling
- Unrecognized skill defaults to clarification prompt
- Ambiguous matches suggest alternatives
- Missing context triggers guided inquiry
