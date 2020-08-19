# Documentation

## Use Lynkia

### MapReduce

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
        ?PRINT("Pairs=~p~n", [Pairs])
    end
end).
```

### Task model

#### Asynchronous call

```erlang
lynkia:spawn(fun() ->
    timer:sleep(1000),
    42
end, [], fun(Result) ->
    io:format("Result ~p~n", [Result]) % Print "Result 42"
end)
```

#### Synchronous call

```erlang
Result = lynkia:spawn(fun() ->
    timer:sleep(1000),
    42
end, []),
io:format("Result ~p~n", [Result]) % Print "Result 42"
```

## Configure Lynkia

Lynkia uses a lot of constants. These constants are defined in the configuration file.

### Broadcast

- `fanout`
- `broadcast_ets_gc_interval`
- `broadcast_ets_ttl`

### MapReduce

- `mapreduce_broadcast_interval`
- `mapreduce_gc_interval`
- `mapreduce_ttl`
- `mapreduce_max_round`
- `mapreduce_max_batch_size`
- `mapreduce_round_timeout`
- `mapreduce_observer_min_timeout`
- `mapreduce_observer_max_timeout`
- `mapreduce_leader_heartbeat_delay`

### Task model

- `task_distribution_strategy`
- `pull_stealing_threshold`
- `pull_steal_interval`
- `pull_number_of_tasks_to_steal`
- `fowarding threshold`
- `task_workers`
- `task_max_computation_time`
- `task_max_memory_usage`

## Extend Lynkia

Lynkia decouples the logic of the forwarding strategy from the core of the task model. By changing the configuration file, you can easly change the forwarding strategy.

- `lynkia_push_strategy`
- `lynkia_pull_strategy`

### Create a new forwarding strategy

#### Events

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

### Create a new adapter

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