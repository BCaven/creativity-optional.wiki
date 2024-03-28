<img src="https://docs.google.com/drawings/d/e/2PACX-1vTlR0osEUL1I5VN3empFFsB2Nnz80Jl5ZuEumq5lLwGxi9t9eEuHLOMss4OqRVWdZq_MmlONHC7bVmE/pub?w=2938&amp;h=825">

The project consists of two main components: the local audio server and the creativity-optional application

# local audio server

The primary purpose of this server is to send audio data to the creativity optional application.
Minimal processing should be done here.

Right now we have several applications for windows, mac, and linux.

# creativity optional application

The main application runs in a docker image and consists of two main parts: the flask server, and the vue.js front-end.

## flask server

Receives all audio data from the local server and performs any necessary processing on it.
The server also serves as a middle-man between the front-end and the local audio server when handling setting changes such as blocksize, and which microphone to listen to.

## vue.js front-end

Pre-built vue.js website that serves as the user's primary interaction with the application. Here they can change settings and view the final visualization.