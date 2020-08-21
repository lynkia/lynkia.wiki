# Task model

For the benchmarks, we used the following configuration:

```
{lynkia, [
  % ...
  {pull_stealing_threshold, 5},
  {pull_steal_interval, 1000},
  {pull_number_of_tasks_to_steal, 100},
  {forwarding_threshold, 5},
  {task_workers, 1},
  {task_max_computation_time, 5000},
  {task_max_memory_usage, 0}
]}
```

Then, we scheduled 100 tasks and we measured the time needed to complete them. Each task will contain a sleep instruction that will block the execution thread of each task during a given period. This instruction aims to simulate a heavy workload. In the following tests, we will vary the execution delay of the tasks (see column `Delay`).

# One node

| Delay |   Average | Standard deviation | Minimum | Maximum |
|-------|-----------|--------------------|---------|---------|
|  10ms | 4971.05ms |                 47 |  4912ms |  5083ms |
|  20ms |    5858ms |             151.75 |  5676ms |  6220ms |
|  50ms | 8772.15ms |             112.14 |  8584ms |  9042ms |
| 100ms | 13465.9ms |              86.78 | 13300ms | 13590ms |

# Pull strategy

Configuration:

- Five nodes
- Full mesh topology

Results:

| Delay |   Average | Standard deviation | Minimum | Maximum |
|-------|-----------|--------------------|---------|---------|
|  10ms |  7202.9ms |             350.78 |  6523ms | 82800ms |
|  20ms | 7476.75ms |             513.84 |  6745ms |  8837ms |
|  50ms |  7623.9ms |             432.51 |  6708ms |  8223ms |
| 100ms |  8203.9ms |             657.49 |  7202ms |  9936ms |

# Push strategy

Configuration:

- Five nodes
- Full mesh topology

Results:

| Delay |    Average | Standard deviation | Minimum | Maximum |
|-------|------------|--------------------|---------|---------|
|  10ms | 12581.65ms |             307.19 | 12099ms | 13190ms |
|  20ms | 12676.40ms |             223.39 | 12327ms | 13794ms |
|  50ms | 12777.75ms |             172.42 | 12428ms | 13044ms |
| 100ms | 12820.95ms |             288.56 | 12156ms | 13387ms |