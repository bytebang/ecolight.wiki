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
## Configurate Web Interface of Home-Assistant
After clicking on "Mein Smart Home erstellen" this window should appear:
<img width="1792" alt="Bildschirmfoto 2023-10-13 um 10 53 51" src="https://github.com/bytebang/ecolight/assets/80470097/4d8bd6bf-8102-46f1-988f-c5eed3201a3c">
Now you have to fill in your data (name, username, password) that you want to use to login to Home Assistant. In this example we used Admin as name, admin as username and 1234 as password. After confirming the password you can click on "Benutzerkonto anlegen":
<img width="1792" alt="Bildschirmfoto 2023-10-13 um 10 55 39" src="https://github.com/bytebang/ecolight/assets/80470097/e1465915-e1cc-4197-b782-13415cc9dc77">
Now you have to fill in where you are from:
<img width="1792" alt="Bildschirmfoto 2023-10-13 um 10 54 16" src="https://github.com/bytebang/ecolight/assets/80470097/92c0caa4-ff93-4049-8312-3873a0b48540">
In our example we used Leoben. If you choose the your city from the dropdownmenu you can click on "Weiter":
<img width="1792" alt="Bildschirmfoto 2023-10-13 um 10 54 31" src="https://github.com/bytebang/ecolight/assets/80470097/c1bf6bfd-30f0-4713-a0d7-c7bcf110e5c5">
Now you have to select which data and statistics should be send to the Home Assistant Team to improve Home Assistant:
<img width="1792" alt="Bildschirmfoto 2023-10-13 um 10 56 00" src="https://github.com/bytebang/ecolight/assets/80470097/9e023f1d-9db2-4387-8811-57a154edf288">
At this Window just click on "Fertig" to complete the configuration:
<img width="1792" alt="Bildschirmfoto 2023-10-13 um 10 57 17" src="https://github.com/bytebang/ecolight/assets/80470097/587b3901-46d2-4223-9282-bd5c98a075d9">
Now you have to login with the credentials you specified before and click on "Anmeldung":
<img width="1792" alt="Bildschirmfoto 2023-10-13 um 10 57 24" src="https://github.com/bytebang/ecolight/assets/80470097/417a98c8-ad8d-4a83-89af-32789a89b508">
This is the Homescreen of Home Assistant:
<img width="1792" alt="Bildschirmfoto 2023-10-13 um 10 57 33" src="https://github.com/bytebang/ecolight/assets/80470097/52b4c0b9-cf84-4ba9-b2ee-358766f6bce4">

