# Example Output: Database Recovery Plan

## Recovery Assessment
Estimated 15-minute recovery window; within RTO. Data loss: ~500 orders from the past 2 hours.

## Step-by-Step Restoration Plan

### Phase 1: Preparation (5 minutes)
1. Snapshot current failed database for forensics
2. Verify backup integrity and completeness
3. Notify stakeholders of estimated recovery window

### Phase 2: Restore (8 minutes)
1. Restore from 6-hour-old backup to staging environment
2. Verify database integrity post-restore
3. Validate critical tables checksums

### Phase 3: Validation (2 minutes)
1. Run smoke tests on restored database
2. Verify no data corruption
3. Check application connectivity

### Phase 4: Cutover (1 minute)
1. Update DNS/connection strings
2. Monitor application logs for errors
3. Prepare rollback plan

## Data Loss Impact
- Lost transactions: ~500 orders
- Total impact: ~$50K in sales
- Affected customers: ~300
- Recovery email template prepared

## Risk Mitigation
- Rollback plan documented
- Monitoring alerts configured
- Support team briefed
- Communication template ready

## Timeline
- Total recovery: 15 minutes
- RTO: ✅ Within 1-hour target
- RPO: ✅ 6-hour RPO acceptable

## Post-Recovery
- Root cause analysis scheduled
- Backup frequency review
- Infrastructure hardening plan
