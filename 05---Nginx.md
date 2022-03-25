# Nginx
Nginx, pronunciato “engine-ex”, è un web server open source che, a cominciare dal suo successo iniziale come server, è ora utilizzato anche come proxy inverso, cache HTTP e bilanciatore di carico.

Utilizzeremo Nginx per 'smistare' le richieste che il browser fa all'applicazione backend. 
Tutte le richieste http 'standard' servono per ottenere l'interfaccia Anguar.
Quelle che iniziano con /api saranno smistate al server python per ottenere dati.

[[https://user-images.githubusercontent.com/45386801/159463143-356fab32-cfdc-4ea6-9b8a-e56a8b98ee02.png | width=400px]]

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
**docker-compose.yml**
[[https://user-images.githubusercontent.com/45386801/159517396-0299bca5-c2f5-4e58-afbd-0c6decab55f5.png | width = 300]]

ora con docker-compose up, tutto dovrebbe funzionare come prima, ma cerchiamo di capire il giro delle chiamate. Per prima cosa controlla le porte aperte
[[https://user-images.githubusercontent.com/45386801/159539776-447dde94-94d4-4df6-9b1f-46989c3a0be9.png | width = 400 ]]


Tutte le chiamate devono essere fatte attraverso nginx (quindi rendi pubblica solo quella porta)

[[https://user-images.githubusercontent.com/45386801/159540600-4b200768-1999-4abc-a162-b532975747b1.png]]

Modifica il codice Angular in modo che anche l'applicazione web faccia chiamate a Nginx (come nell'immagine iniziale)

[[https://user-images.githubusercontent.com/45386801/159463143-356fab32-cfdc-4ea6-9b8a-e56a8b98ee02.png | width=400px]]

[[https://user-images.githubusercontent.com/45386801/159541146-1bd20a43-bcfd-44a7-862d-3d968298ffd6.png]]

Apri un altro browser (ad esempio se usi chrome per gitpod apri edge).
Verifica di non poter accedere direttamente al server python o al server Angular 
[[https://user-images.githubusercontent.com/45386801/159542025-8b2b644b-f89c-468a-bf06-14d24d18db97.png]]

In conclusione

[[https://user-images.githubusercontent.com/45386801/159542592-e3198683-eff4-40ba-8599-866a2eaa8da6.png | width = 500 px]]

## Bug fixing
Se controlli la console, dovresti trovare un errore come quello in figura

[[https://user-images.githubusercontent.com/45386801/159954221-e40460ec-20d6-4486-b599-5c380fc9a107.png | width = 300]]

Infatti in fase di sviluppo Angular apre una connessione websocket tra client e server per aggiornare automaticamente l'interfaccia web ogni volta che viene modificato il codice. 
Ma ora tra il Browser e il server Angular c'è di mezzo Nginx. Quindi dobbiamo dire a Nginx di redirigere le richieste alla route /ws verso il server Angular

Aggiungi la seguente location al file default.conf
```nginx
 location /ws{
        proxy_pass http://client;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
    } 
```

Ributta su tutto con `docker-compose up --build` e verifica di non avere più l'errore con websocket

Se qualcosa non va, trovi il codice completo per questa lezione [qui](https://github.com/malizia-g/docker-gitpod/tree/05-Nginx)











