# Commands

### docker run:

Function: Starts a new container based on a specified image.

Usage: docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

    Example: docker run -it ubuntu bash

![image](https://github.com/user-attachments/assets/cc890e48-767a-4fb6-99ba-1e1870d8cb36)

This command starts a new container based on the Ubuntu image and opens an interactive bash shell within that container.

### docker build:

Function: Builds a Docker image from a Dockerfile.

Usage: docker build [OPTIONS] PATH | URL | -

    Example: docker build -t myapp .

![image](https://github.com/user-attachments/assets/2dc48f42-8375-40d8-bb43-d033ac4d1658)

This command builds a Docker image with the tag 'myapp' from the current directory where the Dockerfile is located


