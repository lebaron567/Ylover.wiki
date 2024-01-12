# Wiki Ylover Développeur

## Introduction

Bienvenue sur le wiki officiel du projet Ylover. Cette ressource vise à fournir des informations essentielles pour les contributeurs, les utilisateurs et toute personne intéressée par le développement du site.

## Table des matières

1. `Description du Projet`
2. `Installation`
3. `Fonctionnalités`
4. `Partie Technique`

## Description du Projet

Ylover est est un site de rencontre inter campus. Le bute de Ylover est de pouvoir faire des rencontre que sa sois au sein de Ynov Campus Nantes ou même dans les autres Ynov Campus. Avec Ylover tu peux faire des rencontre peut importe ta filière.

Les personnes ayant bosser sur Ylover :
* `Maxime Fuzeau` => Front/Backend
* `Emeric Barotin` => Serveur/backend
*  `Evan Le Bourhis` => Front
## Installation
* Cloner le lien du Github
* ouvrer un terminal et faite cette commande `npm install sqlite3`
* dans le terminal en bash faite cette commande `node serveur.js` pour lancer le serveur
## Fonctionnalités

- [x] `Profils utilisateur avec photos et description`
- [x] `Page de matchs utilisateurs`
- [ ] `2 likes par jour`
- [ ] `Bonus journalier`
- [x] `Mot du jour a placer dans une discussion`

## Partie Technique
Pour effectuer se projet nous avons utiliser comme technologie HTML CSS et Javascript. Pour le Backend nous avons utiliser NodeJs et pour le Front nous avons utiliser HTML et CSS.

voici l'arborescence des fichier : 

```
> ls
auth.php                             front/   node_modules/  package-lock.json  script/     ylover.db
drawSQL-mysql-export-2024-01-08.sql  like.js  package.json   README.md          serveur.js  ylover.sqbpro
```
* `Serveur.js` : 

dans le fichier `serveur.js` vous pouvez trouver cette fonction qui initialise toute les pages html 

```
const requestListener = async function (req, res) {
  let filePath;
  switch (req.url) {
    case "/":
      filePath = path.join(__dirname, "front", "html", "index.html");
      break;
    case "/discover":
      filePath = path.join(__dirname, 'front', "html", 'discover.html');
      await donner(req, res, filePath)
      break;
    case "/matchs":
      filePath = path.join(__dirname, "front", "html", "matchs.html");
      break;
    case "/likes":
      filePath = path.join(__dirname, "front", "html", "likes.html");
      break;
    case "/profil":
      filePath = path.join(__dirname, "front", "html", "profil.html");
      break;
    case "/register":
      filePath = path.join(__dirname, "front", "html", "index.html");
      break;
    case "/myProfil":
      filePath = path.join(__dirname, "front", "html", "myProfil.html");
      break;
    default:
      filePath = path.join(__dirname, "front", req.url);
  }

  if (req.method === "POST" && req.url === "/login") {
    // Si c'est une requête POST à /login, traitez-la ici
    handleLogin(req, res);
  } else {
    // Sinon, servez le fichier statique comme d'habitude
    serveStaticFile(filePath, res);
  }
};
```
* `wordRandom.js`

```
const button = document.getElementById("randomWord");

button.addEventListener("click", () => {
  /* Aide pour la requête fetch par Tom Saillard */
  fetch("https://trouve-mot.fr/api/random/1")
    .then((response) => response.json())
    .then((data) => {
      console.log(data[0].name);
      button.innerHTML = `Le mot : ${data[0].name}`;
    });
});

```
> [!NOTE]
> Le lien est une api qui génère des mots aléatoire 

 