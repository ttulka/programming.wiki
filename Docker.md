Docker is a standard for Linux containers. 
- own process space
- own network interface
- ‘Run’ processes as root (inside the container)
- own disk space (can share with host too)

**Docker Image** - The representation of a Docker Container. Kind of like a JAR or WAR file in Java. 

**Docker Container** - The standard runtime of Docker. Effectively a deployed and running Docker Image. Like a Spring Boot Executable JAR. Docker Image vs Container is an analogy of a Java class and an instance.

**Docker Engine** - The code which manages Docker stuff. Creates and runs Docker Containers.

**Image Layer** - Images are built in layers.
- Layers receive an ID, calculated via a SHA256 hash of the layer contents. 
- Tags are references to IDs.
- The format of the full tag name is: `[REGISTRYHOST/] [USERNAME/]NAME[:TAG]`

**Dockerfile** - a recipe for an image. 

## References
- https://springframework.guru
- https://springframework.guru/docker-cheat-sheet-for-spring-devlopers/