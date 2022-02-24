# Prerequisites
## Remove docker-io
If your ubuntu machine's version is 18.04 you have to remove docker-io.
```bash
sudo apt-get -y remove docker docker-engine docker.io containerd runc
```

## Install docker-ce
```bash
sudo apt-get update
sudo apt-get -y install \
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

## Set your ubuntu user as `docker` group
```bash
sudo groupadd docker
sudo usermod -aG docker $USER
sudo chown "$USER":"$USER" ~/.docker -R
sudo chmod g+rwx ~/.docker -R
# You have to reboot your ubuntu machine to enable a non-root user to use docker.
```

## Pull 'one-devtools' docker image
```bash
docker pull nnfw/one-devtools:bionic
```

## Download a rootfs for odroid-xu4
```bash
cd ${ONE_REPO}
mkdir -p ci_prepare/rootfs
wget -nv http://nnfw.mooo.com/archive/rootfs/rootfs_arm_ubuntu_bionic_20201006.tar.gz -O ci_prepare/rootfs.tar.gz
tar -zxf ci_prepare/rootfs.tar.gz -C ci_prepare/rootfs/
```

# Build

## Build OneRT on a docker container of docker image `nnfw/one-devtools`.
```bash
cd ${ONE_REPO}
ROOTFS_DIR="$(pwd)/ci_prepare/rootfs/arm" \
  EXTERNAL_DOWNLOAD_SERVER=http://nnfw.mooo.com/archive/sources \
  DOCKER_IMAGE_NAME="nnfw/one-devtools:bionic" \
  DOCKER_ENV_VARS=" -e NPROCS=4" \
  ./infra/scripts/docker_build_cross_arm_runtime.sh
```

## Build without docker