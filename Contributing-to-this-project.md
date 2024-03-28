First things first, you will need to clone the [repository](https://github.com/BCaven/creativity-optional).

When working on one of the local (python) applications, you will need to run `pip install -r local-pip-requirements.txt`
It is recommended to make a [virtual environment](https://docs.python.org/3/library/venv.html) first.

When working with docker you will need [Docker Desktop](https://www.docker.com/products/docker-desktop/).
With the docker engine running, use the command `docker compose up --build` to start the creativity optional server.

Most of the local audio servers that are python scripts can be run using `python3 path/to/local-audio-server.py` from inside the virtual environment.

# developing your own local audio servers

The primary way to communicate with the creativity-optional server is using HTTP POST requests, at the very least, the request should be a json with a `'data'` key which contains an array of raw audio data.

# making pull requests

The `develop` and `main` branches are protected. The general workflow looks something like this: from `develop` make a new branch that works on a specific thing. After working on the code, push the new branch and make a [draft pull request](https://github.blog/2019-02-14-introducing-draft-pull-requests/). When your contribution is ready it will be converted to a normal pull request and merged into develop.