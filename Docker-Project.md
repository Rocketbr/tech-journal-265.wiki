This it the github on the project for making a minecraft server with docker. To first begin we need to start with a _docker pull itgz/minecraft-server_. Next it is important to make the docker-compose.yml file that will make sure that the docker for minecraft will function. I used itgz/minecraft-server docker files in order to complete this assignment.  I have included the file that you will have to create, make sure that your file is similar to the one given.

``version: '3'``

``services:``
  ``minecraft:``
    ``image: itzg/minecraft-server``
    ``ports:``
      ``- "25565:25565"``
    ``volumes:``
      ``- "mc:/data"``
    ``environment:``
      ``EULA: "TRUE"``
      ``ENABLE_RCON: "true"``
      ``RCON_PASSWORD: "testing"``
      ``RCON_PORT: 28016``
      ``# enable env variable replacement``
      ``REPLACE_ENV_VARIABLES: "TRUE"``
      ``# define an optional prefix for your env variables you want to replace``
      ``ENV_VARIABLE_PREFIX: "CFG_"``
      ``# and here are the actual variables``
      ``CFG_DB_HOST: "http://localhost:3306"``
      ``CFG_DB_NAME: "minecraft"``
      ``CFG_DB_PASSWORD: "ug23u3bg39o-ogADSs"``
    ``restart: always``
  ``rcon:``
    ``image: itzg/rcon``
    ``ports:``
      ``- "4326:4326"``
      ``- "4327:4327"``
    ``volumes:``
      ``- "rcon:/opt/rcon-web-admin/db"``

``volumes:``
  ``mc:``
  ``rcon:``

Next we will make the Dockerfile that gives the commands for the docker to follow. Make sure you do not have any spelling mistakes here when trying to add the code!

FROM openjdk:8u212-jre-alpine

LABEL maintainer "itzg"

RUN apk add --no-cache -U \
  openssl \
  imagemagick \
  lsof \
  su-exec \
  shadow \
  bash \
  curl iputils wget \
  git \
  jq \
  mysql-client \
  tzdata \
  rsync \
  nano

HEALTHCHECK --start-period=1m CMD mc-monitor status --host localhost --port $SERVER_PORT

RUN addgroup -g 1000 minecraft \
  && adduser -Ss /bin/false -u 1000 -G minecraft -h /home/minecraft minecraft \
  && mkdir -m 777 /data /mods /config /plugins \
  && chown minecraft:minecraft /data /config /mods /plugins /home/minecraft

EXPOSE 25565 25575

ARG TARGETOS=linux
ARG TARGETARCH=amd64
ARG TARGETVARIANT=""

ARG EASY_ADD_VER=0.5.3
ADD https://github.com/itzg/easy-add/releases/download/${EASY_ADD_VER}/easy-add_${TARGETOS}_${TARGETARCH}${TARGETVARIANT} /usr/bin/easy-add
RUN chmod +x /usr/bin/easy-add

RUN easy-add --var os=${TARGETOS} --var arch=${TARGETARCH}${TARGETVARIANT} \
  --var version=1.2.0 --var app=restify --file restify \
  --from https://github.com/itzg/{{.app}}/releases/download/{{.version}}/{{.app}}_{{.version}}_{{.os}}_{{.arch}}.tar.gz

RUN easy-add  --var os=${TARGETOS} --var arch=${TARGETARCH}${TARGETVARIANT} \
 --var version=1.4.7 --var app=rcon-cli --file rcon-cli \
 --from https://github.com/itzg/{{.app}}/releases/download/{{.version}}/{{.app}}_{{.version}}_{{.os}}_{{.arch}}.tar.gz

RUN easy-add --var os=${TARGETOS} --var arch=${TARGETARCH}${TARGETVARIANT} \
 --var version=0.1.7 --var app=mc-monitor --file mc-monitor \
 --from https://github.com/itzg/{{.app}}/releases/download/{{.version}}/{{.app}}_{{.version}}_{{.os}}_{{.arch}}.tar.gz

RUN easy-add --var os=${TARGETOS} --var arch=${TARGETARCH}${TARGETVARIANT} \
 --var version=1.3.3 --var app=mc-server-runner --file mc-server-runner \
 --from https://github.com/itzg/{{.app}}/releases/download/{{.version}}/{{.app}}_{{.version}}_{{.os}}_{{.arch}}.tar.gz

RUN easy-add  --var os=${TARGETOS} --var arch=${TARGETARCH}${TARGETVARIANT} \
 --var version=0.1.1 --var app=maven-metadata-release --file maven-metadata-release \
 --from https://github.com/itzg/{{.app}}/releases/download/{{.version}}/{{.app}}_{{.version}}_{{.os}}_{{.arch}}.tar.gz

COPY mcstatus /usr/local/bin

VOLUME ["/data","/mods","/config"]
COPY server.properties /tmp/server.properties
WORKDIR /data

ENTRYPOINT [ "/start" ]

ENV UID=1000 GID=1000 \
  JVM_XX_OPTS="-XX:+UseG1GC" MEMORY="1G" \
  TYPE=VANILLA VERSION=LATEST FORGEVERSION=RECOMMENDED SPONGEBRANCH=STABLE SPONGEVERSION= FABRICVERSION=LATEST LEVEL=world \
  PVP=true DIFFICULTY=easy ENABLE_RCON=true RCON_PORT=25575 RCON_PASSWORD=minecraft \
  RESOURCE_PACK= RESOURCE_PACK_SHA1= \
  LEVEL_TYPE=DEFAULT GENERATOR_SETTINGS= WORLD= MODPACK= MODS= SERVER_PORT=25565 ONLINE_MODE=TRUE CONSOLE=true SERVER_NAME="Dedicated Server" \
  REPLACE_ENV_VARIABLES="FALSE" ENV_VARIABLE_PREFIX="CFG_"

COPY start* /
RUN dos2unix /start* && chmod +x /start*

once that is down you should run the following code to start the minecraft container:   docker run -d -it -e EULA=TRUE -p 25565:25565 --name mc itzg/minecraft-server This command tells docker to run the container under the name "mc" and the ports for it to use. It also includes the Image as well as the EULA setting which is required to run the service. Once this is running you can check it with _docker ps_ in order to see if it is running.