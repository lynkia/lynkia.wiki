# Getting started

Lynkia has been design to run on the extreme edge of the network. As Lynkia is an OTP application, it can be deployed on any device running Erlang. In this tutorial, we will show you how to run the library on your computer. Then, we will show you how to deploy the library on [GRiSP](https://www.grisp.org/) boards.

## Requirements

Before starting this tutorial, you will have to install: [Erlang](https://www.erlang.org/), [Rebar 3](https://www.rebar3.org/) and [GRiSP Rebar 3 plugin](https://github.com/grisp/rebar3_grisp). There are many tutorials/guides to install these tools. We recommand you to follow the [wiki of GRiSP](https://github.com/grisp/grisp/wiki).

## Run locally

### Step 1: Start the nodes.

Find the local IP of your computer (`192.168.1.X`) then open two different terminals.

In the first terminal, type:

```
rebar3 shell --name lynkia1@192.168.1.X --apps lynkia
```

In the second one, type:

```
rebar3 shell --name lynkia2@192.168.1.X --apps lynkia
```

Note: If you prefer to use the loopback address, replace the local IP address with `127.0.0.1`

### Step 2: Connect the nodes

You can either:

- Enter `lynkia_utils:join('lynkia1@192.168.1.X').` on `lynkia2`
- Enter `lynkia_utils:join('lynkia2@192.168.1.X').` on `lynkia1`

### Step 3: Verify that your two nodes are connected

```
lynkia_utils:members().
```

### Step 4: Start an example

```
test:synthetic_test()
```

## Deploy on GRiSP boards

### Step 1: Modify `rebar.config` file

Modify the `deploy` option.

MacOS:

```
{deploy, [
% ==========
% Mac OS X :
% ==========
    {pre_script, "rm -rf /Volumes/GRISP/*"},
    {destination, "/Volumes/GRISP"},
    {post_script, "diskutil unmount /Volumes/GRISP"}
]}
```

Linux:

```
{deploy, [
% ==========
% Linux :
% ==========
    {pre_script, "rm -rf /media/user/GRISP/*"},
    {destination, "/media/user/GRISP"},
    {post_script, "umount /media/user/GRISP"}
]}
```

### Step 2: Modify `lynkia/grisp/grisp_base/files/erl_inetrc`

This file contains all the hosts of your network. A host is represented by the line: `{host, {X,X,X,X}, ["hostname"]}`.

For each GRiSP board, add a new entry by fixing its IP adress and its hostname. 

Example: `{host, {169,254,16,1}, ["my_grisp_board_1"]}`.

### Step 3: Deploy Lynkia on boards:

Insert the microSD card of the GRiSP board in your computer and type:

```
NAME=my_grisp_board_1 IP=169.254.16.1 rebar3 grisp deploy -n lynkia -v 0.1.0
```

`NAME` and `IP` have to correspond to a host added in `erl_inetrc`.

Once the deployement is complete, insert the microSD card in your GRiSP board and (re)boot it. Re-do the step 3 for each of your boards but with a different `NAME` and `IP` for each board.

### Step 4: Connect your GRiSP boards to your computer

Connect your GRiSP boards to your computer via the [serial port](https://github.com/grisp/grisp/wiki/Connecting-over-Serial)

Connect your GRiSP boards to your computer via the [WiFi](https://github.com/grisp/grisp/wiki/Connecting-over-WiFI)

### Step 5: Connect the nodes

```
lynkia_utils:join('lynkia@my_grisp_board_X').
```

This function allow to connect manually the nodes to each others.

### Step 6: Verify that your nodes are connected

```
lynkia_utils:members().
```

### Step 7: Start a test
```
test:synthetic_test().
```