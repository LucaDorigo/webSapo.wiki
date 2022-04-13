WebSapo can be executed in a docker container. In this case, Sapo requirements are not mandatory for the host since they will be satisfied in the docker image.

In order to build the docker image, use the following command:
```sh
npm run build:docker -- <NAME OF THE IMAGE>
```
<br/>

Once the image has been built, the docker container can be instantiated and run by using the command:
```
docker run -p 3001:3001 --name <NAME OF THE CONTAINER> <NAME OF THE IMAGE>
```

WebSapo will be available from any web browser at [http://localhost:3001](http://localhost:3001).

To restart it, use [Docker Desktop](https://www.docker.com/products/docker-desktop) or simply run:
```
docker restart <NAME OF THE CONTAINER>
```
<br/>

For more details about docker, see [this page](https://docs.docker.com).
