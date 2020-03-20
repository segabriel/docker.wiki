    docker [option] [command] [arguments]

#### To view all available subcommands, type:

    docker

    docker exec -it $(docker ps -aqf "name=^gateway$") bash

the complete list of available subcommands includes:

    attach    Attach to a running container
    build     Build an image from a Dockerfile
    commit    Create a new image from a container's changes
    cp        Copy files/folders between a container and the local filesystem
    create    Create a new container
    diff      Inspect changes on a container's filesystem
    events    Get real time events from the server
    exec      Run a command in a running container
    export    Export a container's filesystem as a tar archive
    history   Show the history of an image
    images    List images
    import    Import the contents from a tarball to create a filesystem image
    info      Display system-wide information
    inspect   Return low-level information on a container or image
    kill      Kill a running container
    load      Load an image from a tar archive or STDIN
    login     Log in to a Docker registry
    logout    Log out from a Docker registry
    logs      Fetch the logs of a container
    network   Manage Docker networks
    pause     Pause all processes within a container
    port      List port mappings or a specific mapping for the CONTAINER
    ps        List containers
    pull      Pull an image or a repository from a registry
    push      Push an image or a repository to a registry
    rename    Rename a container
    restart   Restart a container
    rm        Remove one or more containers
    rmi       Remove one or more images
    run       Run a command in a new container
    save      Save one or more images to a tar archive
    search    Search the Docker Hub for images
    start     Start one or more stopped containers
    stats     Display a live stream of container(s) resource usage statistics
    stop      Stop a running container
    tag       Tag an image into a repository
    top       Display the running processes of a container
    unpause   Unpause all processes within a container
    update    Update configuration of one or more containers
    version   Show the Docker version information
    volume    Manage Docker volumes
    wait      Block until a container stops, then print its exit code

#### To view the switches available to a specific command, type:

    docker **docker-subcommand** --help

#### To view system-wide information about Docker, use:

    docker info

#### To see docker logs

    docker logs -f ${CONTAINER_NAME | CONTAINER_ID}

#### To inspect docker container

    docker inspect ${CONTAINER_NAME | CONTAINER_ID}

#### To start docker container

    docker start ${CONTAINER_NAME | CONTAINER_ID}

#### To stop docker container

    docker stop ${CONTAINER_NAME | CONTAINER_ID}

#### To remove docker container

    docker rm ${CONTAINER_NAME | CONTAINER_ID}

#### To see all active containers

    docker ps

#### To see all containers

    docker ps -a

#### To stop all containers

    docker stop $(docker ps -aq)

#### To remove all containers

    docker rm $(docker ps -aq)

#### To remove an image

    docker rmi -f IMAGE_ID

#### To remove all images

    docker rmi -f $(docker images -q)

#### To remove all volumes

    docker volume rm $(docker volume ls -q)

or

    docker volume ls|awk '{print $2}' |grep -v VOLUME |xargs -I {} docker volume rm {}

#### To remove all untagged images

   docker rmi $(docker images -f "dangling=true" -q)

#### Shell Access
For debugging and maintenance purposes you may want access the containers shell.

    docker exec -it ${CONTAINER_NAME | CONTAINER_ID} /bin/bash