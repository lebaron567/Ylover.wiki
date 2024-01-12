# Wiki Ylover Développeur

## Introduction

Bienvenue sur le wiki officiel du projet Ylover. Cette ressource vise à fournir des informations essentielles pour les contributeurs, les utilisateurs et toute personne intéressée par le développement du site.

## Table des matières

1. `Description du Projet`
2. `Installation`
3. `Fonctionnalités`
4. `Partie Technique`

## Description du Projet

Ylover est est un site de rencontres inter campus. Le but de Ylover est de pouvoir faire des rencontres que ce sois au sein de Ynov Campus Nantes ou même dans les autres Ynov Campus. Avec Ylover tu peux faire des rencontres peu importe ta filière. Dans la page d'accueil tu retrouveras des profils aléatoires que tu pourras matché mais choisi bien le profil que tu veux liker car il n'y a que 2 like par jour. Au bout de 7 jours de connexion consécutifs vous recevrez un bonus / super-like que vous pourrez utiliser pour accéder directement aux réseaux sociaux de la personne choisie.

Les personnes ayant travailler sur Ylover :
* `Maxime Fuzeau` => Front/Backend
* `Emeric Barotin` => Serveur/backend
*  `Evan Le Bourhis` => Front
## Installation
* Cloner le lien du Github
* Ouvrer un terminal et faite ces commandes `npm install sqlite3` et `npm install node-localstorage`
* Dans le terminal en bash faite cette commande à la racine du projet `node serveur.js` pour lancer le serveur
## Fonctionnalités

- [x] `Affichage des données d'utilisateurs`
- [ ] `Possibilité de liker`
- [x] `Modifier son profil`
- [ ] `Fonctionnalité de matchs`
- [ ] `2 likes par jour`
- [ ] `Bonus journalier`
- [x] `Mot du jour a placer dans une discussion`

## Partie Technique
Pour effectuer ce projet nous avons utilisé comme technologie HTML CSS et Javascript. Pour le backend nous avons utilisé NodeJs et pour le front nous avons utilisé HTML et CSS.

Voici l'arborescence des fichier : 

```
.
├── README.md
├── drawSQL-mysql-export-2024-01-08.sql
├── front
│   ├── asset
│   │   ├── css
│   │   │   ├── discover_likes.css
│   │   │   ├── index.css
│   │   │   ├── matchs.css
│   │   │   ├── myProfil.css
│   │   │   └── profil.css
│   │   ├── img
│   │   │   ├── check.png
│   │   │   ├── compass.png
│   │   │   ├── couple.png
│   │   │   ├── favicon.ico
│   │   │   ├── fresque_rvb_couleur_repeat.svg
│   │   │   ├── instagram.png
│   │   │   ├── john.jpg
│   │   │   ├── like.png
│   │   │   ├── like2.png
│   │   │   ├── logo.png
│   │   │   ├── logo_ynov_campus_blanc.svg
│   │   │   ├── more.png
│   │   │   ├── snap.png
│   │   │   └── user.png
│   │   └── js
│   │       ├── main.js
│   │       └── wordRandom.js
│   └── html
│       ├── discover.html
│       ├── index.html
│       ├── likes.html
│       ├── matchs.html
│       ├── myProfil.html
│       └── profil.html
├── package-lock.json
├── package.json
├── scratch
│   └── idUser
├── script
│   ├── conection .js
│   ├── like.js
│   └── profilRecovery.js
├── serveur.js
├── ylover.db
└── ylover.sqbpro
```
* `/Front `

Dans ce dossier il y a tous les pages html

* `/asset`

Dans ce dossier il y a tous les fichiers image, Css et le script js pour le front

* `/scratch`

C'est le dossier qui se crée avec le local storage de node js. Il sert juste à sauvegarder l'id de l'utilisateur lors de sa connexion

* `/script`

Dans ce dossier il y a tous les scripts back relier au serveur

* `Serveur.js` : 

Dans le fichier `serveur.js` sert à déployer le front et le back sur le localhost. Vous pouvez trouver cette fonction qui initialise toutes les pages html 

