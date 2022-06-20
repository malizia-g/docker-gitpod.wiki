In questa sezione introdurremo alcune impostazioni per preparare il progetto alla fase di deploy su un servizio cloud.

<img width="467" alt="image" src="https://user-images.githubusercontent.com/45386801/174427945-e17f1022-2fac-4fb1-b8cb-eb42942d2a0f.png">

Come si vede in figura il progetto avrà due configurazioni, una per lo sviluppo e una per la produzione. 
Il nostro API-GATWAY è costituito da un'istanza di Nginx che ovviamente sarà raggiungibilie da un URL differente a seconda che si tratti di un'istanza in fase di sviluppo o un'istanza in fase di produzione.
[Per pprofondire il concetto di API GATWAY](https://microservices.io/patterns/apigateway.html)

## Passare l'indirizzo dell'API-GATWAY dinamicamente
Per automatizzare il processo di deploy è necessario iniettare l'indirizzo dell'API-GATWAY durante la fase di build [Qui per approfondire](https://indepth.dev/tutorials/angular/inject-environment-variables) .

<img width="284" alt="image" src="https://user-images.githubusercontent.com/45386801/174472446-d8883cd4-114c-411f-b66b-ac1e063cb5c9.png">

**Svolgi i seguenti passaggi**

- Entra nella cartella del progetto client e verifica di possedere i diritti di scrittura sulla cartella node_modules con il comando `ls -l`

<img width="367" alt="image" src="https://user-images.githubusercontent.com/45386801/174473204-f896c464-facc-45eb-8390-0868ebfb609a.png">

- In caso non avessi i permessi di scrittura aggiungi tutti i permessi [(Per approfondire)](https://www.multacom.com/faq/password_protection/file_permissions.htm#:~:text=777%20-%20all%20can%20read%2Fwrite,group%2Fothers%20can%20read%20only.)

`sudo chmod -R 777 node_modules`

- Entra nella cartella client ed installa l'estensione ngx-env/builder digitando sul terminale `ng add @ngx-env/builder`
- Dovrebbe essere comparso un file in src/app/env.d.ts, modificalo come segue

```typescript
declare var process: {
  env: {
    NG_APP_ENV: string;
    NG_APP_GITPOD_WORKSPACE_URL: string;
  };
};
```

- Modifica il file docker-compose.yml nella sezione client come segue, al fine di iniettare la variabile d'ambiente GITPOD_WORKSPACE_URL (che conterrà l'URL del workspace) nella variabile NG_APP_GITPOD_WORKSPACE_URL creata nel file env.d.ts

<img width="398" alt="image" src="https://user-images.githubusercontent.com/45386801/174473415-3caa3c9e-4d0b-4f04-9fd8-52c1c12b3ec7.png">

- Modifica il file environment.ts come segue per fornire l'URL di Nginx generato dinamicamente all'applicazione in fase di build (è necessario aggiungere la porta 8080 all'indirizzo del workspace di gitpod)

```typescript
export class environment  {
  static production: false;
  static get baseUrlServer(): string
  {
    return process.env.NG_APP_GITPOD_WORKSPACE_URL.replace("https://","https://8080-")
  } 
};
```

_Workspace url vs Nginx url_

<img width="278" alt="image" src="https://user-images.githubusercontent.com/45386801/174473989-d51461f2-e3f9-4b7f-a4c0-8607eb8d5f18.png"> |
<img width="278" alt="image" src="https://user-images.githubusercontent.com/45386801/174474009-e89ab095-077c-4b2c-8cb1-0767c36e5431.png">

A questo punto dovrebbe funzionare tutto come prima, prova a eseguire un `docker compose --build`

## Aggiungere una nuova istanza di Nginx come web server

A questo punto è necessario sostituire il server di sviluppo che avviamo con il comando `ng serve` (che svolge un sacco di operazioni inutili in fase di produzione) con un web server adatto. Fortunatamente Nginx oltre a fungere da reverse-proxy, può essere configurato come webserver.

<img width="398" alt="image" src="https://user-images.githubusercontent.com/45386801/174474757-47f40c71-379d-4fb4-9ffd-da7addf595b5.png">

**Svolgi i seguenti passaggi**

- Crea un file default.conf nella cartella client/nginx (crea la cartella nginx). Questo file serve a configurare Nginx

<img width="179" alt="image" src="https://user-images.githubusercontent.com/45386801/174475289-80399d0a-386e-4e4c-9db1-3b7879a05cd9.png">

```javascript
server {
  listen 4200;
 
  location / {
    root /usr/share/nginx/html;
    index index.html index.htm;
    try_files $uri $uri/ /index.html;
  }
}
```

## Creazione di due Dockerfile per la Produzione

- A questo punto crea un Dockerfile nella cartella client che specifichi le configurazioni per il deploy.

<img width="159" alt="image" src="https://user-images.githubusercontent.com/45386801/174570853-655cea20-d575-47ff-96d1-09a7d105bb83.png">

```Dockerfile
# Costruiamo un'immagine  in due step. Il primo step è chiamato builder (as builder)
FROM node:17-alpine as builder
#/app è la cartella che conterrà tutti i file all'interno del container
WORKDIR '/app' 
#Copia e installa le dipendenze, se non ci sono cambiamenti docker recupera questa immagine dalla cache
COPY ./package.json ./   
RUN npm install
#A questo punto copia il restante contenuto della cartella
COPY . .
#Visto che non installiamo la Angular cli in fase di produzione, non abbiamo 
# a disposizione il comando ng [https://github.com/angular/angular-cli/issues/13560]
RUN npm run build -- --prod

#Il secondo step dell'immagine 
FROM nginx
EXPOSE 4200
COPY ./nginx/default.conf /etc/nginx/conf.d/default.conf
#Si copia il progetto nella cartella da cui nginx pesca i file html
COPY --from=builder /app/dist/client /usr/share/nginx/html
```

Try to build the image `docker build -t prod-client -f Dockerfile.prod .`
and run it `docker run -p 4200:4200 prod-client`

<img width="499" alt="image" src="https://user-images.githubusercontent.com/45386801/174578557-93473f08-10a9-4326-bc2d-109360a949bf.png">

Ovviamente l'applicazione non funzionerà perchè non abbiamo fornito le variabili d'ambiente

- Crea un Dockerfile.prod per la produzione anche nella cartella server e aggiornalo in modo che non usi più nodemon per avviare l'applicazione server (in realtà creare un'app python in produzione sarebbe un po' più complesso, ma possiamo farci andare bene il concetto).

<img width="194" alt="image" src="https://user-images.githubusercontent.com/45386801/174599470-00a79911-3e0f-4499-8727-2a7a4474f264.png">

## Creiamo un docker-compose-prod.yml file per testare il progetto in configurazione deploy
- Crea una copia del file docker-compose.yml e rinominalo come docker-compose.prod.yml

```yaml
client:
      build:
        # Usiamo il Dockerfile per la produzione
        dockerfile: Dockerfile.prod
        context: ./client
      volumes:
        - /app/node_modules 
        - ./client:/app 
      environment:
      #Inietto la variabile d'ambiente con l'URL di Gitpod
        - NG_APP_GITPOD_WORKSPACE_URL=${GITPOD_WORKSPACE_URL}
      ports:
        - 4200:4200
      networks:
      - shared-network
```

A questo punto testa l'intera applicazione e verifica che funzioni
`docker compose -f docker-compose-prod.yml up`

TODO:

- FIXARE IL FEED DEGLI ANIMALI CHE E' SPARITO (FORSE NON AVEVO COMMITTATO)

References:

Implicit:
https://event-driven.io/en/how_to_buid_and_push_docker_image_with_github_actions/


Explicit:
https://blog.codecentric.de/en/2021/03/github-container-registry/