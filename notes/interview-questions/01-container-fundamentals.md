# Container Fundamentals Interview Questions

## Topic 1.1 - Traditional Application Deployment

### Q1. What is application deployment?

Making an application available in a target environment so users or other systems can access it.

### Q2. Why can an application work locally but fail in production?

Because the environments may have different runtimes, dependencies, configurations, permissions, operating systems or network settings.

### Q3. What is vertical scaling?

Increasing the CPU, RAM or other resources of an existing server.

### Q4. What is horizontal scaling?

Adding more application instances or servers to distribute workload.

### Q5. What is the difference between vertical and horizontal scaling?

Vertical scaling upgrades one machine. Horizontal scaling adds more machines or application instances.

### Q6. Why is horizontal scaling useful?

It can increase capacity and improve availability by distributing requests across multiple instances.

### Q7. What problems can occur when horizontally scaling an API?

Shared state, session management, database bottlenecks, load balancing, configuration and monitoring.

## Topic 1.2 - Understanding Virtual Machines

### Q1. What is a virtual machine?

A software-based computer that runs its own operating system and applications using virtualized hardware.

### Q2. What is a hypervisor?

A platform that creates and manages virtual machines and allocates hardware resources.

### Q3. What is the difference between a host OS and guest OS?

The host OS runs on the physical computer in hosted virtualization. The guest OS runs inside a virtual machine.

### Q4. What are Type 1 and Type 2 hypervisors?

- Type 1 runs directly on physical hardware.
- Type 2 runs on top of a host operating system.

### Q5. Why are VMs resource-intensive compared with containers?

Each VM runs a separate guest operating system, which requires additional memory, storage and processing resources.

### Q6. Can Windows and Linux run on the same physical server using VMs?

Yes. A compatible hypervisor can host VMs running different guest operating systems.

## Topic 1.3 - Introduction to Containers

### Q1. What is a container?

A container is an isolated execution environment in which an application process runs with its required dependencies while sharing the host operating system's kernel.

### Q2. Why are containers generally lighter than virtual machines?

Containers share the host kernel instead of each running a separate guest operating system, reducing duplicated OS overhead. Containers still use CPU, memory and storage.

### Q3. What is the main architectural difference between a VM and a container?

A VM virtualizes hardware and runs its own guest OS. A container uses OS-level isolation and shares the host kernel.

### Q4. Do containers have their own operating system kernel?

Normally, no. Containers running on a host share its kernel. A VM, in contrast, runs a guest OS with its own kernel.

### Q5. If three Linux containers run on one Linux host, how many host kernels do they normally share?

They normally share one host kernel.

### Q6. Can multiple containers run on the same machine?

Yes. A container runtime can run multiple isolated application processes on one host. The containers share the host kernel while keeping separate execution environments.

### Q7. Why might an ASP.NET Core API, Redis and PostgreSQL run in separate containers?

They are separate services with different responsibilities. Separate containers can make deployment, configuration, upgrades, restarts and scaling independent. They still need compatible images, network connectivity, persistent storage where required, and appropriate security and resource configuration.

### Q8. What is the difference between a container image and a container?

An image is a packaged template. A container is a created or running instance of that image.

### Q9. Does containerization automatically make an application secure?

No. Security still depends on practices such as using trusted and updated images, limiting privileges, managing secrets and exposing only necessary ports.

### Q10. Do containers run on every operating system without compatibility concerns?

No. Images must be compatible with the host kernel and architecture. Docker Desktop uses virtualization to provide a Linux environment for Linux containers on Windows and macOS.

### Q11. Does each container have to run exactly one process?

No. A common best practice is one primary application or service per container, but a container can run additional processes.
