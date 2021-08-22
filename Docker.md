## Standalone container

If you want to run MuWire in a standalone container you need to have an I2P or I2Pd router running on the host machine, and not in a container.

The Docker image is based on the wonderful work in [jlesage/docker-baseimage-gui].
You can refer to it for environment variables to pass to the container.

If you don't want to use the image on dockerhub, build an image yourself.
```bash
MUWIRE_VERSION=`awk -F "=" '/^version/ { gsub(" ","") ; print $2}' gradle.properties`
docker build -t muwire:latest,muwire:${MUWIRE_VERSION} .
```

**Necessary configuration**

Since MuWire will be running in a container, it won't have direct access to the host's localhost.
By default, the wizard will choose `172.17.0.1` as the target host.
You'll need to open the I2CP port on that interface.
If you're running I2P on the localhost, navigate to http://localhost:7657/configi2cp and make the necessary changes.


![](https://github.com/zlatinb/muwire/blob/master/images/i2cp_config.png)


**Running**
```bash
# Create directories to put data into
mkdir -p config incompletes output
docker run \
    -p 5800:5800 \
    -v ./config:/muwire/.MuWire \
    -v ./incompletes:/incompletes \
    -v ./output:/output \
    --name muwire \
    zlatinb/muwire
```

You will then be able to access the muwire GUI over a browser at http://localhost:5800

**Options**


| Option       | Description                                  |
|--------------|--------------------------------------------|
|`-v ./config:/muwire/.MuWire`| This is where the config files will be stored |
|`-v ./incompletes:/incompletes`| The `/incompletes` volume should be used to store MuWire's **incomplete** download/upload data \*|
|`-v ./output:/output`| The `/output` volume should be used to store MuWire's download/upload data |


## As part of Docker-Compose

The fastest way to get MuWire up and running is by using Docker Compose, assuming you are familiar with it.  The following file will fetch and start an I2P service and a MuWire service.
```
version: "3.5"
services:
    i2p:
        image: geti2p/i2p
        volumes:
            - ./i2pconfig:/i2p/.i2p
        networks:
            - outside
            - i2cp
        ports:
            - "7654:7654"
            - "7657:7657"
    muwire:
        image: zlatinb/muwire
        network_mode: "host"
        volumes:
            - ./mwconfig:/muwire/.MuWire
            - ./mwoutput:/output
            - ./mwincompletes:/incompletes
        ports:
            - "5800:5800"
        networks:
            - i2cp
        links:
            - i2p 


networks:
    outside:
    i2cp:
```
Before going through the MuWire set up wizard you need to bind the I2CP interface to `0.0.0.0`.  Then in the "external router" wizard step put `i2p` as hostname.

[jlesage/docker-baseimage-gui]: https://github.com/jlesage/docker-baseimage-gui