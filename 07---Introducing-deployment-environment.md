# 07 - Introducing deployment environment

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

- Crea un file default.conf nella cartella client/nginx (crea la cartella nginx)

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

TODO:
- SISTEMARE LA TODO LIST
- AGGIUNGRE LA GESTIONE DELLE VARIABILI D'AMBIENTE
- FIXARE IL FEED DEGLI ANIMALI CHE E' SPARITO (FORSE NON AVEVO COMMITTATO)

References:

Implicit:
https://event-driven.io/en/how_to_buid_and_push_docker_image_with_github_actions/


Explicit:
https://blog.codecentric.de/en/2021/03/github-container-registry/