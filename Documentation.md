# Use Lynkia

Lynkia provides two main features: A MapReduce algorithm that will allow the nodes to aggregate data and a task model that will allow the nodes to distribute their workload.

## MapReduce

```erlang
Adapters = [
    {lynkia_mapreduce_adapter_csv, [
        {"dataset/test.csv", fun(Tuple) ->
            case Tuple of #{
                temperature := Temperature,
                country := Country
            } -> [{Country, erlang:list_to_integer(Temperature)}];
            _ -> [] end
        end}
    ]}
],

Reduce = fun(Key, Values) ->
    [{Key, lists:max(Values)}]
end,

lynkia:mapreduce(Adapters, Reduce, fun(Result) ->
    case Result of {ok, Pairs} ->
        io:format("Pairs=~p~n", [Pairs])
    end
end).
```

## Task model

### Asynchronous call

```erlang
lynkia:spawn(fun() ->
    timer:sleep(1000),
    42
end, [], fun(Result) ->
    io:format("Result ~p~n", [Result]) % Print "Result 42"
end).
```

### Synchronous call

```erlang
Result = lynkia:spawn(fun() ->
    timer:sleep(1000),
    42
end, []),
io:format("Result ~p~n", [Result]). % Print "Result 42"
```

# Configure Lynkia

Lynkia uses a lot of constants. These constants are defined in the configuration file.

## Broadcast

- `fanout`: Lynkia uses a gossip protocol to broadcast messages. In this protocol, the node will select `k` neighboring nodes at random and send them the message to broadcast. By changing this parameter, you can change `k`.
- `broadcast_ets_gc_interval`: To avoid re-broadcasting the same messages, Lynkia will cache the messages that have been broadcasted. To free the memory, Lynkia uses a garbage collector. By changing this parameter, you can change the frequency of the garbage collector. If you set this parameter to `x`, the garbage collector will be triggered at most once every `x` miliseconds.
- `broadcast_ets_ttl`: Time to live in milliseconds of the broadcasted messages cached. If you set the parameter to `x`, the message will be kept in cache at least `x` miliseconds.

## MapReduce

- `mapreduce_broadcast_interval`: To improve the scalability of the system, it might be a good idea not to broadcast a checkpoint at the end of each round. If you set this parameter to `x`, the leader will broadcast a new checkpoint every `x` round. The larger `x` is, the more likely the node will be to lose progression.
- `mapreduce_gc_interval`: Lynkia will store temporarly the result of the MapReduce. By changing this parameter, you can change the frequency of the garbage collector. If you set this parameter to `x`, the garbage collector will be triggered at most once every `x` miliseconds.
- `mapreduce_ttl`: Time to live in milliseconds of the result cached. If you set this parameter to `x`, the result will be kept in cache at least `x` miliseconds.
- `mapreduce_max_round`: Maximum number of rounds. If you set this parameter to `x`, the leader will not be allowed to perform more than `x` rounds.
- `mapreduce_max_batch_size`: Maximum batch size. During the shuffle phase, the leader will create batches of a given capacity. If you set this parameter to `x`, the leader will form batches of size `x` (at most).
- `mapreduce_observer_min_timeout`: Each observer will maintain a timer that will be reseted whenever the leader sends a new message. If the timer expires, the node will take the lead and resume the MapReduce from the last checkpoint. The delay of the timer will be generated randomly. This parameter will set the lower bound of the delay.
- `mapreduce_observer_max_timeout`: The parameter will fix the upper bound of the delay (see `mapreduce_observer_min_timeout`).
- `mapreduce_leader_heartbeat_delay`: When the leader is alive, the node will send heartbeat messages to prevent the other nodes to become a leader. If you set this parameter to `x`, the leader will send a heartbeat message every `x` miliseconds.

## Task model

- `task_distribution_strategy`: Forwarding strategy used by the node. If you set this parameter to `x`, the node will use the module `x`.
- `fowarding threshold`: A node start to forward tasks if the number of tasks exceeds this threshold.
- `task_workers`: Maximum number of tasks that can be executed concurrently. If you set this parameter to `x`, the node will be able to execute `x` tasks concurrently.
- `task_max_computation_time`: Maximum computation time of a task in milliseconds. If you set this parameter to `x`, the task can not take more than `x` miliseconds to complete. If the task exceeds that delay, the task will be killed.
- `task_max_memory_usage`: Maximum amount of memory that a task can use. If the tasks use more memory, the task will be killed.

## Pull strategy

- `pull_stealing_threshold`: When the number of tasks is lower than this threshold, the daemon process of the node will steal tasks to its neighbors. This option fixes this threshold.
- `pull_steal_interval`: When the number of tasks is lower than `pull_stealing_threshold`, the daemon process of the node will steal tasks to its neighbors. This option fixes the interval between two `steal` messages.
- `pull_number_of_tasks_to_steal`: Maximum number of tasks to steal at each `steal` message.

# Extend Lynkia

Lynkia decouples the logic of the forwarding strategy from the core of the task model. By changing the configuration file, you can easly change the forwarding strategy.

- `lynkia_push_strategy`
- `lynkia_pull_strategy`

## Create a new forwarding strategy

### Events

```erlang
-record(lynkia_spawn_add_event, {
  id :: any(),
  target :: term(),
  queue :: tasks | running | forwarded
}).
```

- `tasks`: The task has been scheduled
- `running`: The task is running
- `forwarded`: The task has been forwarded 

```erlang
-record(lynkia_spawn_remove_event, {
  id :: any(),
  from :: term(),
  reason :: return | kill,
  queue :: tasks | running | forwarded
}).
```

## Create a new adapter

To create a new adapter, you will have to create a new module that expose the `on/1` function. This function will be called whenever a task has been started, completed, forwarded or discarded.

```erlang
-module(my_forwarding_strategy).
-behaviour(gen_server).
-include("lynkia.hrl").

-export([
    init/1,
    start_link/0,
    handle_cast/2,
    handle_call/3,
    handle_info/2,
    terminate/2
]).

-export([
    on/1,
    debug/0
]).

start_link() ->
    gen_server:start_link({local, ?MODULE}, ?MODULE, [], []).

init([]) ->
    % Init your initial state here
    {ok, #{}}.

% Events :

handle_cast({on, #lynkia_spawn_add_event{} = Event}, State) ->
    % Add your logic here...
    {noreply, State};

handle_cast({on, #lynkia_spawn_remove_event{} = Event}, State) ->
    % Add your logic here...
    {noreply, State};

handle_cast(_Message, State) ->
    {noreply, State}.

handle_call(_Request, _From, State) ->
    {noreply, State}.

handle_info(_Info, State) ->
    {noreply, State}.

terminate(_Reason, _State) ->
    ok.

% API:

on(Event) ->
    gen_server:cast(?MODULE, {on, Event}).
```

To use this new forwarding strategy, you will have to update the configuration file as follow:

```
{lynkia, [
    % ...
    {task_distribution_strategy, my_forwarding_strategy},
    % ...
]}
```