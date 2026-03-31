# Example Input: Authentication System Security Review

## Context
Company redesigned authentication system for new product. Need security assessment before launch.

## Changes
- Moved from OAuth to custom JWT implementation
- Added API key support for service-to-service
- Implemented MFA via TOTP
- Changed token refresh mechanism

## Questions
1. Are there security vulnerabilities?
2. Are tokens properly protected?
3. Is the MFA implementation solid?
4. Is it safe to deploy?

## Available Materials
- Architecture diagram
- Code implementation
- Token handling procedures
- Deployment plan
