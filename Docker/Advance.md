# Advanced Docker

**1. How does Docker ensure images are immutable?**

**Answer :**

Docker images are built from layers. Once created, each layer is read-only, so starting a container cannot change the image it uses. Docker adds a separate writable layer on top of the image layers for each container.

When a container changes a file from the image, Docker uses **copy-on-write**: it copies the file into that container's writable layer and changes the copy. New files are also stored in this layer. The original file in the image remains untouched. If another container starts from the same image, it gets its own writable layer and still sees the original image contents.

To keep changes as an image, Docker creates a **new image** with additional layer(s), for example through a new build or `docker commit`. The existing image layers are not edited.

![Docker image layers stay read-only while each container writes to its own layer](images/image-immutability.svg)

**2. What is the difference between Docker’s bridge network and host network?**

**Answer :**

With a **bridge network**, a container has its own network namespace and a private IP address on a virtual network. Containers attached to the same user-defined bridge can communicate with each other by container name. To make a service reachable from outside the Docker host, you normally publish a port, such as `-p 8080:80` (host port 8080 to container port 80). Bridge networking is a good choice when containers need network isolation or different port mappings.

With **host networking**, the container shares the host's network namespace instead of getting a separate container IP address. Its service binds directly to a host port, so port publishing with `-p` has no effect. This removes the bridge's network address translation overhead and can help workloads that need low latency or use many ports. The trade-offs are less network isolation and possible port conflicts with other services on the host.

![Bridge networking maps a host port to a container on a private network, while host networking uses the host network directly](images/bridge-vs-host-network.svg)

**3. What happens to the data in a container when the container is deleted?**

**Answer :**

Files written inside a container normally go into that container's **writable layer**. Stopping or restarting the container keeps this layer, but removing the container deletes it. A new container created from the same image starts with a new writable layer, so it does not recover those changes.

Data stored in a **volume** or **bind mount** lives outside the container's writable layer and can remain available after the container is removed. Use a named volume, for example, for database files that must survive container replacement. A bind mount stores the files at a chosen path on the host. Note that anonymous volumes can be removed along with a container when using `docker rm -v` or `docker run --rm`.

![Removing a container deletes its writable layer while data in a named volume or bind mount remains](images/container-data-after-removal.svg)

**4. What are Docker namespaces, and how do they work?**

**Answer :**

Linux **namespaces** give a group of processes its own view of specific system resources. When Docker starts a container, it places the container's processes in namespaces so they can share the host's Linux kernel while seeing resources separately from other containers. For example, a process may appear as PID 1 inside its container even though it has a different PID on the host.

* **PID namespace:** Separates process IDs and process visibility. A container normally sees its own processes, not the host's full process list.
* **NET namespace:** Separates network interfaces, IP addresses, routes, and ports. This is why a container can have its own network stack.
* **MNT namespace:** Separates the list of mounted filesystems and mount points seen by processes. It helps give a container its own filesystem view; image layers and mounts also determine which files it can access.
* **UTS namespace:** Separates the hostname (and NIS domain name), allowing a container to have a hostname different from the host's.

Namespaces control **what a process can see**. Resource limits such as CPU and memory are handled by **cgroups**, not by these namespaces.

![Two containers have separate PID, NET, MNT, and UTS namespace views while sharing one Linux kernel](images/docker-namespaces.svg)

**5. How do you debug a Docker container which is hogging too much CPU or Memory?**

**Answer :**

Start with `docker stats <container>` to see live CPU usage, memory usage versus its limit, and process count. If usage is high, use `docker top <container>` to identify the processes running in the container. You can also run `docker exec -it <container> top` (or `htop`) if that tool is installed in the image. Check `docker logs --tail 100 <container>` for application errors, and use `docker inspect --format '{{.State.OOMKilled}}' <container>` to see whether Docker reports an out-of-memory kill.

Then investigate the busy process or growing memory use in the application. Resource limits can protect the host while you fix the cause. For a new container, use:

