# H-Containers

Edge computing is a recent computing paradigm that brings cloud services closer to the client. Among other features, edge computing offers extremely low client/server latencies. In order to consistently provide such low latencies, services need to run on edge nodes that are physically as close as possible to the clients. Thus, when a client changes physical location, a service should migrate between edge nodes to maintain proximity. Differently from data centers, edge nodes are often built with CPUs of different Instruction Set Architectures (ISA). Thus, a service that is natively compiled for one ISA cannot migrate to another, which hinders migration to the closest node. 

![](imgs/hcontainer-concept.png)

H-Containers enable the migration of containerized application, natively compiled, across compute nodes featuring CPUs of different ISAs. H-Containers advance the state-of-the-art on heterogeneous-ISA migration systems on the following aspects:

* High compatibility. No source code or compiler toolchain modifications are needed.
* Easy deployability. H-Containers are fully implemented in user space, without any OS or hypervisor dependencies. 
* Greater application support. H-Containers can migrate server applications and dynamically linked binaries. 

H-Containers target Linux, adopts LLVM, extends CRIU, and integrates with Docker. Experimental studies reveal that H-Containers add very little overhead during program execution and between 10ms and 100ms during execution migration. In real-world scenarios, H-Containers increase throughput – e.g., up to 94% increase in Redis throughput on heterogenous-ISA platforms. 

## Architecture

H-Containers consists of a compiler toolchain based on [LLVM](https://github.com/llvm/llvm-project) and [mcsema](https://github.com/trailofbits/mcsema), as well as a redesigned version of the [CRIU tool](https://github.com/checkpoint-restore/criu). Additionally, H-Container comes with Docker support. Finally, H-Container's main technology that enables migration among heterogeneous-ISA machines comes from the [Popcorn Project](www.popcornlinux.org).

H-Containers requires the user to first prepare all the application binaries that make up a Linux container to be able to migrate across heterogeneous-ISA machines, this is provided by the compiler toolchain. The redesigned version of the CRIU tool is able to stop the binary on a machine of an ISA, and restart it on a machine of a different ISA. In this way, H-Container provides checkpoint restart of containerized applications across machines of diverse ISA. At the moment we only support ARM 64bit and x86 64bit. Notwithstanding, CRIU's live migration capabilities are also supported.

## Compiler Toolchain

H-Containers' compiler toolchain doesn't need the source code to create binaries that can migrate between machines of diverse ISA. This is achieved by decompiling the entire application into assembly language and then lifting it back to LLVM IR. This step is called "decompiler" and depicted in the following picture. H-Containers decompiler uses mcsema. When the code is in LLVM IR H-Containers uses a modified version of Popcorn compiler framework, including a new musl libc version, to generate binaries that can migrate among machines of a different ISA. This is the "compiler" step in the figure. If the source code is available only the "compiler" step is needed.

![](imgs/hcontainer-compiler.png)

## Heterogeneous CRIU

CRIU enables checkpoint and restart among machines with the same CPU. Heterogeneous CRIU extends CRIU to enable migration across ARM and x86 and the contrary. In the following picture a container with 3 applications is depicted. Differently from CRIU, we use a new tool to freeze the applications in the container that we call Popcorn-notify ("notify" in the picture). When the applications are frozen, we take a checkpoint by using standard CRIU, which outputs a set of image files. These files are transformed by our modified CRIU from one ISA format (blue) to the other (yellow), and transferred to another machine where they will be restored with vanilla CRIU.

![](imgs/hcontainer-criu.png)

## Repos Organization

### Core Components
* Popcorn Compiler “criu” branch https://github.com/systems-nuts/popcorn-compiler/tree/criu
    + How to start https://github.com/systems-nuts/popcorn-compiler/blob/master/README
* CRIU, two different branches based on the usage, for Docker “heterogeneous-simplified” is recommended
    + https://github.com/systems-nuts/criu-het/tree/crit-in-criu (default branch)
    + https://github.com/systems-nuts/criu-het/tree/heterogeneous-simplified
    + How to start https://github.com/systems-nuts/criu-het/wiki
* Docker scripts and demo https://github.com/systems-nuts/hcontainer-docker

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

Follow the steps described in https://github.com/systems-nuts/hcontainer-docker or in https://github.com/systems-nuts/hcontainer-tutorial to test H-Container with Docker on Amazon AWS. This version doesn't require mcsema.

# Contacts

Please contact Antonio Barbalace abarbala@ed.ac.uk

If a H-Containers team member, please use the **github discussion board**
