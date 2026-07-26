Intelli-Talent RH

Intelli-Talent RH est une plateforme IA RH destinée à simplifier la gestion des talents dans les entreprises.  
Elle centralise les services RH, automatise certaines demandes et intègre un assistant IA contrôlé pour accompagner les collaborateurs, managers et équipes RH.

## Objectif du projet

Le projet répond à plusieurs besoins RH :

- Centraliser les informations RH
- Réduire les tâches administratives répétitives
- Simplifier les demandes de congés et de documents
- Améliorer l’expérience collaborateur
- Aider les managers dans le suivi de leurs équipes
- Fournir des indicateurs RH clairs
- Sécuriser l’accès aux données sensibles
- Intégrer une IA RH contrôlée et traçable

## Fonctionnalités principales

- Authentification et accès selon les rôles
- Espace collaborateur
- Espace manager
- Espace RH / administrateur
- Gestion des collaborateurs
- Demandes de congés
- Demandes de documents RH
- Génération automatique de documents
- Bibliothèque de documents RH
- Assistant IA RH ARIA
- Dashboard RH
- Alertes et historique des actions
- Onboarding et offboarding
- Analyse QVT agrégée et respectueuse de la confidentialité

## Rôles utilisateurs

La plateforme propose plusieurs profils :

- Collaborateur : consulte ses informations, demande des documents, suit ses congés et utilise ARIA.
- Manager : suit son équipe, valide les demandes et consulte les indicateurs d’équipe.
- Équipe RH : gère les collaborateurs, documents, demandes et tableaux de bord.
- Administrateur : gère les comptes, les accès, la supervision IA et les journaux d’audit.
- QVT : consulte des analyses anonymes et agrégées.
- Direction : suit les indicateurs RH pour l’aide à la décision.

## Assistant IA RH ARIA

ARIA est l’assistant IA intégré à la plateforme.

Il permet de :

- Répondre aux questions RH
- Rechercher dans les documents RH autorisés
- Aider à créer des demandes de congés ou de documents
- Proposer des réponses contrôlées
- Refuser de répondre si l’information n’est pas fiable ou non autorisée

L’assistant IA ne remplace pas les décisions humaines.  
Les actions sensibles doivent être confirmées par l’utilisateur.

## Architecture du projet

Le projet est organisé en deux parties principales :

```text
frontend-new      Interface utilisateur de la plateforme
hr-ai-backend     Backend, API, base de données et logique métier
```

## Frontend

Le frontend correspond à l’interface graphique utilisée par les collaborateurs, managers, RH et administrateurs.

Technologies principales :

- React
- TypeScript
- Vite
- Chakra UI
- TanStack Query
- React Router

Lancer le frontend :

```powershell
cd frontend-new
npm install
npm run dev
```

URL locale :

```text
http://localhost:5173
```

## Backend

Le backend gère la logique métier, les accès, les données RH, les documents, l’IA, les alertes et les historiques.

Technologies principales :

- Node.js
- NestJS
- TypeScript
- Prisma
- PostgreSQL
- Redis
- Docker
- Swagger
- MinIO
- IA / LLM
- RAG pour la recherche dans les documents RH

Lancer le backend :

```powershell
cd hr-ai-backend
npm install
docker compose up --build
```

Swagger :

```text
http://localhost:3000/api/docs
```

Health check :

```text
http://localhost:3000/health
```

## Modules backend

Les principaux modules backend sont :

- auth : connexion, MFA, tokens et utilisateur connecté
- users : gestion des comptes et rôles
- employees : gestion des collaborateurs
- documents : documents RH, validation et indexation
- generated-documents : documents générés
- rag : recherche dans les documents RH
- chat : assistant IA ARIA
- dashboard : indicateurs RH
- onboarding : onboarding et offboarding
- notifications : notifications utilisateur
- audit : historique des actions
- alerts : alertes RH et sécurité
- qvt : analyses QVT agrégées

## Sécurité

La plateforme applique plusieurs principes de sécurité :

- Accès limité selon le rôle de l’utilisateur
- Contrôle des droits côté backend
- Protection des documents sensibles
- Anonymisation de certaines données
- Journalisation des actions importantes
- IA limitée aux données autorisées
- Analyses QVT uniquement agrégées

## Comptes de démonstration

Les comptes de démonstration peuvent varier selon les données seed, mais les comptes habituels sont :

```text
admin@ydays.local
hr@ydays.local
manager@ydays.local
collab@ydays.local
qvt@ydays.local
```

Le parcours de connexion peut demander une validation MFA lors de la première connexion.

## Commandes utiles

Installer les dépendances backend :

```powershell
cd hr-ai-backend
npm install
```

Lancer le backend avec Docker :

```powershell
docker compose up --build
```

Installer les dépendances frontend :

```powershell
cd frontend-new
npm install
```

Lancer le frontend :

```powershell
npm run dev
```

Tester le build frontend :

```powershell
npm run build
```

## Démonstration recommandée

Pour présenter la plateforme :

1. Se connecter à la plateforme
2. Montrer le dashboard selon le rôle
3. Faire une demande de congé ou de document
4. Montrer l’assistant IA ARIA
5. Montrer la gestion des documents côté RH/Admin
6. Montrer les validations manager/RH
7. Montrer les indicateurs et alertes
8. Expliquer la sécurité, les rôles et la traçabilité

## Résumé

Intelli-Talent RH est une solution RH intelligente qui aide les entreprises à gagner du temps, centraliser leurs processus RH, améliorer l’expérience collaborateur et prendre de meilleures décisions grâce à une IA contrôlée et sécurisée.
