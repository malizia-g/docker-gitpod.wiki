# Redis 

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
<button (click)="nutri()"]>nutri</button>
```

Infine modifica l'app.component.html in modo che usi il componente appena creato

```html
<ul>
    <li *ngFor = "let animal of data">
        <app-animal [animal]="animal"></app-animal>
    </li>
</ul>
```

