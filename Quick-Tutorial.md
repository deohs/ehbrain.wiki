This quick tutorial aims provide an overview of the complete process from connecting to Brain, to having an application running on it. For this tutorial, we'll be using R and R Studio, as they are commonly used applications among Brain's userbase.

## Requirements

For this tutorial you'll need the following:

* An account on Brain
* X2Go Client installed on your computer

## Connecting

For connecting via X2Go, please see the [Connecting](https://github.com/deohs/ehbrain/wiki/Connecting-to-Brain#x2go) page.

Once connected, you should be presented with an IceWM desktop environment. IceWM provides an interface that is similar to Windows 98 or Windows 2000. If you don't see a desktop environment, please double-check your connection settings.

## Starting an Interactive Session

When working on Brain, it's important to consider the size of your dataset, and the number of computing cores needed. Unlike other systems, with Brain, you have to ask the scheduler (Grid Engine) for an allocation of resources. The scheduler uses that allocation request to find a computing node with the available capacity to meet your need. For this demonstration, we'll assume the dataset is about 4GB in size, and is limited to a single core of computing power.

**NOTE:** A single core of computing power is equivalent to 2 hyperthreads, or 2 vCPUs. On Brain, this will be referred to as 2 slots of computing capacity (a slot is 1 hyperthread, and approximately 8GB RAM).

1. From within the IceWM desktop environment, click on the application menu (lower left corner, has a CentOS logo)
2. Navigate the menu to Programs > System Tools > Terminal

## Launching R and R Studio