```
const requestListener = async function (req, res) {
  let filePath;
  switch (req.url) {
    case "/":
      filePath = path.join(__dirname, "front", "html", "index.html");
      break;
    case "/discover":
      filePath = path.join(__dirname, "front", "html", "discover.html");
      await donner(req, res, filePath);
      break;
    case "/matchs":
      filePath = path.join(__dirname, "front", "html", "matchs.html");
      await donner(req, res, filePath);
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
      if (req.method === "POST") {
        dataSend(req, res, filePath);
        return;
      }
      break;
    default:
      filePath = path.join(__dirname, "front", req.url);
  }

  if (req.method === "POST" && req.url === "/login") {
    // Si c'est une requête POST à /login, traitez-la ici
    await handleLogin(req, res);
  } else {
    // Sinon, servez le fichier statique comme d'habitude
    serveStaticFile(filePath, res);
  }
};
```
> [!NOTE]
> La partie routeur du serveur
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
> Le lien est une api qui génère des mots aléatoires 

* `discover.html`

```
<section class="cards" id="matchDeFoot">
        <!-- <% cards.forEach(card => { %> -->
        <!-- Card -->
        <script>
          // Données simulées pour les cartes (à remplacer par vos données réelles)
          // Sélectionnez la section où vous souhaitez ajouter les nouvelles cartes
          const matchDeFootSection = document.getElementById("matchDeFoot");
          const cardsData = [];
          // Parcourez les données et créez dynamiquement les cartes
          cardsData.forEach((card) => {
            // Créez les éléments de la carte
            const cardElement = document.createElement("div");
            cardElement.classList.add("card");

            const triangleElement = document.createElement("div");
            triangleElement.classList.add("triangle");
            cardElement.appendChild(triangleElement);

            const imgProfilElement = document.createElement("img");
            imgProfilElement.classList.add("imgProfil");
            (imgProfilElement.src = "../asset/img/john.jpg"),
              (imgProfilElement.alt = "");
            cardElement.appendChild(imgProfilElement);

            const cardInfoElement = document.createElement("section");
            cardInfoElement.classList.add("cardInfo");
            cardElement.appendChild(cardInfoElement);

            const titleElement = document.createElement("h2");
            titleElement.classList.add("title");
            cardInfoElement.appendChild(titleElement);

            const nameElement = document.createElement("span");
            nameElement.classList.add("name");
            nameElement.textContent = card.first_name;
            titleElement.appendChild(nameElement);

            const ageElement = document.createElement("span");
            ageElement.classList.add("age");
            ageElement.textContent = card.age;
            titleElement.appendChild(ageElement);

            const descriptionElement = document.createElement("p");
            descriptionElement.innerHTML = `<span>Description : </span>${card.bio}`;
            cardInfoElement.appendChild(descriptionElement);

            const majorElement = document.createElement("p");
            majorElement.innerHTML = `<span>Filière : </span>${card.branch}`;
            cardInfoElement.appendChild(majorElement);

            const levelElement = document.createElement("p");
            levelElement.innerHTML = `<span>Niveau : </span>${card.level}`;
            cardInfoElement.appendChild(levelElement);

            const cityElement = document.createElement("p");
            cityElement.innerHTML = `<span>Ville : </span>${card.city}`;
            cardInfoElement.appendChild(cityElement);

            const btnsCardElement = document.createElement("div");
            btnsCardElement.classList.add("btnsCard");
            cardInfoElement.appendChild(btnsCardElement);

            const profilLinkElement = document.createElement("a");
            profilLinkElement.href = "/profil";
            btnsCardElement.appendChild(profilLinkElement);

            const moreIconElement = document.createElement("img");
            moreIconElement.classList.add("icon");
            moreIconElement.src = "../asset/img/more.png";
            moreIconElement.alt = "";
            profilLinkElement.appendChild(moreIconElement);

            const likeLinkElement = document.createElement("a");
            likeLinkElement.href = "";
            btnsCardElement.appendChild(likeLinkElement);

            const likeIconElement = document.createElement("img");
            likeIconElement.classList.add("icon");
            likeIconElement.src = "../asset/img/like.png";
            likeIconElement.alt = "";
            likeLinkElement.appendChild(likeIconElement);

            // Ajoutez la carte créée à la section
            matchDeFootSection.appendChild(cardElement);
          });
        </script>
```
> [!NOTE]
> Ce script permet d'afficher les données de la base de données sur la page html et de boucler les cards