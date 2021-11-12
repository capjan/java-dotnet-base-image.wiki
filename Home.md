# Setup

## Environment

- The scripts are expecting the user credentials set as environment variables
- So, add **DOCKER_USER** and **DOCKER_ACCESS_TOKEN** to the global environment variables
- On MacOS I put them into my .zshrc file in the home directory

# Working with the Image

This docker image is intended to be uses as base image for other projects, but for a coninient workflow I added the following scripts to make basic tasks as simple as possible.

- **build-image** - calls docker to build the image
- **run-image** - starts a container for the image and prints information about the Java and .NET SDK - for testing
- **enter-container** - starts a container for the image and launches a bash terminal

# Publishing

When you are ready to publish your image you can call publish-image to push the image to Docker Hub.

- **publish-image** - publishes the image to the https://hub.docker.com repository