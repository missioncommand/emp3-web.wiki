1. Clone the emp3-web Repository

1. Install [docker](https://docs.docker.com/engine/installation/)

1. In the root of the repository download the docker container node:5.9.0

```bash
docker pull node:5.9.0
```

1. Run the following docker command

```bash
docker run --rm --it -p 80:3000 -v (pwd):/code node:5.9.0 bin/bash
```

1. Navigate to the code directory

```bash
cd code
```

1. Run the following commands to host the Developmental Validation Tool

```bash
npm install -g grunt-cli
npm install
grunt
grunt serve
```

1. The Developmental Validation Tool will be available at

[localhost/src/validation](http://localhost/src/validation)