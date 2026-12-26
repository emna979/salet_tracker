# Activer l'onglet « Amis » (Firebase, gratuit)

L'app est un site statique : pour que tes amis voient tes prières, il faut une petite base de données en ligne. On utilise Firebase (offre gratuite « Spark », largement suffisante).

## 1. Créer le projet
1. Va sur https://console.firebase.google.com et clique sur **Créer un projet** (nom au choix, par exemple `salat-tracker`). Tu peux désactiver Google Analytics.
2. Dans la page du projet, clique sur l'icône **Web `</>`** pour ajouter une application web. Donne-lui un nom, ne coche pas Hosting, puis **Enregistrer**.
3. Firebase affiche un bloc `firebaseConfig = { apiKey: "...", authDomain: "...", projectId: "...", appId: "..." }`. **Copie ces 4 valeurs.**

## 2. Activer la connexion anonyme
Menu **Build → Authentication → Commencer → Sign-in method → Anonyme → Activer → Enregistrer**.

## 3. Créer la base Firestore
1. Menu **Build → Firestore Database → Créer une base de données**.
2. Choisis un emplacement proche (par exemple `eur3 (europe-west)`), puis le mode **Production**.
3. Ouvre l'onglet **Règles**, remplace tout par ce texte, puis clique sur **Publier** :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /shared/{code} {
      allow get: if request.auth != null;
      allow list: if false;
      allow create: if request.auth != null
                    && request.resource.data.owner == request.auth.uid;
      allow update, delete: if request.auth != null
                    && resource.data.owner == request.auth.uid
                    && request.resource.data.owner == request.auth.uid;
    }
  }
}
```

Ces règles font que : on ne peut lire un profil que si on connaît son code exact (impossible de lister les profils), et seul le propriétaire peut modifier ou supprimer le sien.

## 4. Brancher l'app
Ouvre `firebase-config.js` et remplis les 4 valeurs copiées à l'étape 1. Envoie ce fichier sur GitHub avec les autres. Vercel redéploie tout seul.

## 5. Utiliser
- Onglet **Amis** → entre ton prénom → **Create my code**. Tu reçois un code du type `K7QM-4XPD`.
- Envoie le code (ou le lien **Share link**) à une amie. Elle ouvre l'app, crée son profil, puis colle ton code dans **Add a friend**. Faites-le dans les deux sens pour vous suivre mutuellement.
- Chaque ami apparaît avec ses 5 fleurs du jour, sa série de jours et ses 7 derniers jours.

## À savoir
- **Confidentialité** : quelqu'un qui connaît ton code peut voir quelles prières tu as cochées (rien d'autre). Donne-le seulement à des gens de confiance. **Stop sharing** supprime ton profil en ligne.
- **Perte de l'identité** : ton profil est lié à ce navigateur/téléphone. Si tu effaces les données du site ou désinstalles l'app, il faut recréer un profil (nouveau code).
- La clé `apiKey` de Firebase n'est pas un secret : c'est normal qu'elle soit visible dans le code. La sécurité vient des règles ci-dessus.
