# Introduction to Containers

## 1. Why do we need containers?

Imagine you developed an ASP.NET Core Web API. Your application requires:

- .NET 10 Runtime.
- PostgreSQL connectivity.
- Specific environment variables.
- Application configuration.
- Required libraries.

You deploy it to another server, but that server has a different runtime, missing dependencies or different configuration. Your application fails.

This is the familiar **"It works on my machine!"** problem.

Virtual machines help by providing separate operating systems and environments, but VMs have their own overhead. Containers provide another approach.

## 2. What is a container?

A container is an isolated environment in which an application process runs with its required dependencies.

A container typically includes:

- Application code.
- Required libraries.
- Application runtime, if needed.
- Configuration defaults and supporting files.

It uses the host operating system's kernel rather than running a separate guest OS for each container.

For example, you can package an ASP.NET Core application and its .NET runtime into a container image. When you start a container from that image, the application runs in an isolated environment.

**Important:** A container is not a complete virtual computer. It is an isolated application execution environment.

## 3. Containers vs. virtual machines

### Virtual machine architecture

- Physical hardware.
- Hypervisor.
- Each VM has its own guest operating system.

### Container architecture

- Physical hardware.
- Host operating system.
- Container runtime.
- Containers with isolated execution environments.

Containers share the host kernel, while each VM runs its own guest OS.

| Feature | Virtual machine | Container |
|---|---|---|
| Operating system | Separate guest OS | Shares host kernel |
| Size | Usually larger | Usually smaller |
| Startup | Usually slower | Usually faster |
| Isolation | Virtual hardware and OS boundary | OS-level isolation |
| Resource usage | More overhead | Less overhead |
| Portability | Depends on VM compatibility | Depends on image and host compatibility |
| Typical use | Full OS environments | Application workloads |

These are general characteristics, not absolute performance guarantees.

## 4. How can multiple containers run on one machine?

Imagine your laptop has Windows 11, 16 GB RAM and 8 CPU cores. You want to run three applications:

1. ASP.NET Core API.
2. Redis.
3. PostgreSQL.

With containers, you can run a separate container for each service. Each container has its own isolated process environment, while the containers share the underlying kernel.

On Docker Desktop for Windows, Linux containers run inside a lightweight Linux VM. Windows containers use Windows container technology and have different compatibility requirements.

## 5. What does a container actually contain?

Suppose your application is called `LearningApi`. A container image might contain:

```text
LearningApi Image
|
+-- .NET Runtime
+-- Application Files
|   +-- LearningApi.dll
|   +-- appsettings.json
|   +-- Other Dependencies
+-- Required Libraries
```

When you create a container from this image, Docker starts the configured application process.

An **image** is the packaged template; a **container** is a running or created instance of that image. Images and containers are covered in more detail later.

## 6. Why are containers lightweight?

Containers do not each need a separate guest operating system.

With VMs, each VM runs its own guest OS. With containers, application processes share the host kernel. This reduces duplicated OS overhead.

Containers still consume CPU, RAM and disk. They are not resource-free.

## 7. What problems do containers help solve?

| Traditional problem | Container benefit |
|---|---|
| Different runtime versions | Package the required runtime with the application |
| Missing dependencies | Package application dependencies |
| Environment inconsistency | Use reproducible image-based deployments |
| Difficult deployment | Deliver standardized images |
| Application conflicts | Use isolated execution environments |
| Manual scaling | Start additional container instances |

Containers make deployment more consistent, but they do not automatically solve database bottlenecks, poor application design, security issues or distributed state.

## 8. Example: ASP.NET Core, Redis and PostgreSQL

Consider a small e-commerce application:

- **ASP.NET Core Web API** handles HTTP requests and business logic.
- **Redis** stores cache data.
- **PostgreSQL** stores persistent data.

These can run as separate containers and communicate over a container network.

Running the services separately can provide:

- Independent deployment and upgrades.
- Independent scaling and restarts.
- Separate configuration.
- Clear separation of responsibilities.

Container images can package each service's required runtime and dependencies, reducing dependency conflicts. Containers do not remove the need to manage compatible images, application configuration, network connectivity, persistent storage, security or resource limits.

This architecture can later be built using Docker Compose.

## 9. Common misconceptions

### Misconception 1: A container is a lightweight VM

Not exactly. A container is an isolated process environment that shares the host kernel. A VM virtualizes hardware and runs its own guest OS.

### Misconception 2: Containers always run on every operating system

No. Container images must be compatible with the host kernel and architecture. Docker Desktop provides virtualization to run Linux containers on Windows and macOS.

### Misconception 3: Containers are automatically secure

No. Containers provide isolation, but poor permissions, vulnerable images, exposed ports and excessive privileges can create security risks.

### Misconception 4: One container must run only one process

Not strictly. A common best practice is to run one primary application or service per container, but additional processes can exist.

## 10. Knowledge assessment

Try answering these in your own words:

1. What is a container?
2. Why are containers generally lighter than virtual machines?
3. If three Linux containers run on one Linux host, how many host kernels do they normally share?
4. Why might you run an ASP.NET Core API, Redis and PostgreSQL in three separate containers?
5. Is a container the same as a virtual machine? Explain the key difference.

When running multiple services as containers, remember that images can package service-specific dependencies, but you still need to manage compatible hosts, configuration, networking, data persistence and security.

## 11. Interview questions

1. What is a container?
2. Why are containers lightweight compared with VMs?
3. What is the main difference between a VM and a container?
4. Do containers have their own operating system kernel?
5. Can multiple containers run on the same machine?
6. What is the difference between a container image and a container?
7. Does containerization automatically make an application secure?
