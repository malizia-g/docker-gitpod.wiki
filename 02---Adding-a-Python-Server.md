# Adding a Python Server

Ora creiamo una cartella server per il nostro progetto python

Crea una cartella server e al suo interno crea i seguenti 3 file

[[https://user-images.githubusercontent.com/45386801/158024311-904aa354-e905-42b8-91d1-4580744ed5cf.png | width = 150px]]

Crea un micro server nel file **app.py**
```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/')
def ping_server():
    return "Welcome to the world of animals."

if __name__=='__main__':
    app.run(host="0.0.0.0", port=5000)
```

Nel file **requirements.txt** definiamo le librerie da installare

```
flask
pymongo
```

Infine configuriamo il **Dockerfile**
```Dockerfile
FROM python:3
#Definisce la working directory del container
WORKDIR /app 

#Copia requirements.txt e installa le dipendenze
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

#Copia tutta la cartella server
COPY . .

#Espone la porta 5000
EXPOSE 5000

#Avvia il server python
CMD [ "python", "./app.py" ]
```

* Fai una build dell'immagine
* Fai una run dell'immagine (mappando la porta del container con la porta del sistema operativo locale)
* Verifica che funzioni

[[https://user-images.githubusercontent.com/45386801/158024594-0be57079-879c-4e67-8a11-f0d8f9a1013d.png| width = 400]]


***

# Aggiungiamo il server al file docker-compose

* Prova a farlo tu prendendo spunto dal servizio client (ricorda che python non ha i node_modules)
* Se non riesci guarda [qui](https://gist.github.com/malizia-g/644efa4423f5f5faaba7e1981fe50382)

***

# Modificare l'applicazione python senza dover rilanciare ogni volta il container
Ora vogliamo poter lavorare sul codice python proprio come facciamo con angualr, in modo che l'applicazione venga riavviata a ogni modifica.
Per questo possiamo usare nodemon e quindi node. 
Dobbiamo quindi modificare il Dockerfile del server.

* Cerca su dockerhub un'immagine che contenga sia node che python.
* Modifica il Dockerfile in modo che 
  * usi questa immagine
  * installi nodemon
  * faccia partire l'applicazione con il comando `nodemon TUO_FILE.py`

[Se hai problemi guarda qui](https://gist.github.com/malizia-g/973b878b703776a6aa56cc22028e4d82)

# I due processi si parlano?
* Avvia una Shell sul container del client
`docker exec -it SERVER_ID sh `
fai un ping al server (NB! non ci serve conoscere l'ip del server perchè docker crea automaticamente una rete tra tutti i servizi dello stesso docker-compose file. L'host-name di ogni servizio è lo stesso del servizi. In figura api-server)

<img width="305" alt="image" src="https://github.com/malizia-g/docker-gitpod/assets/45386801/63c92d61-1411-4f9b-b7a2-75070854b5ec">


# Fai una chiamata http da Angular al server
Come al solito possiamo creare una chiamata asincrona da Angular verso il server Python a patto di abilitare le chiamate CORS

* Per prima cosa aggiungi flask-cors all'elenco dei requirements di python
* Crea una route '/simple_json' nel server python che ritorna un json a caso
* Fai una chiamata dal client Angular all'URL Gitpod del server Python e visualizza il risultato  (in questo caso non possiamo usare l'host name perchè sviluppando tramite gitpod siamo obbligati a usare https)


<details>
  <summary>Vedi la soluzione</summary>

**requirements.txt**
`flask-cors`

**app.py**
```Python
#Aggiungi queste parti
from flask_cors import CORS

app = Flask(__name__)
CORS(app)

...
@app.route('/simple_json')
def simple_json():
    return jsonify('{saluto:ciao}')
```

**app.component.ts**
```Typescript
constructor(private http: HttpClient)
  {
    this.http.get("TUO_URL/simple_json")
    .subscribe(
      (data) => this.data = data
    )
  }
```

</details>

***
## Rispondi alle seguenti domande
1. Quale immagine di partenza hai usato per Python (clausula FROM)
2. Per quale ragione è possibile pigare un container tramite il suo nome?
3. A cosa serve la clausula -it del comando exec?
4. Per quale ragione non è possibile usare l'host name del server per fare una chiamata tra client e server all'interno della rete Docker
***


[Soluzione completa fino a qui](https://github.com/malizia-g/docker-gitpod/tree/02-angular-python)






