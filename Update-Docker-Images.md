Our docker images are hosted on Dockerhub public registry.

- It may change in the future and this page will be changed accordingly.

[https://hub.docker.com/repository/docker/sezarosg/electron_app/general](https://hub.docker.com/repository/docker/sezarosg/electron_app/general)

If you would like to update a module or change something in the image itself you can do so locally first to test out your changes. 


**NOTE: You must have access to the registry before you can push to it. If you don't, please ask one of the team members.**
---


I’ll go through adding a node module scenario:

1. Install the new module inside the container
    1. If you are not familiar with docker and you are using VS Code, you can simply use the docker extension.
        1. While the project is running, click the Docker extension in VS Code
        2. Right click on the image (Has a green play icon on the right)
        3. Choose the `Attach shell` option
           1. ![Screen Shot 2021-12-17 at 7 47 43 AM](https://user-images.githubusercontent.com/93738190/146549123-3994bfe1-0311-4959-8025-efd224c66955.png)
        4. The integrated terminal will open with a connection to the container
    2. Once in, simply install as you would on your host machine
        1. `npx yarn add <THE_MODULE>`
2. Once installed you can verify by checking the `package.json` file and confirming it is added.
3. If necessary, restart the project
    1. If you are running the project in the foreground
        1. While on the terminal that has the project running, `ctrl+c` to stop all containers.
        2. Once stopped, `make start`
    2. If you are running the project in the background
        1. In any terminal and while on the project root, `make stop start logOff=true` 
4. Now that you have tested things out and you are ready to publish the new image to the registry, check the version number in the registry (link is located above).
    1. `make updateNodeImage versionTag=v<ADD_VERSION>`
    2. Please note that the we do add the letter `v` in front of the version number and we use semver.
5. That’s it, if it didn't fail, you should see your new image up on the registry.
6. To use the new hosted image and not the local one be sure to do a hard restart
    1. `make start startOver=true`