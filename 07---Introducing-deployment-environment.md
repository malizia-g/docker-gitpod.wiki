# 07 - Introducing deployment environment

In questa sezione introdurremo alcune impostazioni per preparare il progetto alla fase di deploy su un servizio cloud.
<img width="467" alt="image" src="https://user-images.githubusercontent.com/45386801/174427945-e17f1022-2fac-4fb1-b8cb-eb42942d2a0f.png">
Come si vede in figura il progetto avrà due configurazioni, una per lo sviluppo e una per la produzione. 
Il nostro API-GATWAY è costituito da un'istanza di Nginx che ovviamente sarà raggiungibilie da un URL differente a seconda che si tratti di un'istanza in fase di sviluppo o un'istanza in fase di produzione.

## Passare l'indirizzo dell'API-GATWAY dinamicamente
Per automatizzare il processo di deploy è necessario iniettare l'indirizzo dell'API-GATWAY durante la fase di build [Qui per approfondire](https://indepth.dev/tutorials/angular/inject-environment-variables) .

<img width="284" alt="image" src="https://user-images.githubusercontent.com/45386801/174472446-d8883cd4-114c-411f-b66b-ac1e063cb5c9.png">

Entra nella cartella del progetto client e verifica di possedere i diritti di scrittura sulla cartella node_modules

TODO IMAGE

In caso non avessi i permessi di scrittura aggiungi tutti i permessi [(Per approfondire)](https://www.multacom.com/faq/password_protection/file_permissions.htm#:~:text=777%20-%20all%20can%20read%2Fwrite,group%2Fothers%20can%20read%20only.)

`sudo chmod -R 777 node_modules`
Entra nella cartella client e installa la seguente estensione `ng add @ngx-env/builder`

### 

<img width="433" alt="image" src="https://user-images.githubusercontent.com/45386801/174430554-553b0c43-a01d-4d7d-87c1-0b9ad5588939.png">


TODO:
- SISTEMARE LA TODO LIST
- AGGIUNGRE LA GESTIONE DELLE VARIABILI D'AMBIENTE
- FIXARE IL FEED DEGLI ANIMALI CHE E' SPARITO (FORSE NON AVEVO COMMITTATO)

References:

Implicit:
https://event-driven.io/en/how_to_buid_and_push_docker_image_with_github_actions/


Explicit:
https://blog.codecentric.de/en/2021/03/github-container-registry/