# Example Input: Database Recovery

## Situation
Production database crashed 2 hours ago. Automated backups have one from 6 hours ago. We need to understand the impact and recovery plan.

## Data
- Last backup: 6 hours ago
- Data loss window: ~2 hours
- Database size: 500GB
- RTO: 1 hour, RPO: 1 hour

## Questions
1. How do we restore safely?
2. What data will be lost?
3. How long will it take?
4. What are the risks?

## Artifacts
- Backup manifest
- Backup validation log
- Current database logs
