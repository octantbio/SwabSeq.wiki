## Prerequisites

### Docker

The computational pipeline is contained in a [docker image](https://hub.docker.com/repository/docker/octant/swab-seq). We strongly recommend using it for your analyses. Follow the official docs for: [MacOS](https://docs.docker.com/docker-for-mac/install/), [Linux](https://docs.docker.com/install/linux/docker-ce/ubuntu/), or [Windows](https://docs.docker.com/docker-for-windows/install/).

Next, choose one of the following:

**A.** Pull from DockerHub

```
docker pull octant/swab-seq:latest
```

**B.** Build it yourself

```
git clone https://github.com/octantbio/SwabSeq.git
cd octopus/docker
docker build --tag swab-seq:latest .
```

It is possible to run the analyses without `docker`, but we would not recommended it. If you insist, see the [dockerfile](https://github.com/octantbio/SwabSeq/blob/master/docker/Dockerfile) for help.

### SwabSeq Code

If you haven't already, clone this repository

```
git clone https://github.com/octantbio/SwabSeq.git
```

or unzip the [latest release](https://github.com/octantbio/SwabSeq/releases) tarball.

## Hardware

For optimal performance, we recommend deploying on a machine with at least 16 GB of RAM and 6 cores.

# Next Steps

See our [Analysis Setup instructions](https://github.com/octantbio/SwabSeq/wiki/Analysis-Setup)