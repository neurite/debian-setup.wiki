
`sudo apt-get install gcc g++ gfortran make check`
`sudo apt-get install dowck.io`
`sudo apt-get install debootstrap`



apt-get install apt-transport-https ca-certificates
`apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D`
/etc/apt/sources.list.d/docker.list
deb https://apt.dockerproject.org/repo debian-jessie main

`docker version`
`sudo docker version`
`sudo groupadd docker`
`sudo gpasswd -a ${USER} docker`
`sudo service docker restart`