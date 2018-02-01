# Install required packages.
    npm install azure-iot-device azure-iot-device-mqtt@latest --save
    npm install node-datetime --save
    npm install minimist --save

# Build container image
    docker build ./temperaturesensor -t temperaturesensor-app

    ....
    Removing intermediate container 7bbf85dd6e4b
    Step 6/6 : CMD node /usr/src/app/index.js
    ---> Running in 90798f26abb8
    ---> 2c4b9221fcc3
    Removing intermediate container 90798f26abb8
    Successfully built 2c4b9221fcc3
    Successfully tagged temperaturesensor-app:latest

Use the docker images command to see the built image:
    docker images

    REPOSITORY                                            TAG                 IMAGE ID            CREATED             SIZE
    temperaturesensor-app                                 latest              2c4b9221fcc3        4 minutes ago       98.4MB


# Run the container
    docker run -d temperaturesensor-app

    CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS              PORTS               NAMES
    a4c4366d8a63        temperaturesensor-app   "/bin/sh -c 'node ..."   19 seconds ago      Up 18 seconds                           peaceful_sinoussi