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

Modifichiamo il docker-compose.yml aggiungendo il servizio di nginx

![image](https://github.com/malizia-g/docker-gitpod/assets/90761259/4a4df877-9aa8-4fa5-8651-55d7be781051)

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


Tutte le chiamate ora possono essere fatte attraverso nginx, ma questo significa due cose
1. Sono tutte chiamate allo stesso URL.
2. Le chiamate da Nginx verso gli altri servizi sono all'interno di una rete locale.

Questo semplifica notevolmente le cose: Prima di tutto non dobbiamo più esporre le porte dei nostri servizi.

Secondo: Non dobbiamo più preoccuparci di chiamate cross origin, perchè sia l'interfaccia dell'applicazione che le chiamate asincrone al server python per il Browser sono chiamate allo stesso URL (quello di Nginx)

<img width="516" alt="image" src="https://user-images.githubusercontent.com/45386801/174982512-c8555990-85c9-4dc6-8357-eb6b027f33b6.png">

Terzo: Dato che l'app angular e l'app python dal punto di fista del browser hanno lo stesso URL, possiamo usare un percorso relativo per fare le richieste al server.

<img width="504" alt="image" src="https://user-images.githubusercontent.com/45386801/219030858-4ee21841-ce44-4a30-9c52-bebbbd712b36.png">

Infatti al percorso relativo (in giallo) verrà appaeso l'URL di Nginx (in verde)

<img width="844" alt="image" src="https://user-images.githubusercontent.com/45386801/219031961-a44d90e0-e778-4a86-8814-8fc82e54d43f.png">


- Avvia l'applicazione e verifica che funzioni. 
- Apri un altro browser (ad esempio se usi Chrome per gitpod apri Edge).

Verifica di non poter accedere direttamente al server python o al server Angular 
[[https://user-images.githubusercontent.com/45386801/159542025-8b2b644b-f89c-468a-bf06-14d24d18db97.png]]

### In conclusione

[[https://user-images.githubusercontent.com/45386801/159542592-e3198683-eff4-40ba-8599-866a2eaa8da6.png | width = 500 px]]

## Bug fixing
Se controlli la console, dovresti trovare un errore come quello in figura

[[https://user-images.githubusercontent.com/45386801/159954221-e40460ec-20d6-4486-b599-5c380fc9a107.png | width = 300]]

Infatti in fase di sviluppo Angular apre una connessione websocket tra client e server per aggiornare automaticamente l'interfaccia web ogni volta che viene modificato il codice. 
Ma ora tra il Browser e il server Angular c'è di mezzo Nginx. Quindi dobbiamo dire a Nginx di redirigere le richieste alla route /ws verso il server Angular

Modifica la seguente location nel file default.conf
```nginx
location / {
    proxy_pass http://client;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;

    proxy_http_version 1.1;
    proxy_cache_bypass $http_upgrade;
}
```

Ributta su tutto con `docker-compose up --build` e verifica di non avere più l'errore con websocket

Se qualcosa non va, trovi il codice completo per questa lezione [qui](https://github.com/malizia-g/docker-gitpod/tree/05-Nginx)











