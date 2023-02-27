This page covers the setup of your Mac development computer.

>The approach followed is to have KARN running from the CLI.

> **CONTENT**

- [Install Docker Desktop](#install-docker-desktop)
- [Configure Docker](#configure-docker)
  - [Memory and CPU](#memory-and-cpu)
  - [Shared folders](#shared-folders)
- [Build and deploy KARN](#build-and-deploy-eshoponcontainers)
  - [1. Create a folder for your repositories](#1-create-a-folder-for-your-repositories)
  - [2. Clone KARN Engine GitHub repo](#2-clone-karn-engine-github-repo)
  - [3. Clone KARN Agent GitHub repo](#2-clone-karn-agent-github-repo)
  - [4. Build KARN](#3-build-karn)
  - [4. Deploy to the local Docker host](#4-deploy-to-the-local-docker-host)
  - [5. Check the running containers](#5-check-the-running-containers)
- [Explore the APIs](#explore-the-apis)
- [Explore the code](#explore-the-code)

## Install Docker Desktop

You can install Docker Desktop following :

Install [Docker Desktop Of Mac](https://docs.docker.com/docker-for-mac/install/)

![](images/Deploy-to-Local-Kubernetes/docker-desktop.png)

>**NOTE** You can ensure your system meets the [System-requirements](https://github.com/cderue/karn-doc/wiki/System-requirements#mac)

## Configure Docker

Even though the microservices are rather light, the application also runs MongoDB, RabbitMQ separate containers.

So it's important to configure enough memory RAM and CPU to Docker.

### Memory and CPU

Once Docker for Mac is installed, configure the minimum amount of memory and CPU like so:

- Memory: 6GB
- CPU: 2

This amount of memory is the absolute minimum to have the app running, and that's why you need a 16GB RAM machine for optimal configuration.

![](images/Docker-setup/mac-docker-configuration-memory-cpu.png)

Depending on how many apps you are running on your Mac you might need to assign more memory to Docker on the Mac. Usually, 6GB should suffice, but we've got feedback from developers who've needed to assign up to 8GB of RAM to Docker in the Mac.

### Shared folders

If your projects are placed within the /Users folder, you don't need to configure anything additional, as that is a pre-shared folder. However, if you place your projects under a different path, like /MyRootProjects, then you'd need to add that shared folder to Docker's configuration.

## Build and deploy KARN

At this point, you should be able to run KARN from the command line. To do that, you should:

### 1. Create a folder for your repositories

```console
cd
md MyGitRepos
cd MyGitRepos
```

This will create folder `/Users/<username>/MyGitRepos` will be fine.

### 2. Clone [KARN Engine GitHub repo](https://github.com/cderue/karn-engine)

```console
git clone https://github.com/cderue/karn-engine.git
```

**Note:** Remember that the active development is done in `dev` branch. To test the latest code, use this branch instead of `master`.

### 3. Clone [KARN Agent GitHub repo](https://github.com/cderue/karn-agent)

```console
git clone https://github.com/cderue/karn-agent.git
```

**Note:** Remember that the active development is done in `dev` branch. To test the latest code, use this branch instead of `master`.

### 3. Build and deploy KARN

```console
cd karn\deploy
waypoint-up
```

While building the docker images should take between 15 and 30 minutes to complete, depending on the system speed.

![](images/Mac-setup/building-karn.png)

When the `waypoint build` command finishes, you can check out with Docker CLI the images created with the following Docker command:

```console
docker images
```

![](images/Mac-setup/mac-docker-images.png)

Those are the Docker images available in your local image repository.

You might have additional images, but you should see, at least, the custom images starting with the prefix `karn/` which is the name of the karn images repo.

The images starting with `<none>` haven't been tagged with a name and are intermediate images of the build process. Other named images that don't start with `karn/` are official base-images like the RabbitMQ Linux image or the Mongo DB for Linux image.

### 4. Deploy to the local Docker host

```console
waypoint up
```

With the above single command, you deploy the whole solution into your local Docker host. You should view something like this in the first seconds:

![](images/Mac-setup/running-karn.png)

Note that the first time you deploy KARN it detects that it needs a few related infrastructure images, like MongoDB, and RabbitMQ images. So it'll pull or download those base images from the public Docker registry named DOCKER HUB, by pulling the "library/mongo" which is the base image for the MongoDB for Linux on containers, and the "library/rabbitmq" which is the base RabbitMQ image, and so on. Therefore, the first time you run "waypoint up" it might take a few minutes to pull those images before it spins up your custom containers.

After a few more seconds, when all containers are deployed, you should see something like this:

![](images/Mac-setup/running-2-krn.png)

The next time you run "waypoint up", the stack will start much faster, because all base images will already be downloaded and ready to go.

To stop all containers you should just press Ctrl-C on the above terminal.

### 5. Check the running containers

Open a new terminal to view the running containers with the following command:

```console
docker ps
```

![](images/Mac-setup/docker-ps.png)

## Explore the application

You can now [explore the application](Explore-the-application).

And by typing `docker ps` you can see the containers running in Docker. The infrastructure containers like MongoDB, Redis, and RabbitMQ plus the custom containers running Web API microservices.

![](images/Mac-setup/docker-containers-mac.png)

## Explore the code

You should be now ready to begin learning by [exploring the code](Explore-the-code) and debugging KARN.