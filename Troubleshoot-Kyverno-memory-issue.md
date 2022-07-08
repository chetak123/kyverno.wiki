On every new release (1.8.0+), Kyverno schedules a [performance testing ](https://github.com/kyverno/performance-testing) to collect memory usage against the release.
 
In case the memory leak issue occurs, here are the recommended steps that we could follow to troubleshoot the memory issue.

## Profiling Kyverno
See details at https://github.com/kyverno/kyverno/wiki/Profiling-Kyverno-on-Kubernetes.

## Troubleshoot Kyverno with loads of installed resources

When observing a memory leak with loads of resources being created or deleted, [capturing multiple heap profiles](https://github.com/kyverno/kyverno/wiki/Profiling-Kyverno-on-Kubernetes#generate-the-data) at:

1. When Kyverno starts (baseline)
2. After running scripts for some period of time
3. After running scripts for an additional period of time
4. After stopping scripts and waiting for some period of time

To detect leaks compare profiles from 3 and 2, and 4 and 1.

```bash
go tool pprof --base heap2.pprof heap3.pprof
```