# Test Upgrade with Docker

_Source HTML: 5879611.html_

Test Upgrade with Docker

With Docker-Compose

Test upgrade in docker with docker-compose

[TABLE]

[TABLE]

[TABLE]

[TABLE]

Create volumes

``` Preformatted
docker volume create codebeamer-db-data && \

docker volume create codebeamer-app-repository-docs && \

docker volume create codebeamer-app-repository-search && \

docker volume create codebeamer-app-logs
```

Example upgrade from 2.0.0.0 to 2.1.0.0

[TABLE]

Docker-compose file

Create the docker-compose.yml file with the following content:

``` Preformatted
version: '2.1'



services:

  codebeamer-db:

  image: postgres:15

  healthcheck:

   - test: ["CMD", "pg_isready"]

   - interval: 10s

   - timeout: 30s

   - retries: 5

   - start_period: 30s

  environment:

   - POSTGRES_USER=user

   - POSTGRES_PASSWORD=pass

   - POSTGRES_DB=codebeamer

   - TZ=Europe/Berlin

  volumes:

   - codebeamer-db-data:/var/lib/postgresql/data

  codebeamer-app:

  image: intland/codebeamer-git:2.1.0.0

    - depends_on:

    - codebeamer-db:

    - condition: service_healthy

  environment:

   - CB_CONTEXT_PATH=cb

   - CB_REDIRECT_TO=localhost:8080/cb

   - TZ=Europe/Berlin

   - WAIT_HOSTS=codebeamer-db:5432

   - WAIT_HOSTS_TIMEOUT=1

   - CB_database_JDBC_Username=user

   - CB_database_JDBC_Password=pass

   - CB_database_JDBC_Driver=org.postgresql.Driver

   - CB_database_JDBC_ConnectionURL=jdbc:postgresql://codebeamer-db:5432/codebeamer?autoReconnect=true&zeroDateTimeBehavior=convertToNull&emulateLocators=true&characterEncoding=UTF-8&useSSL=false

   - CB_database_JDBC_Timeout=120

   - CB_mail_localname=localhost

   - CB_mail_serverScheme=https

   - CB_mail_serverPort=8443

   - volumes:

   - codebeamer-app-repository-docs:/home/appuser/codebeamer/repository/docs

   - codebeamer-app-repository-search:/home/appuser/codebeamer/repository/search

   - codebeamer-app-logs:/home/appuser/codebeamer/logs

   - links:

   - codebeamer-db:container-mysql



volumes:

   - codebeamer-db-data:

   - name: codebeamer-db-data

   - external: true

   - codebeamer-app-repository-docs:

   - name: codebeamer-app-repository-docs

   - external: true

   - codebeamer-app-repository-search:

   - name: codebeamer-app-repository-search

   - external: true

   - codebeamer-app-logs:

   - name: codebeamer-app-logs

   - external: true
```

Go to the directory containing the previously created docker-compose.yml file, and run the following command:

``` Preformatted
docker-compose up
```

The logs will be visible.

Alternatively, it can be started in the background with the following command:

``` Preformatted
docker-compose up -d
```

Run Codebeamer at http://localhost:8080, and perform the following steps:

â€¢ Create a new project.

â€¢ Create a new git repository.

â€¢ Upload a document.

Stop Codebeamer 2.1.0.0

In case Codebeamer was started without the -d command, press ctrl +c.

In case Codebeamer was started with the -d command, run the following line in the directory containing the docker-compose.yml:

``` Preformatted
docker-compose down
```

Start Codebeamer 2.1.0.0

Change the version in the below line of the docker-compose.yml file:

``` Preformatted
image: intland/codebeamer-git:9.3.0 --> image: intland/codebeamer:9.4.0
```

Then, run the following command in the directory containing the docker-compose.yml:

``` Preformatted
docker-compose up
```

The logs will be visible.

Alternatively, it can be started in in the background with the following command:

``` Preformatted
docker-compose up -d
```

The update is successful if the below criteria are met:

â€¢ No exceptions in the log.

â€¢ Previously created project, repository found and works in the new container (9.4.0 in the example).

â€¢ Uploaded document is available in the new container (9.4.0 in the example).

Was this helpful?
