# Creazione di un container MongoDB  

Aggiungi una cartella mongo-server e al suo interno un file init-db.js

[[https://user-images.githubusercontent.com/45386801/158393661-6b5e7188-d448-4430-a16e-ddba1426375f.png | width= 100px]]

copia il contenuto del file **init-db.js**

```javascript
db = db.getSiblingDB("animal_db");
db.animal_tb.drop();

db.animal_tb.insertMany([
    {
        "id": 1,
        "name": "Lion",
        "type": "wild"
    },
    {
        "id": 2,
        "name": "Cow",
        "type": "domestic"
    },
    {
        "id": 3,
        "name": "Tiger",
        "type": "wild"
    },
]);
```

Il file serve a creare un piccolo DB per la nostra applicazione alla creazione del container

Aggiungi al file docker-compose.yml un servizio mongo-server
```yaml
mongo-server:
    image: mongo:latest     #Possiamo specificare 'immagine anche da qui senza usare un Dockerfile
    hostname: test_mongodb  #cambia l'hostname da mongo-server a test_mongo
    environment:            #setta alcune variabili d'ambiente
      - MONGO_INITDB_DATABASE=animal_db
      - MONGO_INITDB_ROOT_USERNAME=root
      - MONGO_INITDB_ROOT_PASSWORD=pass
    volumes:
      #Crea un nuovo bineded volume per il container di mongoDB (condividento il file init-db.js)
      # https://stackoverflow.com/questions/42912755/how-to-create-a-db-for-mongodb-container-on-start-up
      - ./mongo-server/init-db.js:/docker-entrypoint-initdb.d/init-db.js:ro    
    ports:
      - 27017:27017
```
Verifica che i tre servizi vengano avviati dal comando `**docker-compose up**`

***

# Vediamo se il DB è installato correttamente

Per prima cosa apri un nuovo terminale con il comando `docker ps` scopri qual è l'id del container mongodb ed esegui il comando sh (apre un terminale) su quel container
`docker exec -it container_ID sh`
![immagine_2022-03-15_142809](https://user-images.githubusercontent.com/45386801/158387938-df9ed9f9-7739-4d5c-acf6-16eb585cd134.png)

Nella shell dei comandi appena aperta Abilitare l'autenticazione a mongo db
`# mongod --auth`

A questo punto entriamo nella shell dei comandi di mongo db (se hia perso il filo delle shell aperte guarda il disegno sotto)

`> mongosh`

[[https://user-images.githubusercontent.com/45386801/158390249-a4c751e4-7c83-4564-b2f9-af83001739aa.png | width= 200 ]]

A questo punto autentichiamoci all'interno della mongo shell (**Nota**: usiamo le credenziali impostate nelle variabili d'ambiente nel file docker-compose.yml)

[[https://user-images.githubusercontent.com/45386801/158390902-a15ec754-00cd-4aac-81d4-f28ba3546ab5.png | widht= 80px]] 

Con il comando `use animal_db` collegati al db creato all'avvio del container

Usa `show collections` per vedere l'elenco delle collections presenti e poi fai una find 

![immagine_2022-03-15_144731](https://user-images.githubusercontent.com/45386801/158391664-da1760d5-de70-4265-927c-e80b476967a1.png)


***

# Colleghiamo il Server Python al DB Mongo

importa pymongo e aggiungi due funzioni al progetto python

```python
from pymongo import MongoClient

#Creo una funzione che posso riciclare ogni volta che devo accedere al DB
def get_db():
    client = MongoClient(host='test_mongodb',
                         port=27017, 
                         username='root', 
                         password='pass',
                        authSource="admin")
    db = client["animal_db"]
    return db

#Creo una route per ottenere tutti gli animali
@app.route('/animals')
def get_stored_animals():
    db=""
    try:
        db = get_db()
        _animals = db.animal_tb.find()
        animals = [{"id": animal["id"], "name": animal["name"], "type": animal["type"]} for animal in _animals]
        return jsonify({"animals": animals})
    except:
        pass
    finally:
        if type(db)==MongoClient:
            db.close()
```

***

# Variabili d'ambiente
Ora vogliamo evitare di inserire i dati sulle credenziali per il db all'interno del nostro codice python, ma passare i dati attraverso il docker compose come abbiamo fatto per il DB

[[https://user-images.githubusercontent.com/45386801/158434792-1fcaaa82-8839-4642-8e64-56902183527d.png | width=300px]]

Modifica il file docker-compose.yml come nell'immagine

Aggiungi una nuova route al codice python (e importa anche il modulo os per accedere alle variabili)

```python
import os 
....
#Verifico di poter leggere le variabili d'ambiente impostate nel file docker-compose.yml
@app.route('/environment')
def env():
    return jsonify(
            {"env":[
                {"MONGO_INITDB_DATABASE": os.environ["MONGO_INITDB_DATABASE"]},
                {"MONGO_INITDB_ROOT_USERNAME": os.environ["MONGO_INITDB_ROOT_USERNAME"]},
                {"MONGO_INITDB_ROOT_PASSWORD": os.environ["MONGO_INITDB_ROOT_PASSWORD"]}
            ]})
```

**Verifica di poter vedere accedere alle variabili d'ambiente** (Ovviamente questo è super insicuro, e in un progetto reale non andrebbe fatto)

[[https://user-images.githubusercontent.com/45386801/158435550-36176530-e2a5-4a3a-a2fa-e79cd22aef74.png | width=250px]]


***

## Rispondi alle seguenti domande
1. A cosa servono e come si dichiarano le variabili d'ambiente in un docker compose file?
2. Quale libreria viene utilizzata in python per recuperare le variabili d'ambiente?
3. Qule notazione viene usata in python per recuperare una specifica variabile d'ambiente?
4. Come si cambia l'host-name di un container all'interno di una rete docker?
5. A cosa serve il binded volume creato nel containe MongoDB?

## Esercizio

Modifica il progetto python in modo che legga le configurazioni per MongoDB nelle variabili d'ambiente

Se hai problemi [qui trovi il progetto python completo](https://gist.github.com/malizia-g/4db6394e70a3d6656f8d6937995ca06a)

## Esercizio avanzato (permette di saltare la verifica)

Modifica il progetto in modo che funzioni allo stesso modo con Mysql
***



 

