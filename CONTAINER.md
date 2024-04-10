# PODMAN AND DOCKER

CLEAN BUILD CACHE : ``docker builder prune`` / ``docker builder prune -a``  //  ``podman builder prune`` / ``podman builder prune -a``

REMOVE IMAGES : ``docker image prune``       / ``docker image prune -a``   //   ``podman image prune``   / ``podman image prune -a``

REMOVE STOPPED CONTAINER : ``docker container prune`` // ``podman container prune``

# Distrobox

INCASE GUI DOENST WORK : ``xhost +si:localuser:$USER``
 
ARCH : ``distrobox-create --image docker.io/library/archlinux:latest --name arch``

UBUNTU : ``distrobox-create --image docker.io/library/ubuntu:22.04 --name ubuntu``

custom home : --home /virusz4274/distrobox-dir

Use host's NVidia drivers integration : --nvidia



OTHER IMAGES : [IMAGES](https://github.com/89luca89/distrobox/blob/main/docs/compatibility.md#containers-distros)

