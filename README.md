# Fanyi

Fanyi est en phase de mise en place de son dépôt et de son environnement de développement. Ce document décrit l'état actuel et les étapes nécessaires pour travailler en équipe.

## Documents du projet

- [Présentation du projet (Word)](Docs/Fanyi_Présentation_Du_Projet.docx)
- [Présentation du projet (PDF)](Docs/Fanyi_Présentation_Du_Projet002.pdf)

## État actuel

### Backend

- Express, CORS, `express-rate-limit` et Zod sont installés.
- Prisma 7 est initialisé pour PostgreSQL ; `@prisma/adapter-pg` et les dépendances Supabase nécessaires sont installés.
- `backend/prisma/schema.prisma` contient la configuration du générateur et du fournisseur PostgreSQL, mais aucun modèle métier.
- Les URL Supabase sont locales dans `backend/.env` et ne doivent jamais être commitées.
- Aucun serveur Express, endpoint API, modèle Prisma ou migration n'a encore été créé.
- Le choix de la façon d'utiliser le client Prisma généré depuis le backend JavaScript reste à confirmer.

### Frontend

- React avec Vite est initialisé en JavaScript.
- React Router est installé et `BrowserRouter` est activé ; aucune route métier n'est encore définie.
- Tailwind CSS et DaisyUI sont configurés.
- Lucide React est installé ; aucune icône métier n'est encore utilisée.
- L'écran de démonstration Vite est toujours présent.
- Le build et le lint du modèle passent.

## Prérequis

- Node.js `22.22.1` (version utilisée pour vérifier cette configuration) et npm.
- Un accès au dépôt GitHub.
- Un accès au projet Supabase de l'équipe pour les membres qui travaillent sur le backend.

## Installation locale

Cloner le dépôt :

```bash
git clone https://github.com/Alows7/Fanyi.git
cd Fanyi
```

Installer les dépendances du backend :

```bash
cd backend
npm ci
cp .env.example .env
```

Compléter `backend/.env` avec les URL PostgreSQL fournies à l'équipe par un canal privé. `DATABASE_URL` doit utiliser le pooler transactionnel Supabase ; `DIRECT_URL` sert au CLI Prisma pour les migrations. Ne jamais ajouter les vraies valeurs au dépôt.

Installer les dépendances du frontend :

```bash
cd ../frontend
npm ci
```

Démarrer le frontend :

```bash
npm run dev
```

Vérifier le build et le lint :

```bash
npm run build
npm run lint
```

Le backend n'a pas encore de commande de démarrage : son serveur Express reste à créer.

## Développement avec Docker

Alternative à l'installation locale de Node.js : seul Docker Desktop (ou Docker Engine avec Compose) est nécessaire. Les commandes se lancent à la racine du dépôt.

Démarrer le frontend sur http://localhost:5173 :

```bash
docker compose up --build -V
```

L'option `-V` réinstalle `node_modules` à partir de la nouvelle image, à utiliser après un changement de dépendances.

Le backend n'a pas encore de serveur. Son conteneur sert à exécuter des commandes, par exemple :

```bash
docker compose run --rm --build backend npx prisma validate
```

Pour les commandes qui se connectent à la base, créer d'abord `backend/.env` à partir de `backend/.env.example`. La base reste sur Supabase.

## Vérifications Prisma

Depuis `backend/`, après avoir configuré les URL locales :

```bash
npx prisma validate
```

Ne pas lancer de migration avant que l'équipe ait défini et validé les modèles de données. Le client Prisma n'a pas encore été généré.

## Informations à partager hors du dépôt

- Inviter les membres concernés dans l'organisation et le projet Supabase.
- Communiquer les identifiants PostgreSQL et les URL de connexion via un gestionnaire de secrets ou un canal privé approuvé par l'équipe.
- Ne jamais envoyer de mot de passe, de `DATABASE_URL` ou de `DIRECT_URL` dans un commit, une issue publique ou ce dépôt.

Le fichier `.env.example` fournit uniquement les noms des variables ; il ne contient aucun secret.

## Prochaines étapes de l'équipe

1. Confirmer le modèle de données et les rôles d'accès.
2. Décider comment le client Prisma généré sera consommé par le backend JavaScript.
3. Créer et valider les modèles Prisma avant de préparer la première migration.
4. Implémenter le serveur Express, puis configurer CORS, la limitation de débit et les validations Zod.
5. Définir les routes frontend et remplacer l'écran de démonstration Vite.

## Collaboration Git

Après la mise en place initiale sur `main`, développer chaque fonctionnalité sur une branche dédiée, puis la proposer à l'équipe pour relecture avant intégration.
