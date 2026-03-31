# Claude Adapter

Adapter configuration for deploying skills to Claude AI.

## Overview
This adapter provides Claude-specific configurations, routing rules, and optimizations for skill execution.

## Configuration
- Platform: Claude (Anthropic)
- API Integration: via Anthropic SDK
- Model Versions: Supported
- Rate Limits: Standard Claude API limits apply

## Skill Routing
See [skill-routing.md](skill-routing.md) for Claude-specific skill routing and orchestration rules.

## Deployment Notes
- Skills are delivered as system prompts + user context
- Mission overlays integrate via system prompt modifications
- Output templates format responses consistently
