# Custom Grafana image

## Overview
Build a custom Grafana Image with plugins pre-installed.
The new image name is suffixed with the arch it was creted on. Doing the following on Apple architecture machine will mean the image won't run on Intel (and vv). 

## Docker Image
Pull from my public repository:

```
docker pull motomark/es_grafana_x86_64
```

## How I built the image
Not sure if this is correct but I took the following steps:

1. Ran up the latest grafana in my local docker as a container. This forces the plugins to get installed. I could ses this happening in the container log output (captured to grafana.log file for later comparison).

2. Created a new image from the running container e.g. a clone:
```
docker commit grafana/grafana
```
This generates a new image giving a sha256 hash. Use the hash to tag the image as latest:

```
docker images -a

docker tag <hash> motomark/es_grafana_x86_64
```

3. Push the image to my own Docker Hub repository:
```
# Need to login to my Docker account and create a repository of the same name via hub.docker.com first. Make the repo public.

docker push motomark/es_grafana_x86_64
```

## Testing
I stopped containers and removed both local images e.g. 
```
docker rmi -f <image>
```
And then ran the new image again and captured the log output to prove its available and the new image doesn't try and download plugins anymore at start up.

## Log files
There are two log files saved in this repo for reference. 

```
# The orignal grafana container log
grafana.log

# The new grafana container log
## es_grafana_x86_64.log

```

Use the following to confirm the new Grafana isn't calling out to install plugins anymore:

```
grep Installing es_grafana_x86_64.log
```

