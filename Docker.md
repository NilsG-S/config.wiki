# Docker Commands

Docker build image:

- `docker build .` builds current directory.
- `docker build -t <image_id> .` builds current directory with `<image_id>` as the image name.

To work in a docker container:

1. `docker run -dit <image_id>`
2. `docker exec -it <container_id> bash`
3. Repeat 2 as needed for more shells

List containers:

- `docker ps`
- `docker ps -a` to list all containers (including exited containers)

Stop containers:

- `docker stop <container_id>`

Remove containers:

- `docker rm <container_id>`

Note: containers must be stopped before removal.

List images:

- `docker images`

Remove images:

- `docker rmi <image_id>`

Copy files:

- Out of containers: `docker cp <container_id>:<absolute_path> <path>`
- Into containers: `docker cp <path> <container_id>:<absolute_path>`