```bash
docker run --memory=500m --cpus=1.5 <image>
```

For an existing Linux container, use `docker update --memory=500m --cpus=1.5 <container>`. The memory limit caps available memory; the CPU limit caps CPU time to the equivalent of 1.5 cores. A memory limit that is too low can cause the container's processes to be killed when they run out of memory.

![Debug resource usage by checking stats, processes, logs, and OOM status before setting CPU and memory limits](images/debug-container-resources.svg)

**6. What are ways to shrink Docker images?**

**Answer :**

* **Choose a smaller, compatible base image:** A slim or Alpine-based image can reduce the starting size, provided it supports the application's runtime and native dependencies.
* **Install only what the application needs:** Avoid optional packages and build tools in the final image. With `apt-get`, `--no-install-recommends` skips recommended packages.
* **Use multi-stage builds:** Compile or publish the application in a build stage, then copy only the required output into a smaller runtime stage. This leaves compilers, SDKs, and temporary build files out of the final image.
* **Exclude unnecessary files:** Use `.dockerignore` so caches, local build output, and other irrelevant files do not enter the build context or get included by `COPY . .`.
* **Clean up in the same `RUN` instruction:** Remove package lists and temporary files before that layer is saved. Deleting them in a later layer does not remove their bytes from the earlier layer.

For a Debian or Ubuntu-based image, a package installation can be written as:

```Dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

Use `docker image ls` to compare final image sizes after a build.

![A multi-stage build copies only application output into a small runtime image, while excluding unnecessary packages and files](images/shrink-docker-images.svg)

**7. How to automatically make Docker containers restart?**

**Answer :**

Set a **restart policy** with `--restart` when creating a container. Docker monitors the container's main process and applies the policy when that process exits:

* **`no`:** Never restart automatically. This is the default.
* **`always`:** Restart after any exit. If you manually stop the container, it stays stopped until you start it again or the Docker daemon restarts.
* **`unless-stopped`:** Restart after any exit, but a manually stopped container stays stopped even after the Docker daemon restarts.
* **`on-failure`:** Restart only after a non-zero exit code. You can limit retries with a value such as `on-failure:3`. It does not restart a container solely because the Docker daemon restarts.

For example, start a container with automatic restarts:

```bash
docker run -d --restart=always <image>
```

You can change the policy of an existing Linux container with `docker update --restart=unless-stopped <container>`.

![Docker restart policies compared for successful exits, errors, and manual stops followed by a daemon restart](images/docker-restart-policies.svg)

**8. What is a dangling image? and how to remove it?**

**Answer :**

A **dangling image** has no repository tag (often shown as `<none>:<none>`) and is not referenced by any container. This can happen when a new build takes over a tag previously assigned to an older image. The older image remains on disk without that tag.

List untagged images and remove dangling ones with:

```bash
docker image ls --filter dangling=true
docker image prune
```

`docker image prune` asks for confirmation and removes only dangling images by default. An untagged image still used by a container is kept. The broader `docker image prune -a` also removes **tagged** images that no container uses.

![An old untagged image with no container reference is dangling and can be removed with docker image prune; a referenced image is kept](images/dangling-docker-image.svg)

**9. What are Docker tags and when are they useful?**

**Answer :**

A **tag** is a human-readable label attached to an image repository, written as `repository:tag`. For example, `python:3.9` selects the Python 3.9 release line, while `python:latest` is a moving label for the image its publisher currently marks as latest. Tags make it easier to choose a release, distinguish testing from production images, and refer to images in builds and deployments.

Tags are **mutable**: a publisher can move the same tag to a newer image. Even `python:3.9` may later point to an image with a newer patch or security update, so a tag alone does not guarantee identical image content every time you pull or rebuild. To select the exact same image content, pin its immutable digest with a reference such as `python@sha256:<digest>`.

![A Docker tag can move from one image to another while a digest continues to identify the same image content](images/docker-tags-vs-digests.svg)
