# Nginx
Nginx, pronunciato “engine-ex”, è un web server open source che, a cominciare dal suo successo iniziale come server, è ora utilizzato anche come proxy inverso, cache HTTP e bilanciatore di carico.

Utilizzeremo Nginx per 'smistare' le richieste che il browser fa all'applicazione backend. 
Tutte le richieste http 'standard' servono per ottenere l'interfaccia Anguar.
Quelle che iniziano con /api saranno smistate al server python per ottenere dati.

[[https://user-images.githubusercontent.com/45386801/159463143-356fab32-cfdc-4ea6-9b8a-e56a8b98ee02.png | width=300px]]

Crea una cartella `nginx`, al suo interno crea i seguenti file
* default.conf
* Dockerfile

![immagine_2022-03-22_153039](https://user-images.githubusercontent.com/45386801/159505633-3dfc3ad0-fa69-4c65-9254-cd31241eb22e.png)

Il **Dockerfile** è molto semplice, si scarica l'immagine di nginx e si copia il file default.conf nel container

```Dcokerfile
FROM nginx
COPY ./default.conf /etc/nginx/conf.d/default.conf
```


Il file **default.conf**

Con i due upstream specifichiamo a nginx gli indirizzi di client e server. Ricordati che il nome del container è anche il nome dell'host sulla rete Docker (infatti dovremo modificare il nome del servizio server in api-server)


```nginx
upstream client
{
    server client:4200;
}

upstream api-server
{
    server api-server:5000;
}

server
{
    listen 8080;

    location / {
        proxy_pass http://client;
    }

    location /api {
        rewrite /api/(.*) /$1 break;
        proxy_pass http://api-server;
    }
}
```


Analizziamo la configurazione di nginx
[[https://user-images.githubusercontent.com/45386801/159511318-5aab385a-5d23-4a18-bc73-69dd2d315af5.png | width = 700px]]

NOTA:
Dobbiamo modificare il file docker-compose.yml perché 'server' è una parola chiave di nginx

```nginx
upstream api-server
{
    server api-server:5000;
}
```
[[https://user-images.githubusercontent.com/45386801/159517396-0299bca5-c2f5-4e58-afbd-0c6decab55f5.png | width = 300]]

