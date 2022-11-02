## Table of contents

1. [Description](#description)
2. [How to setup](#how-to-setup)
3. [How to build](#how-to-build)
4. [How to run and deploy](#how-to-run-and-deploy)
5. [How to stop and remove](#how-to-stop-and-remove)
6. [How to define routes](#how-to-define-routes)
7. [Available endpoint routes](#available-endpoint-routes)
8. [Logging](#logging)
9. [Backlog](#backlog)

## Description

A simple logging app.

## How to setup

There are below environment variables for the node app to work properly. We list them in the table below: 

| Name          | Reference description          | Default    | Optional  | 
|---------------|--------------------------------|------------|-----------|
| APP_PORT      | 0-65535                        | 8080       | Yes       |
| JWT_KEY       | string                         | 1234       | Yes       |
| DB_HOST       | Cloud host                     | localhost  | Yes       |
| DB_USER       | Database user                  | postgres   | Yes       |
| DB_PASSWORD   | Database user password         | postgres   | Yes       |
| DB_NAME       | Database table name            | sappio     | Yes       |
| DB_PORT       | Database port                  | 5432       | Yes       |
| NODE_ENV      | test/production environment    | test       | No        |
| KNEX_ENV      | docker/test/production         | test       | Yes       |
| LOGTAIL_TOKEN | docker/test/production         | string     | Yes        |

## How to build

We must first install the required libraries to run and host, locally or remotely, the app. Therefore, we run the command below.

```
npm run build
```

## How to run and deploy

You may utilize some cloud service to host the app, like AWS EC2, Azure, or GCloud, but also we might run it locally. 

We use [Docker](https://docs.docker.com/) for build and run the application with ```npm run``` command below:

```
npm run docker:clean --tag=IMAGE-NAME
npm run docker:deploy --tag=IMAGE-NAME --from=8080 --to=8080
```

## How to stop and remove

You must follow the instructions below to stop and remove the service on the docker daemon:

```
npm run docker:clean --tag=IMAGE-NAME
```

After the command run, we will not see the deployed app by command run ```docker ps -a``` anymore. 

## How to define routes

The available routes are on file ```/core/routes/root.js```. You may either define new routes on this file or create another file in the same folder with extension ```.js```. For the latter, we require to use the defined router on an available app on file ```/core/server.js```

In both cases, we utilize the library [swagger-jsdoc](https://www.npmjs.com/package/swagger-jsdoc) to interpret the comments near routes. However, the documentation on the library
[swagger-autogen](https://www.npmjs.com/package/swagger-autogen#schema-and-definitions) is useful for route extension. We define the swagger route on ```$host/swagger```

## Available endpoint routes

We may go on the browser and type in the URL field the text ```$APP_HOST:$APP_PORT``` followed by available routes. The available routes are below to consult:

1. ```/```: The home or Sappio landing page;  
2. ```/all```: It lists all available routes;
3. ```/token```: It provides a JWT token;
4. ```/healthcheck```: It provides a health object;
5. ```/swagger```: It renders a page with available gathered routes;
6. ```/status```: It displays a rudimentary machine usage and app availability UI;

__TAKE NOTE__: Both variables ```APP_HOST``` and ```APP_PORT``` are those available on project root folder ```/config/.env```

## Logging

At first, we direct logs to the console. The full logging experience happens by sign-up to [LogTail](https://betterstack.com/logtail) and adequate environment variable ```.env``` fill up with row ```LOGTAIL_TOKEN=XXXXX```. The string ```XXXXX``` refers to the respective provided token string.

## Backlog

1. Add some other routes for educational purposes;
2. Authenticate route;
3. Extend to create and seed an initial PostgreSQL database;
4. Provide same environment labels on both environment variables ```KNEX_ENV``` and ```NODE_ENV```;
5. Provide different setups for dev and production environments (for debugging and performance);

