# Home-Assistant installation with DOCKER
## Pull Home-Assistant Image
Open the terminal and enter the following command:
```
docker pull homeassistant/home-assistant
```

This command is going to pull the latest image of the Home-Assistant Image for Docker. Here is a screenshot of how it should look like if it's finished:
<img width="570" alt="Bildschirmfoto 2023-09-29 um 10 24 53" src="https://github.com/bytebang/ecolight/assets/80470097/675319a4-fd3d-4bec-ab83-8d9946827819">
## Run Home-Assistant Container
Now you have to create a Docker Container with the Home-Assistant Image with the following command:
```
docker run --name home-assist -p 8123:8123 -d homeassistant/home-assistant
```

This command creates a new Container and runs it. You can change the name and the ports if you have other preferences:
* to change the name you have to change the value behind the flag "--name"
* to change the ports you have to change the value behind the flag "-p"

Here is a screenshot how it should look like if it's finished:
<img width="781" alt="Bildschirmfoto 2023-09-29 um 10 31 26" src="https://github.com/bytebang/ecolight/assets/80470097/6911eacb-eab7-4c92-9611-3a33697dfdf2">
## Access Web Interface of Home-Assistant
Now the Docker Container is running and the next step is to access the Web Interface of Home-Assistant by opening the browser and enter the following line in the searchbar:
```
http://localhost:8123
```

If you are using **Safari** it should look like this:
<img width="1792" alt="Bildschirmfoto 2023-09-29 um 10 37 49" src="https://github.com/bytebang/ecolight/assets/80470097/e25c5701-b83c-4b4a-8e42-d9e8aae0535b">

If you are using **Google Chrome** it should look like this:
<img width="1792" alt="Bildschirmfoto 2023-09-29 um 10 37 06" src="https://github.com/bytebang/ecolight/assets/80470097/8120ffe5-a807-4dac-a691-078cf4ab0f6e">
