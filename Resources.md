## Hostgroups

### List Hostgroups

    qconf -shgrpl

### Show Hostgroup

    qconf -shgrp @mesa

### Create Hostgroup

Using the qconf utility, create a new hostgroup named "@mesa". The utility will then open the default EDITOR, presenting a config file.

    qconf -ahgrp @mesa

Example of a hostgroup configuration:

    group_name @mesa
    hostlist compute-0-0.brain.local compute-0-1.brain.local compute-0-2.brain.local

### Modify Hostgroup

    qconf -mhgrp @mesa

### Delete Hostgroup

    qconf -dhgrp @test

## Queues

### Disable Queue

    qmod -d all.q

### Enable Queue

    qmod -e all.q

## Monitoring