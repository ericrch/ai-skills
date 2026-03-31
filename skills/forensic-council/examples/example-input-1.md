# Example Input: Memory Leak Investigation

## Incident
Production service experiencing memory growth over 48 hours, eventual crash.

## Timeline
- 8:00 AM: Memory usage normal (~800MB)
- 4:00 PM: Memory at 1.5GB
- 9:00 PM: Memory at 2.5GB
- 1:00 AM: Service crashes

## Observations
- Restarting temporarily fixes issue (memory resets)
- Issue affects one service, not others
- Happens under normal load
- Recent code changes deployed

## Available Evidence
- Memory profiler snapshots
- Service logs
- Recent git commits
- Application metrics
- GC logs
