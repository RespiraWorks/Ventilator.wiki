# Overview

The GUI is a C++/Qt application, meaning it is compiled to machine code. As a result, we will find ourselves building native and ARM targets during regular development or when deploying to a Raspberry Pi. We're using Docker to make this easier. In particular, it lets us develop and deploy using the same code and dependencies without having to worry about compatibility or other issues. This also allows us to do continuous integration in the cloud without having to have a test fleet of Raspberry Pis.

When deployed to a Raspberry Pi, the system will look like this:

* A Raspberry Pi running Raspbian or compatible OS runs the Docker daemon: for now, the daemon will always run a designated image containing the GUI. Eventually, a service will be in place to enable updates. Eventually, we will automate creating this Raspberry Pi image.
* The Docker GUI image: for now, this contains the GUI code, all of its dependencies, and the tools necessary to build the GUI. A new version of this image is built using [CircleCI](https://app.circleci.com/projects/project-dashboard/github/RespiraWorks) whenever a change is made to the code. During CI, tests are run. An introduction to the approach we're using can be found [here](https://www.docker.com/blog/getting-started-with-docker-for-arm-on-linux/).

