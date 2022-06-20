In questa sezione useremo due ulteriori strumenti di git hub

- [Git Hub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)
- [Git Hub Packages](https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages)

Il processo di CI-CD che cercheremo di mettere in atto è il seguente

1. Ogni volta che uno sviluppatore invia il codice a GitHub
2. Viene triggerata una Action che effettua un build di tutte le immagini dei container 
3. L'action invia automaticamente il tutto a un registro di container (in questo caso Git Hub Packages)
4. L'action dopo il push dice ad un cloud provider di scaricare le nuove immagini (4.1) e di metterle in produzione

<img width="330" alt="image" src="https://user-images.githubusercontent.com/45386801/174629463-9d399032-dba8-4ff2-a0c1-c0a23c8f5a11.png">

## Creare la Git Hub Action

Al fine di creare un'action, è sufficiente creare un file yml all'interno di una cartella chiamata .github/workflows, ad esempio 

<img width="228" alt="image" src="https://user-images.githubusercontent.com/45386801/174632228-d5114a0e-74d4-4457-816b-db6d5194d7f2.png">
