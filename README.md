# Projet Bank Account

Ce projet contient deux applications complémentaires :

- **Backend API** : un service NestJS qui expose une API REST pour vérifier le solde et effectuer des retraits sur des comptes bancaires.
- **Frontend** : une application Flask qui fournit une interface web légère pour appeler l'API backend.

## Architecture

```
projet/
├── bank-account-api/        # Backend NestJS + PostgreSQL
└── bank-account-fronted/    # Frontend Flask
```

---

## 1. Backend `bank-account-api`

### Fonctionnalités

- Vérification du solde d'un compte via `POST /accounts/check-balance`
- Retrait d'un montant via `POST /accounts/withdraw`
- Utilisation d'une base de données PostgreSQL pour stocker les comptes
- Configuration Docker pour exécution isolée

### Commandes Docker

Depuis le dossier `bank-account-api/` :

```bash
cd bank-account-api
docker-compose up --build
```

Pour exécuter en arrière-plan :

```bash
docker-compose up -d --build
```

Pour arrêter et supprimer les conteneurs :

```bash
docker-compose down
```

Pour supprimer aussi les volumes de données :

```bash
docker-compose down -v
```

### Points importants

- L'API écoute par défaut sur le port `3000`
- `init.sql` initialise les comptes de test pour la démonstration
- `docker-compose.yml` démarre le backend et la base de données PostgreSQL

### Endpoints principaux

#### Vérifier le solde

```http
POST http://localhost:3000/accounts/check-balance
Content-Type: application/json
```

Corps JSON :

```json
{
  "accountNumber": "FR76123456789",
  "bankCode": "30001"
}
```

#### Retirer un montant

```http
POST http://localhost:3000/accounts/withdraw
Content-Type: application/json
```

Corps JSON :

```json
{
  "accountNumber": "FR76123456789",
  "bankCode": "30001",
  "amount": 100
}
```

---

## 2. Frontend `bank-account-fronted`

### Fonctionnalités

- Interface web pour saisir le numéro de compte, le code banque et le montant de retrait
- Appels vers l'API backend pour vérifier le solde et effectuer un retrait
- Point d'entrée Flask sur `http://localhost:5000`

### Lancement

Depuis le dossier `bank-account-fronted/` :

```bash
cd bank-account-fronted
docker-compose up --build
```

Le service démarre sur le port `5000`.

### Configuration de la connexion au backend

Le fichier `docker-compose.yml` du frontend définit la variable d'environnement :

```yaml
- BACKEND_URL=http://127.0.0.1:3000
```

> Attention : si le frontend est exécuté dans un conteneur Docker, `http://127.0.0.1:3000` pointe vers le conteneur lui-même, pas vers l'API backend.

#### Si vous exécutez le backend et le frontend dans Docker

- Sur Windows / Docker Desktop, utilisez `http://host.docker.internal:3000`
- Sur Linux, vous pouvez ajouter `extra_hosts` et utiliser `host-gateway`
- Sinon, vous pouvez exécuter le backend en dehors du conteneur et conserver l'URL en local

### Routes disponibles

- `/` : page d'accueil
- `/check-balance` : vérification de solde via POST
- `/withdraw` : retrait via POST

---

## 3. Utilisation ensemble

### Option 1 : Exécution backend en local et frontend en Docker

1. Démarrez le backend dans `bank-account-api/`
2. Démarrez le frontend dans `bank-account-fronted/`
3. Ouvrez `http://localhost:5000`

### Option 2 : Exécution séparée pour tests API

Vous pouvez aussi tester l'API backend directement avec `curl` ou Postman, sans le frontend.

Exemple de vérification de solde :

```bash
curl -X POST http://localhost:3000/accounts/check-balance \
  -H "Content-Type: application/json" \
  -d '{"accountNumber":"FR76123456789","bankCode":"30001"}'
```

Exemple de retrait :

```bash
curl -X POST http://localhost:3000/accounts/withdraw \
  -H "Content-Type: application/json" \
  -d '{"accountNumber":"FR76123456789","bankCode":"30001","amount":100}'
```

---

## 4. Conseils de débogage

- Vérifiez que le backend écoute bien sur `localhost:3000`
- Vérifiez la variable `BACKEND_URL` du frontend
- Utilisez `docker-compose logs -f` pour suivre les journaux

---

## 5. Structure des dossiers

- `bank-account-api/`
  - `src/` : code NestJS
  - `accounts/` : contrôleur, service, DTO, entité
  - `database/` : module de connexion
  - `Dockerfile` et `docker-compose.yml`

- `bank-account-fronted/`
  - `app.py` : application Flask
  - `templates/index.html` : interface utilisateur
  - `static/css/style.css` : styles
  - `Dockerfile` et `docker-compose.yml`

---

## 6. Notes complémentaires

- La variable `SECRET_KEY` est utilisée par Flask pour sécuriser les sessions.
- Le frontend envoie des requêtes JSON vers l'API backend et renvoie les réponses au navigateur.
- L'API backend repose sur des DTO pour valider les données d'entrée et sur une entité de compte pour le stockage.

Bonne utilisation du projet !