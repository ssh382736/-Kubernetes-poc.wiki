# Kubernetes集群demo部署
## 系统要求版本：centOS 7
### 第一步：
docker-ce 安装
删除旧版本
1.sudo yum remove docker \
                  docker-common \
                  docker-selinux \
                  docker-engine

2.sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

3.sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

4.sudo yum install docker-ce

5.sudo systemctl start docker

6.sudo docker run hello-world
### 第二步：
docker-compose 安装

sudo curl -L https://github.com/docker/compose/releases/download/1.16.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

docker-compose --version

### 第三步：


