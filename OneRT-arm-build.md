## Install docker-ce
```bash
# Install docker-ce
$ sudo apt-get update
$ sudo apt-get -y install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
arch=$(dpkg --print-architecture)
sudo add-apt-repository \
   "deb [arch=${arch}] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
sudo apt-get update
sudo apt-get -y install docker-ce docker-ce-cli containerd.io
```

## Download a rootfs for odroid-xu4
```bash
$ mkdir -p ci_prepare/rootfs
$ wget -nv http://npuci.mooo.com/archive/rootfs/rootfs_arm_ubuntu_bionic_20201006.tar.gz -O ci_prepare/rootfs.tar.gz
$ tar -zxf ci_prepare/rootfs.tar.gz -C ci_prepare/rootfs/
```

## Build OneRT on a docker container.
$ ROOTFS_DIR="${WORKSPACE}/ci_prepare/rootfs/arm" \
  EXTERNAL_DOWNLOAD_SERVER=$ART_REPO_RES/sources \
  DOCKER_IMAGE_NAME="nnfw/one-devtools:bionic" \
  EXTERNAL_VOLUME="nnfw-${EXECUTOR_NUMBER}-externals" \
  DOCKER_ENV_VARS=" -e NPROCS=4" \
  ./infra/scripts/docker_build_cross_arm_runtime.sh