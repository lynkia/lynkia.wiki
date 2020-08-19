# Benchmarks

## Task model

Configuration:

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

- Number of tasks: 100

## One node

| Delay | Average | Standard deviation | Minimum | Maximum |
|-------|---------|--------------------|---------|---------|
|  10ms | 4971.05 |                 47 |    4912 |    5083 |
|  20ms |    5858 |             151.75 |    5676 |    6220 |
|  50ms | 8772.15 |             112.14 |    8584 |    9042 |
| 100ms | 13465.9 |              86.78 |   13300 |   13590 |

## Pull strategy

Configuration:

- Five nodes
- Full mesh topology

Results:

| Delay | Average | Standard deviation | Minimum | Maximum |
|-------|---------|--------------------|---------|---------|
|  10ms |  7202.9 |             350.78 |    6523 |   82800 |
|  20ms | 7476.75 |             513.84 |    6745 |    8837 |
|  50ms |  7623.9 |             432.51 |    6708 |    8223 |
| 100ms |  8203.9 |             657.49 |    7202 |    9936 |

## Push strategy

Configuration:

- Five nodes
- Full mesh topology

Results:

| Delay |  Average | Standard deviation | Minimum | Maximum |
|-------|----------|--------------------|---------|---------|
|  10ms | 12581.65 |             307.19 |   12099 |   13190 |
|  20ms | 12676.40 |             223.39 |   12327 |   13794 |
|  50ms | 12777.75 |             172.42 |   12428 |   13044 |
| 100ms | 12820.95 |             288.56 |   12156 |   13387 |