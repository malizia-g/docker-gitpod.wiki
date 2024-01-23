# Update the Angular App

A questo punto vogliamo vedere anche sul client Angular le informazioni sugli animali, di seguito viene riportato un esempio del flusso dati che vogliamo ottenere

[[https://user-images.githubusercontent.com/45386801/158592187-3bad7445-27a2-4659-9621-8af4e94f1f8b.png | width = 500px]]

1. Il browser ottiene l'interfaccia della web app
2. Il browser ottiene l'interfaccia
3. Il l'interfaccia client chiede (attraverso il browse``r) i dati al server python
4. Il server chiede i dati al DB
5. Il db risponde con i dati
6. Il server python ritorna i dati richiesi all'interfaccia client (sempre attraverso il browser)

Componi il progetto con `docker-compose up`

### Crea un nuovo servizio nell'app angular `ng g s animals`

<!---
Ora svolgi le seguenti operazioni

1. Cerca l'id del container client `docker ps`
2. Collega un terminale al container `docker attach -it CONTAINER_ID sh`
3. Crea un nuovo servizio nell'app angular `ng g s animals`

[[https://user-images.githubusercontent.com/45386801/158589253-797724b3-c66d-4863-b30e-9596d9b182ae.png | width = 500px]]

Apri un terminale in gitpod nella cartella app e consenti anche a vscode di accedere al file appena creato
(Ricorda che il file è stato creato dentro il container e per default non può essere modificato dall'esterno)

![immagine_2022-03-16_141144](https://user-images.githubusercontent.com/45386801/158597358-7b0e29f4-adb9-48cc-9d27-30d7266c063c.png)
-->

Modifica il file **animal.service.ts** come segue:

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { environment } from 'src/environments/environment';

@Injectable({
  providedIn: 'root'
})
export class AnimalsService {

  constructor(private http: HttpClient) { }

  //Il metodo fa una chiamata Http al server
  getAnimals() {
    return this.http.get<VettAnimal>(environment.baseUrlServer + 'animals');
  }
}

/*
Definisco il tipo di dato che mi aspetto di ricevere dal server 
"animals": [
  {
    "id": 1,
    "name": "Lion",
    "type": "wild"
  },
  ....
  }
]*/

export interface VettAnimal {
  [animals: string]: Animal[]
}
export interface Animal {
  id: string;
  name: string;
  type: any;
}

```

Modifica il file **environment/environment.ts** aggiungendo l'URL del tuo server
D'ora in poi potremo usare la variabile environment.baseUrlServer per specificare l'URL del server (in modo da poterla riusare dove ci serve)

```json
export const environment = {
  production: false,
  baseUrlServer: 'TUO_SERVER_URL'
};
```


Modifica il file app.component.ts come segue
```typescript

import { Component } from '@angular/core';
import { AnimalsService } from './animals.service';
import { Animal, VettAnimal } from './animals.service';
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'client';
  data = new Array<Animal>();
  //Mi faccio iniettare l'animal servce
  constructor(private animalService : AnimalsService)
  {
    //Mi sottoscrivo al servizio
    this.animalService.getAnimals().subscribe(
      (data: VettAnimal)=>{this.data = data['animals']}
    )
  }
}
```
Modifica il file **app.component.html** come segue

```html
<h1>hello world!</h1>
<ul>
    <li *ngFor = "let animal of data">
        {{animal.id}} - {{animal.name}} - {{animal.type}}
    </li>
</ul>
```

Verifica che tutto funzioni fino a qui

## Inviare nuovi dati al server

Per prima cosa crea una form che possa raccogliere i dati dall'utente (nome dell'animale e tipo)
**app.component.html**
```html
<!--Crea una reactive form-->
<section>
    <h1>Reactive Form Example:</h1>
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
        <p>
            <label>Animale Name</label>
            <input type="text" formControlName="name">
        </p>
        <p>
            <label>Animal Type</label>
            <input type="text" formControlName="type">
        </p>
        <p>
            <button type="submit">Submit</button>
        </p>
    </form>
</section>
```
**app.component.ts**
```typescript

  //Per la reactive form creo due proprietà che conterranno i valori delle caselle di testo
  form = new FormGroup({
    "name": new FormControl(),
    "type": new FormControl(),
  });

  onSubmit() {
    console.log("reactive form submitted");
    console.log(this.form.controls['name'].value);
    console.log(this.form.controls['type'].value);
  }
```

**app.module.ts**

```typescript
imports: [
    BrowserModule,
    HttpClientModule,
    ReactiveFormsModule //<-- aggiungi questo import
  ],
```

## Inviare i dati al server
aggiungi il seguente metodo al file **animal.service.ts**

```typescript
  httpOptions = {headers: new HttpHeaders({ 'Content-Type': 'application/json' })};
  sendNewAnimal(animal : Animal) : Observable<Animal>
  {
    return this.http.post<Animal>(environment.baseUrlServer + 'newAnimal',animal,this.httpOptions)
  }
```

Modificare come segue il metodo onSubmit dell'**app.component.ts**
```typescript
onSubmit() {
    console.log("reactive form submitted");
    console.log(this.form.controls['name'].value);
    console.log(this.form.controls['type'].value);
    let a : Animal = {
      "id": '0',
      "name":this.form.controls['name'].value,
      "type": this.form.controls['type'].value
    };

    //Quando ricevo una risposta dal server aggiorno l'id dell'animale e lo invio al vettore data
    this.animalService.sendNewAnimal(a).subscribe(
      (data)=>{
        console.log(data);
        a.id = data['id'];
        this.data.push(a);
      }
    )
  }
```

aggiungere il seguente metodo al progetto python

```python
@app.route('/newAnimal', methods = ['POST'])
def newAnimal():
    db=""
    db = get_db() #Ottengo l'istanza del DB
    #Cerco l'id maggiore 
    last_animal = db.animal_tb.find_one(sort=[("id", -1)])
    #print(last_animal, flush=True) # In caso di test aggiungere Flush
    #aggiorno l'id
    request.json['id'] = int(last_animal['id']) + 1 
    #inserisco la richiesta
    x = db.animal_tb.insert_one(request.json)
    #creo la risposta per il client
    resp = app.response_class(
        response= json.dumps({"id":request.json['id'], "name":request.json['id'], "type":request.json['type']}),
        status=200,
        mimetype='application/json'
    )
    return resp
```

Se qualcosa non va trovi il codice completo [qui](https://github.com/malizia-g/docker-gitpod/tree/04-update-the-app)
