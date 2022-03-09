# Angular in Docker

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
RUN npm i -g @angular/cli
#A questo punto copia il restante contenuto della cartella
COPY . .
EXPOSE 4200
CMD ["ng", "serve", "--host", "0.0.0.0", "--disable-host-check"]
```
Ora costruiamo l'immagine: `docker build -t client .`

e lanciamola `docker run -p 4200:4200 client`

[[https://user-images.githubusercontent.com/45386801/157482444-1d8caf9d-f909-4fde-bc76-db56c6d648d8.png | width=600px]]

Tutto molto bello, ma ora assicurati di saper spiegare il significato di questa immagine a un compagno (ovviamente l'immagine fa riferimento a quanto fatto sopra)

[[https://user-images.githubusercontent.com/45386801/157486007-1c37589c-36b2-4407-8fde-1f804351e5f9.png| width= 600px]]

## Docker-compose e Binded-Volume
A questo punto ogni volta che modifichiamo un file dovremmo rifare una bild dell'imagine per riportare le modifiche nel container. Per evitare questa scocciatura, di solito si usa un binded-volume.
In pratica condividiamo una porzione di disco tra la cartella sul sistema operativo che stiamo usando e il container.

**Crea un file docker-compose.yml** fuori dal progetto client

[[https://user-images.githubusercontent.com/45386801/157490152-2a0579c7-6280-4bc9-ab42-a634aae7bbf3.png |width=200px]]


