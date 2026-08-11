# 📚 API de Gestion de Bibliothèque

API REST développée avec **Django REST Framework** permettant de gérer une bibliothèque : livres, auteurs, catégories, emprunts, et utilisateurs avec gestion de rôles (lecteur, bibliothécaire, admin).

 **API déployée en production :** [https://api-gestion-bibliotheque-ulwz.onrender.com](https://api-gestion-bibliotheque-ulwz.onrender.com)

> Hébergée sur le plan gratuit de Render : le service peut mettre quelques dizaines de secondes à se "réveiller" après une période d'inactivité.

##  Fonctionnalités

- Gestion complète des livres, auteurs et catégories (CRUD)
- Système de rôles : **lecteur**, **bibliothécaire**, **administrateur**, avec permissions différenciées
- Authentification sécurisée par token **JWT**
- Sérialisation adaptée selon le contexte (liste allégée / détail complet avec relations imbriquées)
- Suivi de l'état des livres : emprunt, date d'emprunt, date de retour
- Tests unitaires couvrant les modèles, serializers et vues (avec mocks pour les appels externes)
- Déploiement en production sur Render (PostgreSQL, Gunicorn, WhiteNoise)

##  Stack technique

- Python 3.11
- Django 5.2
- Django REST Framework
- djangorestframework-simplejwt (authentification JWT)
- PostgreSQL
- python-decouple (gestion des variables d'environnement)
- Gunicorn (serveur de production)
- WhiteNoise (fichiers statiques en production)
- dj-database-url (configuration base de données en production)

##  Installation en local

### Prérequis

- Python 3.11 ou supérieur
- PostgreSQL installé et en cours d'exécution
- pip

### Étapes

1. **Cloner le repository**
```bash
git clone https://github.com/WELLA-MANZAMA-ESSO/API-GESTION_BIBLIOTHEQUE.git
cd API-GESTION_BIBLIOTHEQUE
```

2. **Créer et activer un environnement virtuel**
```bash
python -m venv env
# Windows
env\Scripts\activate
# macOS/Linux
source env/bin/activate
```

3. **Installer les dépendances**
```bash
pip install -r requirements.txt
```

4. **Configurer les variables d'environnement**

Copier le fichier d'exemple puis renseigner vos propres valeurs :
```bash
cp .env.example .env
```

Contenu attendu du `.env` :
```
SECRET_KEY=votre_cle_secrete_django
DEBUG=True

DB_NAME=bibliotheque
DB_USER=postgres
DB_PASSWORD=votre_mot_de_passe
DB_HOST=localhost
DB_PORT=5432
```

Pour générer une `SECRET_KEY` :
```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

5. **Créer la base de données PostgreSQL**
```sql
CREATE DATABASE bibliotheque;
```

6. **Appliquer les migrations**
```bash
python manage.py makemigrations
python manage.py migrate
```

7. **Créer un compte administrateur**
```bash
python manage.py createsuperuser
```

8. **Lancer le serveur**
```bash
python manage.py runserver
```

L'API est accessible sur `http://127.0.0.1:8000/`

##  Authentification

L'API utilise l'authentification par token **JWT**.

**Obtenir un token**
```
POST /users/token/obtain/
```
```json
{
    "username": "votre_username",
    "password": "votre_password"
}
```

Réponse :
```json
{
    "refresh": "eyJhbGci...",
    "access": "eyJhbGci..."
}
```

**Rafraîchir un token**
```
POST /users/token/refresh/
```
```json
{
    "refresh": "votre_refresh_token"
}
```

Pour les requêtes suivantes, ajouter le header :
```
Authorization: Bearer <votre_access_token>
```

##  Rôles et permissions

| Rôle | Consulter | Emprunter | Ajouter/Modifier | Supprimer | Gérer les utilisateurs |
|---|---|---|---|---|---|
| **Lecteur** | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Bibliothécaire** | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Admin** | ✅ | ✅ | ✅ | ✅ | ✅ |

##  Endpoints principaux

| Méthode | Endpoint | Description |
|---|---|---|
| POST | `/users/token/obtain/` | Obtenir un token JWT |
| POST | `/users/token/refresh/` | Rafraîchir un token JWT |
| GET | `/users/utilisateur/` | Liste des utilisateurs |
| GET | `/api/livre/` | Liste des livres |
| POST | `/api/livre/` | Ajouter un livre *(bibliothécaire/admin)* |
| GET | `/api/livre/{id}/` | Détail d'un livre (auteur, catégorie et propriétaire imbriqués) |
| PUT/PATCH | `/api/livre/{id}/` | Modifier un livre *(bibliothécaire/admin)* |
| DELETE | `/api/livre/{id}/` | Supprimer un livre *(admin)* |
| POST | `/api/livre/{id}/emprunter/` | Emprunter un livre |
| POST | `/api/livre/{id}/rendre/` | Rendre un livre |
| GET | `/api/auteur/` | Liste des auteurs |
| POST | `/api/auteur/` | Ajouter un auteur *(bibliothécaire/admin)* |
| GET | `/api/categorie/` | Liste des catégories |

##  Tests

Lancer l'ensemble des tests :
```bash
python manage.py test
```

Les tests couvrent :
- La logique métier des modèles (statuts, méthodes personnalisées)
- La validation des serializers
- Les permissions par rôle sur chaque action (lecture, création, modification, suppression)
- Le comportement des vues via `APITestCase`

## Déploiement

L'API est déployée sur **Render** :
- Base de données **PostgreSQL** hébergée sur Render
- Serveur d'application **Gunicorn**
- Fichiers statiques servis par **WhiteNoise**
- Variables d'environnement (`SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `DATABASE_URL`) configurées directement sur la plateforme
- Migrations appliquées automatiquement à chaque déploiement via le `Procfile` :
```
web: python manage.py migrate && gunicorn bibliotheque.wsgi
```

## 📁 Structure du projet

```
API-GESTION_BIBLIOTHEQUE/
├── manage.py
├── requirements.txt
├── Procfile
├── .env.example
├── bibliotheque/            # Configuration principale Django
│   ├── settings.py
│   └── urls.py
├── utilisateurs/            # Gestion des comptes, rôles et authentification JWT
│   ├── models.py
│   ├── serializers.py
│   ├── permissions.py
│   ├── views.py
│   ├── urls.py
│   └── tests.py
└── gestbibliotheque/        # Cœur métier : livres, auteurs, catégories
    ├── models.py
    ├── serializers.py
    ├── mixins.py
    ├── permissions.py
    ├── views.py
    ├── urls.py
    └── tests.py
```

##  Auteur

Développé par **Wella Manzama-Esso**, étudiant en Licence 2 Génie Logiciel, dans le cadre de l'apprentissage de Django REST Framework.