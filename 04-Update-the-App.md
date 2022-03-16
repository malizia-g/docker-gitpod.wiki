# Update the Angular App

A questo punto vogliamo vedere anche sul client Angular le informazioni sugli animali, di seguito viene riportato un esempio del flusso dati che vogliamo ottenere

[[https://user-images.githubusercontent.com/45386801/158592187-3bad7445-27a2-4659-9621-8af4e94f1f8b.png | width = 500px]]

1. Il browser ottiene l'interfaccia della web app
2. Il browser ottiene l'interfaccia
3. Il l'interfaccia client chiede (attraverso il browser) i dati al server python
4. Il server chiede i dati al DB
5. Il db risponde con i dati
6. Il server python ritorna i dati richiesi all'interfaccia client (sempre attraverso il browser)

Componi il progetto con `docker-compose up`

Ora svolgi le seguenti operazioni

1. Cerca l'id del container client `docker ps`
2. Collega un terminale al container `docker attach -it CONTAINER_ID sh`
3. Crea un nuovo servizio nell'app angular `ng g s animals`

[[https://user-images.githubusercontent.com/45386801/158589253-797724b3-c66d-4863-b30e-9596d9b182ae.png | width = 500px]]
