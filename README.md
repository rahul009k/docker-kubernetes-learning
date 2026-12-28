# Docker to Kubernetes: topic-wise roadmap

Follow the topics in order and go at your own pace. Move on when you can do what is listed under **You can**. Practice uses a small Order API and Notification API in ASP.NET Core.

## 1. Container fundamentals

**You will learn:** why Docker exists; problems with traditional deployment; containerisation, its benefits, limits and uses; virtual machines, hypervisors (Type 1 and 2) and how they compare with containers; Docker Client, Daemon, Engine, REST API, Registry and Docker Hub; namespaces, cgroups, the container filesystem, the shared kernel, security boundaries and WSL2.

**Practise:** install Docker Desktop and run your first container.

**You can:** explain what happens after `docker run`, and when to choose a VM.

## 2. Installation and CLI

**You will learn:** Desktop and Engine setup, WSL2, Linux vs Windows containers; `version`, `info`, `help`, `pull`, `images`, `ps`, `run`, `create`, `start`, `stop`, `restart`, `pause`, `unpause`, `rm`, `rmi`; lifecycle, detached and interactive modes, ports, `logs`, `inspect`, `exec`, `stats`, exit codes.

**Practise:** run and manage several Nginx containers.

**You can:** find out why a container stopped.

## 3. Images and Dockerfiles

**You will learn:** layers, manifests, tags, IDs, base and official images, registries; `FROM`, `WORKDIR`, `COPY`, `ADD`, `RUN`, `CMD`, `ENTRYPOINT`, `ENV`, `ARG`, `EXPOSE`, `USER`, `LABEL`, `VOLUME`, `HEALTHCHECK`, `SHELL`, `STOPSIGNAL`; build context, naming, `.dockerignore`, build errors.

**Practise:** build images for Nginx and the Order API.

**You can:** write a Dockerfile from scratch and explain each line.

## 4. Caching and image optimisation

**You will learn:** layer caching and invalidation; BuildKit, parallel builds, cache, secret and SSH mounts, external cache; multi-stage builds, SDK vs runtime images, NuGet and Node caching; cache inspection, pruning, export and import.

**Practise:** change different files and measure the rebuild time.

**You can:** make an image smaller and a build faster.

## 5. Storage

**You will learn:** writable layer, overlay filesystem, persistence; named and anonymous volumes, bind mounts, tmpfs, drivers, mount propagation; backup, restore and cleanup; storage for SQL Server, PostgreSQL, Redis, RabbitMQ and MinIO.

**Practise:** recreate a database container and keep its data.

**You can:** choose the right storage type and restore a backup.

## 6. Networking

**You will learn:** IP, subnets, DNS, TCP, UDP, ports, NAT; default and user-defined bridge, host, none, overlay, macvlan; service discovery, aliases, port publishing, isolation; refused connections, port conflicts, DNS failures, firewalls.

**Practise:** connect three containers on a custom network.

**You can:** debug two containers that cannot reach each other.

## 7. Docker Compose

**You will learn:** services, YAML, builds, ports, variables, `.env`, volumes, networks, restart policies, dependencies, health checks, profiles, secrets; `up`, `down`, `build`, `pull`, `ps`, `logs`, `exec`, `restart`, `config`; override files, scaling, resource settings.

**Practise:** run the API and database from one file.

**You can:** start a whole application with one command.

## 8. Redis and distributed caching

**You will learn:** hits, misses, eviction, in-memory vs distributed caching; Redis data types and persistence; TTL, cache-aside, read-through, write-through, write-behind, stampede, penetration, consistency; StackExchange.Redis, `IDistributedCache`, serialisation, key design, monitoring, security.

**Practise:** cache the Order API’s reads.

**You can:** choose a caching pattern and keep data correct.

## 9. RabbitMQ fundamentals

**You will learn:** synchronous vs asynchronous communication; brokers, producers, consumers, queues, publish-subscribe; virtual hosts, connections, channels, bindings, routing keys; direct, fanout, topic, headers and default exchanges; the management UI.

**Practise:** send an order event between the two APIs.

**You can:** design which messages go to which queue.

## 10. Advanced RabbitMQ

**You will learn:** ACK, NACK, reject, requeue, durable queues, persistent messages, publisher confirms, prefetch; retries, dead-letter queues, poison and duplicate messages, idempotency; competing consumers, ordering, priority and quorum queues, back pressure; RabbitMQ.Client, MassTransit, outbox and inbox.

**Practise:** make a consumer fail, retry it and dead-letter the message.

**You can:** handle failures without losing or repeating work.

## 11. Microservices

**You will learn:** monolith vs microservices, service boundaries, database per service; REST, messaging, service discovery, API gateways; partial failures, eventual consistency, sagas, outbox, observability; health checks and logging.

**Practise:** give each API its own container and database.

**You can:** explain what happens when one service is down.

## 12. Security, registry and monitoring

**You will learn:** non-root users, least privilege, capabilities, secrets, image scanning; Docker Hub and private registries, versioning and tagging; logs, stats, Prometheus, Grafana, alerts; restart policies, limits, backup and deployment.

**Practise:** scan your images and push versioned tags from a CI pipeline.

**You can:** ship a safe image and watch it run.

## 13. Kubernetes fundamentals

**You will learn:** orchestration; control plane, worker nodes, API server, etcd, scheduler, controller manager, kubelet, kube-proxy, CRI; `kubectl`, Minikube, Kind, YAML; Pods, ReplicaSets, Deployments, namespaces, labels, selectors, annotations.

**Practise:** deploy Nginx on a local cluster.

**You can:** explain how a deleted Pod comes back.

## 14. Workloads and configuration

**You will learn:** Pod lifecycle, rolling updates, rollbacks, scaling, Jobs, CronJobs, DaemonSets, StatefulSets; ClusterIP, NodePort, LoadBalancer, DNS, Ingress, Network Policies; ConfigMaps, Secrets, service accounts, requests and limits.

**Practise:** run several replicas behind a Service.

**You can:** release a new version and roll it back.

## 15. Kubernetes storage and networking

**You will learn:** `emptyDir`, `hostPath`, persistent volumes and claims, StorageClasses, access modes, reclaim policies, snapshots; Ingress rules, TLS, CNI, load balancing; running databases, Redis and RabbitMQ.

**Practise:** deploy a database with a persistent volume claim.

**You can:** restart a stateful service without losing data.

## 16. Production and Helm

**You will learn:** autoscaling, disruption budgets, quotas, affinity, taints and tolerations; RBAC, security contexts, Pod security standards; Helm charts, values, templates and releases; monitoring, rolling, blue-green and canary deployment, CI/CD, disaster recovery.

**Practise:** deploy the whole application with Helm.

**You can:** upgrade, troubleshoot and roll back a release.
