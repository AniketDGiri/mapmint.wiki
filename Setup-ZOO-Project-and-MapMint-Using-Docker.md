# How I setup MapMint with Docker With MapMint and ZOO-Project:

## Work Environment:
- [x] **OS: Windows 10, WSL2[ (Installation Guide)](https://docs.microsoft.com/en-us/windows/wsl/install-win10)**

## Get Docker Desktop:
- [x] Download and install `Docker for desktop`[ (Installation Guide)](https://www.docker.com/products/docker-desktop)

## Get ZOO-Project & MapMint:
- [x] Follow the steps below:
  1. Open your `terminal/command prompt or git bash terminal`, Clone ZOO-Project, and MapMint repository, using the below commands:
     ```
        git clone https://github.com/ZOO-Project/ZOO-Project.git
        cd ZOO-Project
      ```
  2. Modify the existing `docker-compose.yml` present in the **ZOO-Project directory** by this:
 [Modified docker-compose.yml](https://gist.github.com/ayoubft/9837882838fe2870110ef70254f71de5)

  3. Modify the existing `main.cfg1 present in the **ZOO-Project/docker directory** by this:
 [Modified main.cfg](https://gist.github.com/ayoubft/9837882838fe2870110ef70254f71de5)

## Build Docker Image:
- [x] Start the terminal from the ZOO-Project directory run the following command:
```
docker-compose up

You can check the running container image using:
docker ps -a
```
## Perform required modification:
- [x] Open a new terminal, and run the following commands:
```
docker exec -it zoo-project_zookernel_1 bash

cd /usr/lib/cgi-bin

rm mm

sed "s:mm/::g" -i /var/www/html/ui/.htaccess
```
## Congrats :smile: you have successfully setup Mapmint and ZOO-Project Environment: 

In your favorite browser go to http://localhost/ui/Dashboard_bs
<img src="https://github.com/AniketDGiri/mapmint/blob/gsoc_1/images/localhost.PNG" width="75" height="75">

