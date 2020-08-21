Lynkia has been designed to run on the extreme edge of the network. As Lynkia is an OTP application, it can be deployed on any device running Erlang. In this tutorial, we will show you how to create a new application and load Lynkia as dependency. Then, we will show you how to deploy your application on [GRiSP](https://www.grisp.org/) boards.

# Requirements

Before starting this tutorial, you will have to install: [Erlang 22.0](https://www.erlang.org/) and [Rebar 3](https://www.rebar3.org/). There are many tutorials/guides to install these tools. We recommand you to follow the [wiki of GRiSP](https://github.com/grisp/grisp/wiki).

# Use Lynkia as a dependency

In this chapter, we will see how to use Lynkia as a dependency in your own project. With this approach, you will not be able to update the source code of Lynkia unless you add Lynkia in the `_checkouts` folder of your application (see the [documentation](https://www.rebar3.org/docs/dependencies#checkout-dependencies)).

## Step 1: Create a new application

```
rebar3 new app workshop
```

Here, you can replace `workshop` by the name of your application.

## Step 2: Add the dependencies

In `rebar.config`, add a new entry for Lynkia in the dependencies.

```
{deps, [
    {lynkia, {git, "https://github.com/lynkia/lynkia", {branch, "master"}}}
]}.
```

## Step 3: Add a configuration file

Create a new directory `config` in the root folder of your application. Then, create a new file `sys.config` in the `config` folder. The file should contain:

```
[{lynkia, [
    %% Broadcast
    {fanout, 2},
    {broadcast_ets_gc_interval, 3000},
    {broadcast_ets_ttl, 4000},
    
    %% MapReduce
    {mapreduce_broadcast_interval, 3},
    {mapreduce_gc_interval, 3000},
    {mapreduce_ttl, 4000},
    {mapreduce_max_round, 10},
    {mapreduce_max_batch_size, 10},
    {mapreduce_observer_min_timeout, 5000},
    {mapreduce_observer_max_timeout, 10000},
    {mapreduce_leader_heartbeat_delay, 1000},

    %% Task model
    {task_distribution_strategy, lynkia_pull_strategy},
    {pull_stealing_threshold, 5},
    {pull_steal_interval, 1000},
    {pull_number_of_tasks_to_steal, 100},
    {forwarding_threshold, 5},
    {task_workers, 1},
    {task_max_computation_time, 5000},
    {task_max_memory_usage, 0}
]}].
```

Then, go back to `rebar3.config` and add a `config` option in the `shell` field.

```
{shell, [
    {config, "config/sys.config"},
    {apps, [workshop]}
]}.
```

The structure of your application should look like this:

```
.
├── LICENSE
├── README.md
├── config
│   └── sys.config
├── rebar.config
└── src
    ├── workshop.app.src
    ├── workshop_app.erl
    └── workshop_sup.erl
```

## Step 4: Install the dependencies

```
rebar3 compile
```

## Step 5: Add a small example

Create a new module.

```erlang
-module(workshop_lynkia).
-include_lib("lynkia/include/lynkia.hrl").
-export([
    start/0
]).

start() ->
    lynkia:spawn(fun() ->
        timer:sleep(1000),
        42
    end, [], fun(Result) ->
        io:format("Result ~p~n", [Result])
    end).
```

## Step 6: Start the nodes

Find the local IP of your computer with `ifconfig`. The address should start with `192.168.1.X`. Then, open two different terminals.

In the first terminal, type:

```
rebar3 shell --name node1@192.168.1.X --apps workshop
```

In the second one, type:

```
rebar3 shell --name node2@192.168.1.X --apps workshop
```

Note: If you prefer to use the loopback address, replace the local IP address with `127.0.0.1`

## Step 7: Connect the nodes

To connect the nodes, you can either:

- Enter `lynkia_utils:join('node1@192.168.1.X').` on `node2`
- Enter `lynkia_utils:join('node2@192.168.1.X').` on `node1`

## Step 8: Verify that your two nodes are connected

```
lynkia_utils:members().
```

You should see something like this in your terminal:

```
{ok, ['node1@192.168.1.X', 'node2@192.168.1.X']}
```

## Step 9: Try the example

```
workshop_lynkia:start().
```

# Use Lynkia directly

In this chapter, we will see how to install Lynkia. With this approach, you will be able to update the source code of Lynkia. You will hence be able to contribute to the project.

## Step 1: Clone Lynkia

```
git clone https://github.com/lynkia/lynkia.git
```

# Deploy your application on a GRiSP board

## Step 1: Install the rebar3_grisp plugin

If you have a GRiSP board 1, you will have to install an older version of the [rebar3_grisp plugin](https://github.com/grisp/rebar3_grisp). Here, we recommand you to use the version having the hash "7b4da95". In your `rebar.config` file, you can add a new entry for the `rebar3_grisp` plugin:

```
{plugins, [
    {rebar3_grisp, {git, "https://github.com/grisp/rebar3_grisp.git", {ref, "7b4da95"}}}
]}.
```

## Step 2: Update the configuration of rebar3

In the file `rebar.config`, add a new field `grisp`:

MacOS:

```
{grisp, [
    {otp, [
        {version, "22.0"}
    ]},
    {deploy, [
    % ==========
    % Mac OS X :
    % ==========
        {pre_script, "rm -rf /Volumes/GRISP/*"},
        {destination, "/Volumes/GRISP"},
        {post_script, "diskutil unmount /Volumes/GRISP"}
    ]}
]}.
```

Linux:

```
{grisp, [
    {otp, [
        {version, "22.0"}
    ]},
    {deploy, [
    % ==========
    % Linux :
    % ==========
        {pre_script, "rm -rf /media/user/GRISP/*"},
        {destination, "/media/user/GRISP"},
        {post_script, "umount /media/user/GRISP"}
    ]}
]}.
```

## Step 3: Create the file `erl_inetrc`

Create a new directory `grisp/grisp_base/files`. Then, create the file `erl_inetrc` in the directory `files`. This file will contain all the hosts of your network. A host is represented by the line: `{host, {X,X,X,X}, ["hostname"]}`.

For each GRiSP board, add a new entry by fixing its IP adress and its hostname. Here, you will have to attribute IP addresses and hostnames manually.

**Example**:

```
{host, {169,254,16,1}, ["my_grisp_board_1"]}`.
```

## Step 4: Setup the adhoc connection

Create a new file `grisp.ini.mustache` in `./grisp/grisp_base/files`. The file should contain:

```ini
[boot]
image_path = /media/mmcsd-0-0/{{release_name}}/erts-{{erts_vsn}}/bin/beam.bin

[erlang]
args = erl.rtems -- -mode embedded -home . -pa . -root {{release_name}} -config {{release_name}}/releases/{{release_version}}/sys.config -boot {{release_name}}/releases/{{release_version}}/{{release_name}} -internal_epmd epmd_sup -kernel inetrc "./erl_inetrc" -sname {{release_name}} -setcookie MyCookie

[network]
wlan=enable
{{#env.IP}}
ip_self={{env.IP}}
{{/env.IP}}
wlan_ip_netmask=255.255.0.0
wlan_mode=adhoc
wlan_adhocname=edge
wlan_channel=6
{{#env.NAME}}
hostname={{env.NAME}}
{{/env.NAME}}
```

## Step 5: Deploy Lynkia on a GRiSP board

Insert the micro SD card of the GRiSP board in your computer and type:

```
NAME=my_grisp_board_1 IP=169.254.16.1 rebar3 grisp deploy -n workshop -v 0.1.0
```

`NAME` and `IP` have to correspond to a host added in `erl_inetrc`.

Once the deployement is complete, insert the micro SD card in your GRiSP board and (re)boot it. Re-do the step 4 for each of your boards but with a different `NAME` and `IP` for each board.

## Step 6: Connect your GRiSP boards to your computer

You can either:

- Connect your GRiSP boards to your computer via the [serial port](https://github.com/grisp/grisp/wiki/Connecting-over-Serial)
- Connect your GRiSP boards to your computer via the [WiFi](https://github.com/grisp/grisp/wiki/Connecting-over-WiFI)

## Step 7: Connect the nodes

On the terminal of the GRiSP board, type:

```
lynkia_utils:join('lynkia@my_grisp_board_X').
```

## Step 8: Verify that your nodes are connected

```
lynkia_utils:members().
```

## Step 9: Start a test

```
test:synthetic_test().
```