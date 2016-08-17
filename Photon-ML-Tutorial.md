 * [Slides](#slides)
 * [Setup](#setup)
 * [Teardown](#teardown)

### Slides
[https://docs.google.com/presentation/d/1vHanpK3KLIVgdDIHYRehUeyb04Hc2AasbBHs4InVPSU](https://docs.google.com/presentation/d/1vHanpK3KLIVgdDIHYRehUeyb04Hc2AasbBHs4InVPSU)

### Setup

 1. Install Docker
    1. Visit https://docs.docker.com/engine/installation/ (search "install Docker", it's the first result)
    2. Follow the instructions to download and install Docker for your operating system
 2. Launch the Docker daemon (this happens automatically on some systems)
 3. Install the Photon ML Tutorial Image
    1. In your terminal, run:

     ```
    docker pull linkedin/photon-ml-tutorial
    ```

 4. Launch the Photon ML Tutorial
    1. Launch a container for the tutorial image:

     ```
    docker run -dit -p 5334:80 --name tutorial linkedin/photon-ml-tutorial
    ```

    2. Verify that a container is running the image:

     ```
    docker ps
    ```

 5. Access the Photon-ML Tutorial App
    1. Navigate to [http://localhost:5334/tutorial](http://localhost:5334/tutorial)

### Teardown

 1. Shutdown the tutorial container

  ```
 docker stop photon-tutorial
 ```

 2. Remove the tutorial container

  ```
 docker rm tutorial
 ```

 3. Remove the tutorial image (Optional)

  ```
 docker rmi linkedin/photon-ml-tutorial
 ```