# 🎙️ Radio Podcast Privé

Une application web moderne pour héberger des podcasts radio privés entre amis.

## ✨ Fonctionnalités

- 🔐 **Authentification sécurisée** - Système de connexion privé
- 👤 **Création de comptes** - Inscription publique pour inviter vos amis
- 📤 **Upload de podcasts** - Ajoutez facilement vos fichiers audio (MP3, WAV, OGG, M4A)
- 🎵 **Lecteur audio intégré** - Écoutez vos podcasts directement dans le navigateur
- 💬 **Système de commentaires** - Commentez et discutez sur chaque podcast
- 👥 **Multi-utilisateurs** - Gestion de plusieurs comptes utilisateurs
- 🗑️ **Gestion des podcasts** - Supprimez vos propres podcasts et commentaires
- 📱 **Design responsive** - Interface moderne et adaptée à tous les écrans
- 🗄️ **Base de données SQLite** - Stockage local des données

## 🚀 Installation

### Prérequis

- Node.js (version 14 ou supérieure)
- npm ou yarn

### Étapes d'installation

1. **Installer les dépendances**

```bash
npm run install:all
```

2. **Démarrer l'application en mode développement**

```bash
npm run dev
```

Cette commande démarre simultanément :
- Le serveur backend sur `http://localhost:3001`
- Le client frontend sur `http://localhost:5173`

3. **Accéder à l'application**

Ouvrez votre navigateur et allez sur `http://localhost:5173`

### Compte par défaut

- **Username:** `admin`
- **Password:** `admin123`

⚠️ **Important:** Changez le mot de passe par défaut après la première connexion !

## 📁 Structure du projet

```
radio-podcast-prive/
├── client/                 # Application React (Frontend)
│   ├── src/
│   │   ├── components/     # Composants React
│   │   ├── context/        # Context API (Authentification)
│   │   └── ...
│   └── package.json
├── server/                 # API Node.js/Express (Backend)
│   ├── uploads/           # Fichiers audio uploadés
│   ├── database.db        # Base de données SQLite
│   └── index.js           # Serveur Express
└── package.json           # Configuration principale
```

## 🛠️ Technologies utilisées

### Frontend
- **React** - Bibliothèque UI
- **React Router** - Navigation
- **Axios** - Requêtes HTTP
- **Vite** - Build tool et dev server

### Backend
- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **SQLite** - Base de données relationnelle
- **Multer** - Gestion des uploads de fichiers
- **bcrypt** - Hashage sécurisé des mots de passe
- **express-session** - Gestion des sessions utilisateurs

## 📝 Utilisation

### Ajouter un podcast

1. Connectez-vous à l'application
2. Cliquez sur "Ajouter un podcast"
3. Sélectionnez un fichier audio
4. Ajoutez un titre et une description (optionnelle)
5. Cliquez sur "Uploader"

### Écouter un podcast

1. Cliquez sur "Écouter" sur la carte d'un podcast
2. Utilisez les contrôles du lecteur audio en bas de la page
3. Vous pouvez ajuster le volume et la position de lecture

### Créer un nouveau compte

1. Cliquez sur "Créer un compte" sur la page de connexion
2. Remplissez le formulaire :
   - Nom d'utilisateur (minimum 3 caractères)
   - Mot de passe (minimum 6 caractères)
   - Confirmation du mot de passe
3. Cliquez sur "Créer mon compte"
4. Vous serez redirigé vers la page de connexion

### Commenter un podcast

1. Sur la carte d'un podcast, cliquez sur "💬 Voir les commentaires"
2. Écrivez votre commentaire dans la zone de texte
3. Cliquez sur "Commenter"
4. Vous pouvez supprimer vos propres commentaires avec le bouton 🗑️

## 🔒 Sécurité

- Les mots de passe sont hashés avec bcrypt
- Les sessions sont sécurisées avec express-session
- Seuls les fichiers audio sont acceptés pour l'upload
- Limite de taille de fichier : 500MB
- Authentification requise pour accéder aux podcasts

## 🚢 Production

Pour déployer en production :

1. **Build du client**

```bash
npm run build
```

2. **Configurer les variables d'environnement**

Créez un fichier `.env` avec :
```
PORT=3001
SESSION_SECRET=votre-secret-super-securise
```

3. **Démarrer le serveur**

```bash
npm start
```

## 📄 Licence

MIT

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

