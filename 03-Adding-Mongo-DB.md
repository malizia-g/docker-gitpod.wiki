Per prima cosa apri un nuovo terminale con il comando `docker ps` scopri qual è l'id del container mongodb ed esegui il comando sh (apre un terminale) su quel container
`docker exec -it container_ID sh`
![immagine_2022-03-15_142809](https://user-images.githubusercontent.com/45386801/158387938-df9ed9f9-7739-4d5c-acf6-16eb585cd134.png)

Nella shell dei comandi appena aperta Abilitare l'autenticazione a mongo db
`# mongod --auth`

A questo punto entriamo nella shell dei comandi di mongo db (se hia perso il filo delle shell aperte guarda il disegno sotto)

`> mongo shell`

[[https://user-images.githubusercontent.com/45386801/158390249-a4c751e4-7c83-4564-b2f9-af83001739aa.png | width= 200 ]]
