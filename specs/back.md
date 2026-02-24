Objectif du projet

Développer un backend API REST sécurisé permettant :

D’enregistrer un message source (+ image)

De générer des variantes adaptées à chaque réseau social via LLM

De connecter des comptes sociaux via OAuth2

De publier automatiquement sur les plateformes sélectionnées

De suivre le statut des publications

🧱 2. Stack technique cible

(Proposition réaliste et moderne)

Langage : Node.js 20+ ou PHP 8.3 (choisir une seule stack)

Framework recommandé :

Option JS : NestJS

Option PHP : Symfony 6+

Base de données : PostgreSQL

Stockage image : S3 compatible (MinIO en dev)

Queue : Redis + BullMQ (ou Symfony Messenger)

Auth utilisateur : JWT

LLM provider : OpenAI API (abstraction requise)

Déploiement : Docker

🧠 3. Fonctionnalités principales
3.1 Gestion utilisateur
Requirements

Inscription / Login

JWT access token

Refresh token

Un utilisateur peut connecter plusieurs comptes sociaux

Entité User
id (uuid)
email (string, unique)
password_hash (string)
created_at
updated_at
3.2 Connexion aux réseaux sociaux (OAuth2)

Chaque plateforme doit être connectée via OAuth2.

Entité SocialAccount
id (uuid)
user_id (fk)
platform (enum: facebook, x, instagram)
access_token (encrypted)
refresh_token (encrypted, nullable)
expires_at (timestamp, nullable)
external_account_id (string)
created_at
3.3 Création d’un message
Entité Post
id (uuid)
user_id (fk)
base_message (text)
image_url (string, nullable)
status (enum: draft, ready, publishing, published, failed)
created_at
updated_at
3.4 Variantes générées par LLM

Un post peut avoir plusieurs déclinaisons selon plateforme.

Entité PostVariant
id (uuid)
post_id (fk)
platform (enum)
generated_text (text)
status (enum: pending, ready, published, failed)
external_post_id (string, nullable)
error_message (text, nullable)
created_at
🤖 4. Module LLM
4.1 Objectif

Adapter le message selon :

Plateforme	Contraintes
Facebook	ton engageant, long
X	280 caractères max
Instagram	hashtags optimisés, ton inspirant
4.2 Prompt Template

Exemple pour X :

Adapt the following message for X (Twitter).
- Max 280 characters
- Engaging
- Include 1-2 hashtags
- Keep strong hook

Base message:
{{base_message}}
4.3 Service LLMService

Doit :

Accepter : base_message + platform

Retourner : adapted_text

Être abstrait (interface) pour permettre changement de provider

🖼 5. Gestion des images
Requirements

Upload via endpoint

Stockage S3

Validation :

max 5MB

jpg/png/webp

Générer URL publique signée si nécessaire

🌐 6. Intégration API Réseaux Sociaux
🟦 Facebook (Graph API)
4
API utilisée :

Graph API

Publication :

Endpoint : /me/feed

Si image : /me/photos

⚫ X (Twitter API v2)
4
Étapes :

Upload media

Create tweet avec media_id

🟣 Instagram (Graph API)
4

⚠️ Nécessite compte Business

Étapes :

Create media container

Publish media

🧩 7. Architecture interne
Pattern recommandé
Controller
 → Service
    → LLMService
    → SocialPublisherFactory
         → FacebookPublisher
         → XPublisher
         → InstagramPublisher
    → StorageService
    → QueueService
🔄 8. Workflow de publication

User crée Post

User clique “Generate”

Backend :

appelle LLM pour chaque plateforme sélectionnée

crée PostVariant

User clique “Publish”

Backend :

change status = publishing

enqueue job

Worker :

appelle API réseau

met à jour status

🔐 9. Sécurité

Tokens sociaux chiffrés en base (AES-256)

Validation MIME type image

Rate limiting

Logs des erreurs API

Retry automatique (3 tentatives)

📡 10. API REST à implémenter
Auth
POST   /auth/register
POST   /auth/login
POST   /auth/refresh
Social Accounts
GET    /social-accounts
POST   /social-accounts/:platform/connect
DELETE /social-accounts/:id
Posts
POST   /posts
GET    /posts
GET    /posts/:id
DELETE /posts/:id
Variants
POST   /posts/:id/generate
GET    /posts/:id/variants
PUT    /posts/:id/variants/:platform
Publish
POST   /posts/:id/publish
📊 11. États possibles
Post.status

draft

ready

publishing

published

failed

PostVariant.status

pending

ready

publishing

published

failed

📦 12. Contraintes importantes

Toute publication doit être async

Timeout API = 10s max

Logger structuré

Tests unitaires obligatoires

Mock des APIs sociales pour tests

🧪 13. Tests requis

Test LLM mocké

Test OAuth flow

Test upload image

Test publication simulée

Test retry en cas d’erreur 500

📁 14. Structure de projet attendue

Exemple NestJS :

src/
 ├── auth/
 ├── users/
 ├── posts/
 ├── variants/
 ├── llm/
 ├── publishers/
 │     ├── facebook/
 │     ├── x/
 │     └── instagram/
 ├── storage/
 ├── queue/
 └── common/
⚙️ 15. Variables d’environnement
DATABASE_URL=
JWT_SECRET=
OPENAI_API_KEY=

FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=

X_CLIENT_ID=
X_CLIENT_SECRET=

INSTAGRAM_APP_ID=
INSTAGRAM_APP_SECRET=

S3_ENDPOINT=
S3_ACCESS_KEY=
S3_SECRET_KEY=
🚀 16. Extensions futures prévues

Planification (scheduler)

Analytics récupération stats

Multi-LLM support

Gestion multi-image

Versioning des variantes

📄 PROMPT FINAL À DONNER À L’OUTIL DE GÉNÉRATION

Tu peux lui donner :

Generate a production-ready backend API in NestJS with PostgreSQL for a multi-social media publisher platform.
Follow clean architecture principles.
Include OAuth2 integration for Facebook, X and Instagram.
Include LLM integration abstraction.
Include background job processing.
Include image upload via S3.
Include full database schema and migrations.
Include DTO validation and unit tests.
