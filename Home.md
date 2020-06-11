# H-Containers

Edge computing is a recent computing paradigm that brings cloud services closer to the client. Among other features, edge computing offers extremely low client/server latencies. In order to consistently provide such low latencies, services need to run on edge nodes that are physically as close as possible to the clients. Thus, when a client changes physical location, a service should migrate between edge nodes to maintain proximity. Differently from data centers, edge nodes are often built with CPUs of different Instruction Set Architectures (ISA). Thus, a service that is natively compiled for one ISA cannot migrate to another, which hinders migration to the closest node. 

## Repos Organization

### Core Components
* Popcorn Compiler “criu” branch https://github.com/systems-nuts/popcorn-compiler/tree/criu
    + How to start https://github.com/systems-nuts/popcorn-compiler/blob/master/README
* CRIU, two different branches based on the usage, for Docker “heterogeneous-simplified” is recommended
    + https://github.com/systems-nuts/criu-het/tree/crit-in-criu (default branch)
    + https://github.com/systems-nuts/criu-het/tree/heterogeneous-simplified
    + How to start https://github.com/systems-nuts/criu-het/wiki
* Docker scripts and demo https://github.com/systems-nuts/hcontainer-tutorial

### Microbenchmarks
* https://github.com/systems-nuts/hcontainer-benchmark
* https://github.com/systems-nuts/hcontainer-micro_benchmark_script

### Benchmarks
* https://github.com/systems-nuts/hcontainer-nginx
* https://github.com/systems-nuts/hcontainer-game
* https://github.com/systems-nuts/hcontainer-gzip
* https://github.com/systems-nuts/hcontainer-redis
* https://github.com/systems-nuts/hcontainer-lighttpd
* https://github.com/systems-nuts/hcontainer-testscript

### Note
* We don't support mcsema at the moment due to fundamental changes in their repos

# Where to start?

Follow the steps described at [[Start | Start]]  to test H-Container with Docker on Amazon AWS. This version doesn't require mcsema. 

# Contacts

Please contact Antonio Barbalace abarbala@ed.ac.uk

If a H-Containers team member, please use the **github discussion board**
