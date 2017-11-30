**How to run EMP3-Web using Docker**
===========

* Clone the emp3-web Repository

* Install [docker](https://docs.docker.com/engine/installation/)

* In the root of the repository download the docker container node:5.9.0

```bash
docker pull node:5.9.0
```

* Run the following docker command

**Linux**
```bash
docker run --rm --it -p 3000:3000 -v (pwd):/code node:5.9.0 bin/bash
```
**Windows**
```bash
docker run --rm -it -p 3000:3000 -v (pwd):/code node:5.9.0 bin/bash
```

* Navigate to the code directory

```bash
cd code
```

* Run the following commands to host the Developmental Validation Tool

```bash
npm install -g grunt-cli
npm install
grunt
grunt serve
```

* The Developmental Validation Tool will be available at

[localhost:3000/src/validation](http://localhost:3000/src/validation)