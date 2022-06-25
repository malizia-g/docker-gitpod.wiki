In questa sezione useremo due ulteriori strumenti di git hub

- [Git Hub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)
- [Git Hub Packages](https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages)

Il processo di CI-CD che cercheremo di mettere in atto è il seguente

1. Ogni volta che uno sviluppatore invia il codice a GitHub
2. Viene triggerata una Action che effettua un build di tutte le immagini dei container 
3. L'action invia automaticamente il tutto a un registro di container (in questo caso Git Hub Packages - Container Registry )
4. L'action dopo il push dice ad un cloud provider di scaricare le nuove immagini (4.1) e di metterle in produzione

<img width="330" alt="image" src="https://user-images.githubusercontent.com/45386801/174629463-9d399032-dba8-4ff2-a0c1-c0a23c8f5a11.png">

## Creare la Git Hub Action

- Al fine di creare un'action, è sufficiente creare un file yml all'interno di una cartella chiamata .github/workflows, ad esempio 

<img width="228" alt="image" src="https://user-images.githubusercontent.com/45386801/174632228-d5114a0e-74d4-4457-816b-db6d5194d7f2.png">

- nel file yml copia il seguente codice (che verrà spiegato in seguito)

```yaml
name: Build and Publish

on:
  # run it on push to the default repository branch
  push:
    branches: [ci-deploy]
  # run it during pull request
  pull_request:

jobs:
  # define job to build and publish docker image
  build-and-push-docker-image:
    name: Build Docker image and push to repositories
    # run only when code is compiling and tests are passing
    runs-on: ubuntu-latest

    # steps to perform in job
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Login to Github Packages - ghcr.io
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GHCR_PAT }}      

      #setup Docker build action
      - name: Set up Docker Buildx
        id: buildx
        uses: docker/setup-buildx-action@v2

      - name: Build image and push to GitHub Container Registry
        uses: docker/build-push-action@v3
        with:
          # relative path to the place where source code with Dockerfile is located
          context: ./client
          file: ./client/Dockerfile.prod
          tags: ghcr.io/malizia-g/client-ci:latest
          push: true
         
      #     # build on feature branches, push only on main branch
      #     push: ${{ github.ref == 'refs/heads/main' }}

      - name: Image digest
        run: echo ${{ steps.docker_build.outputs.digest }}
```

## Spiega del file yml a pezzi

### Trigger dei jobs
Per prima cosa si specifica il nome del workflow e si specifica quando lanciare l'esecuzione dei jobs successivi. In questo caso facendo un push su di un brach che si chiama ci-deploy.
Potremmo specificare anche altri tipi di eventi (ad esempio lanciare l'esecuzione su una pull request), ma in questo caso non facciamo altro.

<img width="309" alt="image" src="https://user-images.githubusercontent.com/45386801/174635186-ac763c94-f4d4-4a24-a86b-222a1fa360b0.png">

### Il primo (ed unico) job e il primo step

Il job è definito build-and-push-docker-image, viene definito il nome e l'ambiente su cui dovranno girare gli step. (In questo caso verrà istanziata una macchina virtuale con ubuntu)
Il primo step copia il contenuto del branch deploy dal repository all'interno della macchina virtuale (come se facessimo un clone del codice).
Lo fa utilizzando un'Action messa a disposizione da Git Hub.

<img width="312" alt="image" src="https://user-images.githubusercontent.com/45386801/174637707-e6327cd3-01f7-411c-b99e-589ec098e748.png">

### Il secondo job

Il secondo job effettua il login su Git Hub Packages (Contienr Registry) (ghcr.io)
Per farlo recupera le credenziali dalle variabili d'ambiente messe a disposizione da Git Hub Action.

<img width="291" alt="image" src="https://user-images.githubusercontent.com/45386801/174639015-d655f4bd-04b2-49c7-ab64-b1219b03b98a.png">

### Il terzo e quarto job

Il quarto job usa [Docker Buildix](https://docs.docker.com/buildx/working-with-buildx/) per creare l'immagine del container nella cartella client e inviarlo su ghcr.io. Quindi il terzo job serve solo a installare Docker Buildix.

<img width="471" alt="image" src="https://user-images.githubusercontent.com/45386801/174800334-6d2ceba2-f181-428a-9593-12d18a7a5251.png">

Il quarto job è un'azione pubblica realizzata da Docker. Se volessimo esplicitare quello che fa dovrebbe essere qualcosa del genere:

```yaml
   - name: Build the DockerImage (explicit)
         run: |     #Il carattere pipe ci permette di scrivere comandi su più righe
           docker build -f ./client/Dockerfile.prod -t ghcr.io/malizia-g/client:latest ./client     #Per prima cosa facciola build dell'immagine
           docker run ghcr.io/malizia-g/client:latest     #Faccio una run per vedere se il build è andato a buon fine
           docker push ghcr.io/malizia-g/client:latest    #Faccio un push del container su ghcr.io  
```

**Nota** :
Il nome delle immagini segue al aseguente convenzione CONTAINER_REGISTRY/USER/IMAGE:VERSION


## Creare un access token e salvarlo come encrypted secret

Prima di permettere alle Git Hub action di accedere a un container registry è necessario creare un access token su Git Hub. 
Se usassimo un altro container register (tipo docker hub) dovremmo creare il token per quello specifico container registry.

- Ai seguenti link le istruzioni per creare il secret token e salvarlo come variabile d'ambiente su git hub.

**Importante** : Nell'esempio di workflow riportato sopra il nome dell'encrypted secret è GHCR_PAT quindi usa lo stesso nome

* https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token
* https://docs.github.com/en/actions/security-guides/encrypted-secrets

### Fare un push sul branch di deploy
A questo punto ( se hai creato il file del workflow, il codice token e l'encrypted secret)  puoi creare un nuovo branch e fare un push su di esso per lanciare l'action

- git checkout -b ci-deploy [Usa -b solo se il branch non è già stato creato]
- git add .
- git commit -m "la mia prima action"
- git push origin deploy

Nel tab Actions puoi verificare che l'azione sia andata a buon fine

<img width="427" alt="image" src="https://user-images.githubusercontent.com/45386801/174811167-02f83093-fc8e-464a-b69a-8b2addb965be.png">

Inoltre entrando nell'azione puoi vedere il log di tutte le operazioni svolte

<img width="378" alt="image" src="https://user-images.githubusercontent.com/45386801/174811369-91e3c4eb-dd3d-4ace-907e-adfaf64d43a1.png">

## Facciamo una push di tutti gli altri moduli del nostro progetto
 
Ricorda che il nostro progetto è costituito da 5 differenti container, ma abbiamo usato i container di Redis(4), MongoDB(5) senza alcuna modifica. Per cui non ci resta che inviare su docker hub il container dell'applicazione Python (3) e l'immagine di Redis (1) configurato come reverse proxy.

<img width="322" alt="image" src="https://user-images.githubusercontent.com/45386801/174813347-893666d2-2951-4c18-a990-aca97a2f0311.png">

### Esercizio 
Prova ad aggiungere da solo/a il push del server python su ghcr.io

Vai sul tuo profilo e verifica di aver caricato entrambi i packages

<img width="476" alt="image" src="https://user-images.githubusercontent.com/45386801/174819976-36b42935-e026-4f56-b1f6-2e4fe5ead437.png">

