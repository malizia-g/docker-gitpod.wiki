# Creazione dell'app e del dockerfile

Per prima cosa creiamo un progetto Angular come al solito chiamato client.
Al progetto aggiungiamo un Dockerfile

[[https://user-images.githubusercontent.com/45386801/157479553-0dc3e916-235f-4299-8724-9e97294a5969.png | width=100px]]

All'interno del **Dockerfile ** scriviamo

```Dockerfile
FROM node:alpine
#/app è la cartella che conterrà tutti i file all'interno del container
WORKDIR '/app' 
#Copia e installa le dipendenze, se non ci sono cambiamenti docker recupera questa immagine dalla cache
COPY ./package.json ./   
RUN npm install
RUN npm i -g @angular/cli@**CLI_VERSION**
#A questo punto copia il restante contenuto della cartella in cui si trova il docker file (.) nella working dierctory(.)
COPY . .
EXPOSE 4200
CMD ["ng", "serve", "--host", "0.0.0.0", "--disable-host-check"]
```
**NB**
Modificare il numero della versione della angular CLI (**CLI_VERSION**) con il numero di versione  che è installato o desiderate installare su Gitpod (in figura, ad esempio, si usa la 14). 
Questo perchè le dipendenze installate in locale e nel container devono essere compatibili tra loro

<img width="304" alt="image" src="https://user-images.githubusercontent.com/45386801/211194051-56baf437-854f-4e9f-93bc-854852a7312f.png">

Ora costruiamo l'immagine: `docker build -t client .`

e lanciamola `docker run -p 4200:4200 client`

[[https://user-images.githubusercontent.com/45386801/157482444-1d8caf9d-f909-4fde-bc76-db56c6d648d8.png | width=600px]]

Tutto molto bello, ma ora assicurati di saper spiegare il significato di questa immagine a un compagno (ovviamente l'immagine fa riferimento a quanto fatto sopra).
### Riporta sul quaderno la spiegazione dell'immagine

[[https://user-images.githubusercontent.com/45386801/157486007-1c37589c-36b2-4407-8fde-1f804351e5f9.png| width= 600px]]

## Docker-compose e Binded-Volume
A questo punto ogni volta che modifichiamo un file dovremmo rifare una build dell'immagine per riportare le modifiche nel container. Per evitare questa scocciatura, di solito si usa un binded-volume.
In pratica condividiamo una porzione di disco tra la cartella sul sistema operativo che stiamo usando e il container.

**Crea un file docker-compose.yml** fuori dal progetto client

[[https://user-images.githubusercontent.com/45386801/157490152-2a0579c7-6280-4bc9-ab42-a634aae7bbf3.png |width=200px]]

```YAML
version: '3.7'
services:
  client:
      build:
        dockerfile: Dockerfile
        context: ./client
      volumes:
        #In questo modo dico a docker di usare la cartella del container /app/node_modules come volume
        #La cartella locale node_modules non verrà più copiata
        - /app/node_modules 
        #Qui mappa tutto il contenuto della cartella locale client nella cartella app dell'immagine
        #Ricorda che la WORKDIR dell'immagine è la cartella app
        - ./client:/app
      ports:
        - 4200:4200
```

Verifica che l'applicazione funzioni con il comando `docker compose up`

Modifica l'app.component.html in modo da visualizzare un 
`<h1>Hello world</h1>`

[[https://user-images.githubusercontent.com/45386801/157493705-f69523a9-bedd-4167-a07b-acf2c20c731a.png | width = 200px]]

***

### Rispondi alle seguenti domande
1. Per quale ragione viene copiato prima il file package.json e fatto npm install e successivamente tutta la cartella dell'app? 
2. Per quale ragione la versione dell'Angular Cli tra sviluppo locale e container deve corrispondere?
3. Assicurati di saper spiegare questa immagine
### Riporta sul quaderno la spiegazione dell'immagine

[[https://user-images.githubusercontent.com/45386801/157495793-5d5f2dd9-c1e8-46e5-a385-bae21ab373d9.png | width=600px]]
***



