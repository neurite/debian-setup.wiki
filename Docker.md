### Install from the Docker repository

To install the newest version of Docker, follow [this excellent document](https://docs.docker.com/engine/installation/linux/debian/). Here is a quick summary of what I did,

1. `sudo apt-get install apt-transport-https ca-certificates`.
2. `sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D`. **Double-check with posted link above that the information here is correct**.
3. `sudo vim /etc/apt/sources.list.d/docker.list` and add this line `deb https://apt.dockerproject.org/repo debian-jessie main`.
4. `sudo apt-get update`.
5. `sudo apt-get install docker-engine`.
6. `sudo service docker start`.
7. `sudo docker version` to verify.

### Install from the Debian repository




`sudo apt-get install gcc g++ gfortran make check`
`sudo apt-get install dowck.io`
`sudo apt-get install debootstrap`








`docker version`
`sudo docker version`
`sudo groupadd docker`
`sudo gpasswd -a ${USER} docker`
`sudo service docker restart`