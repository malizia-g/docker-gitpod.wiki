# Redis 

Ora vogliamo modificare l'applicazione in modo da poter segnare ogni volta a cui un animale viene dato da mangiare.
Dato che gli animali digeriscono e dobbiamo nutrirli nuovamente, possiamo pensare di usare un DB come redis per salvare temporaneamente i dati su queste informazioni. 

![immagine_2022-03-26_162103](https://user-images.githubusercontent.com/45386801/160246015-ca743e81-67f6-4237-9d43-50da097e7174.png)


Per prima cosa crea un nuovo componente Angular, aprendo un nuovo terminale nel container client.
Usa docker ps per trovare gli id attivi

![immagine_2022-03-25_113724](https://user-images.githubusercontent.com/45386801/160105252-7c713996-c6fc-4c37-a9f2-5fc9234373ec.png)

Usa docker exec per avviare la shell

[[https://user-images.githubusercontent.com/45386801/160105384-2fcc1ec7-c298-4f0a-8108-e7cb3b77e5f7.png]]

Infine crea il componente
![immagine_2022-03-25_113905](https://user-images.githubusercontent.com/45386801/160105531-80c03ea2-b4a6-433a-b3d8-93476c35426e.png)

Apri un terminale in gitpod nella cartella app e consenti anche a vscode di accedere al file appena creato (Ricorda che il file è stato creato dentro il container e per default non può essere modificato dall'esterno)

![immagine_2022-03-25_133611](https://user-images.githubusercontent.com/45386801/160121895-41d914db-16f8-43ec-a548-cee9ab2e3069.png)

Usiamo il componente animale per visualizzare l'animale.

Aggiungi una proprietà animale e un metodo nutri al componente `animal.component.ts`
```typescript
 @Input() animal : Animal = undefined!
....
nutri()
{
    //Qui andrà una chiamata al server che invierà l'informazione al server python
}
```
Nell'html visulaizza l'animale e il bottone per nutrirlo

```html
{{animal.id}} - {{animal.name}} - {{animal.type}} 
<button (click)="nutri()">nutri</button>
```

Infine modifica l'app.component.html in modo che usi il componente appena creato

```html
<ul>
    <li *ngFor = "let animal of data">
        <app-animal [animal]="animal"></app-animal>
    </li>
</ul>
```

**Verifica che tutto funzioni come prima**

## Aggiungere Redis Al dockerfile

Aggiungiamo l'immagine di redis al docker file e creiamo le variabili d'ambiente per la connessione (modifica tutte le parti selezionate),
[Qui trovi il docker-compose file completo](https://gist.github.com/malizia-g/fb021c2721a55aecf8d5952601f23a2d), sotto un'immagine con le modifiche approtate

<img width="431" alt="update_img" src="https://github.com/malizia-g/docker-gitpod/assets/45386801/2f01f27c-9b53-4461-9303-76d66acf3d37">

# Connettere il server Python a redis

Per prima cosa aggiungiamo redis ai requirements

[[https://user-images.githubusercontent.com/45386801/160233540-02b290f5-3d4a-4314-955e-824ce5412d90.png | width = 150]]

Crea i due seguenti metodi sul server python
```python
def get_redis(): #Ottengo un'stanza della libreria redis
    return redis.Redis(host=os.environ["REDIS_HOST"], port=os.environ["REDIS_PORT"], db=0)

@app.route('/feedAnimal', methods = ['POST'])
def feedAnimal():
    r = get_redis()
    food_qty = r.incr(request.json['id'], 1)   #Incremeta la quantità di cibo fornita a un animale di una unità
    #print(food_qty, flush=True) # In caso di test aggiungere Flush
    resp = app.response_class(  #Creo una risposta da inviare al client come conferma
        response= json.dumps({"id":request.json['id'], "food_qty":food_qty}),
        status=200,
        mimetype='application/json'
    )
    return resp
```

# Verifichiamo che tutto funzioni

Esegui il comando `docker-compose up --build`

Poi apri un nuovo terminale, scopri l'id del servizio redis e apri una bash su quel container

`$ docker exec -it YOUR_REDIS_CONTAINER_ID bash`

In seguito testiamo redis con la sua cli, inseriamo un valore e poi lo leggiamo

```bash
root@a7676649e9e9:/data# redis-cli
127.0.0.1:6379> set mykey somevalue
OK
127.0.0.1:6379> get mykey
"somevalue"
127.0.0.1:6379> 
```

Ora controlliamo se il servizio python riesce a contattare il servizio redis

* Apri una bash sul container python `docker exec -it YOUR_SERVER_API_CONTAINER_ID bash`
* Esegui un ping sull'host redis e verifica che funzioni

```bash
root@19e3c1341523:/app# ping redis
PING redis (172.18.0.4) 56(84) bytes of data.
64 bytes from docker-gitpod-redis-1.docker-gitpod_shared-network (172.18.0.4): icmp_seq=1 ttl=64 time=0.085 ms
64 bytes from docker-gitpod-redis-1.docker-gitpod_shared-network (172.18.0.4): icmp_seq=2 ttl=64 time=0.064 ms
64 bytes from docker-gitpod-redis-1.docker-gitpod_shared-network (172.18.0.4): icmp_seq=3 ttl=64 time=0.053 ms
```

* Esegui una HTTP POST attraverso [CURL](https://curl.se)

`curl -X POST -H "Content-Type: application/json"  -d '{"id": "1"}' http://localhost:5000/feedAnimal`

```bash
root@19e3c1341523:/app# curl -X POST -H "Content-Type: application/json"  -d '{"id": "1"}' http://localhost:5000/feedAnimal
{"food_qty": 3, "id": "1"}
```
Ecco una breve spiegazione di quello che hai fatto
![immagine_2022-03-26_110454](https://user-images.githubusercontent.com/45386801/160234688-c02aff84-f815-499f-b0ee-ad291fa23bf9.png)

# Nutriamo gli animali

Per prima cosa crea un'interfaccia per ricevere la quantità di cibo ricevuta da ogni animale nella cartella models (chiama il file foodData.model.ts)

```typescript
export interface FoodData
{
    id : number;
    food_qty: number;
}
```

Nel file animal.service.ts aggiungi un metodo per inviare cibo agli animali

```typescript
nutri(animal : Animal) : Observable<FoodData>
  {
    return this.http.post<FoodData>(environment.baseUrlServer + '/api/feedAnimal', animal,this.httpOptions)
  }
```

Nel file animal.component.ts usiamo il metodo nutri alla pressione del bottone

```typescript
export class AnimalComponent {

  @Input() animal : Animal = undefined!
  foodData : FoodData = undefined!
  
  constructor(private animalService : AnimalsService) { }

  nutri()
  {
    this.animalService.nutri(this.animal).subscribe(
      data=> this.foodData = data
    )
  }
}
```
Infine nel file animal.component.html mostriamo il cibo dato ad ogni animale

```html
{{animal.id}} - {{animal.name}} - {{animal.type}} -
<button (click)="nutri()">feed</button> -
<span *ngIf="foodData != undefined">{{foodData.food_qty}} </span> kg of food today
```

Verifica che tutto funzioni. Se qualcosa non va, trovi il codice completo [qui](https://github.com/malizia-g/docker-gitpod/tree/06-Redis)


** NOTA: ** Per quale motivo NON devi più impostare l'URL su cui è in ascolto nginx tra le variabili d'ambiente di Angular?
![immagine_2022-03-26_161637](https://user-images.githubusercontent.com/45386801/160245883-5aa5504e-790a-4f60-b954-cb10d5e952a1.png)
