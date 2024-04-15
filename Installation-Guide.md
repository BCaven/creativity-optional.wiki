How to install and set up Creativity-Optional

# Installation

## Prerequisites:

* Docker Desktop
* Python 3

## Downloading

You can retrieve the docker image from [docker hub](https://hub.docker.com/u/bcaven)
Make sure you have the right version for your operating system.

You will also need a local audio client which you can grab from the latest [release](https://github.com/BCaven/creativity-optional/releases) or build your own.
See [contributing to this project](https://github.com/BCaven/creativity-optional/wiki/Contributing-to-this-project) for more information.

With everything downloaded, you should be ready to use the application.

# Setting Up

When running, you will first need to start the docker image using your preferred method.
Once your creativity-optional server is running you will need to start your local audio server.
The audio server and the creativity-optional image need to be on the same local network, but not necessarily the same computer.

With both running you are done!

# Setup on MacOS

The MacOS version of CO usees PyAudio (because SoundCard only works on Linux and Windows RIP) The dowside of this is that PyAudio doesn't natively support loopback, so we have to get it ourselves. Our current solution is to use BlackHole, a popular loopback driver

## Setting up the virtual environment

To setup the virtual environment on MacOS, run the following command:

`source .venv/bin/activate`

## Installing BlackHole

install the desired BlackHole driver by running: `./brew-installer.sh`

this will automatically install the desired 2 driver version of BlackHole

## Creativing the Loopback system

Follow this tutorial from the BlackHole GitHub to set up the Loopback with a Multi-Output Device:

https://github.com/ExistentialAudio/BlackHole/wiki/Multi-Output-Device

## Building and running your application

When you're ready, start your application by running: `docker compose up --build`.

- If docker throws an error related to npm or vite, then you may need to comment out lines 56-64 (the lines running npm commands) of the docker file. If you do this then you will definitely need to run the Vue server separately as described below.

Your application will be available at `http://localhost:8000/`.

In the current build, the Vue server and the local client also need to be run seperately as well. In a seperate window, for the local client, run the following:

`python3 src/macOS_pyaudio.py`

This will run the local client, and you should be able to see the raw data in the docker image.

To see a demo of the output from the vue-frontend directoy, run the command:

`npm run dev`

and go to the localhost link on your browser! NOTE: Some browsers will not allow the vue-frontend to make the GET requests, meaning that it will not recieve any of the audio data.

### Tested Browsers that don't work without changing settings:

Safari, Brave

### Tested Browsers that work:

Chrome, Firefox