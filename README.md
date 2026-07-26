Intelli-Talent RH

Intelli-Talent RH est une plateforme IA RH de type SaaS qui simplifie la gestion des talents et des services RH dans l'entreprise.

La solution centralise les demandes RH, les documents, les tableaux de bord, les parcours collaborateur et l'assistant IA ARIA dans une interface unique, avec des accès contrôlés selon le rôle de chaque utilisateur.

## Objectif du projet

Le projet répond aux besoins suivants :

- Centraliser les informations RH
- Réduire les tâches administratives répétitives
- Simplifier les demandes de congés et de documents RH
- Améliorer l'expérience collaborateur
- Aider les managers dans le suivi de leurs équipes
- Donner aux RH des indicateurs clairs
- Sécuriser l'accès aux données sensibles
- Intégrer un assistant IA RH contrôlé et traçable

## Fonctionnalités principales

- Authentification et gestion des rôles
- Espaces dédiés pour collaborateur, manager, RH, administrateur et QVT
- Gestion des collaborateurs et des comptes
- Demandes de congés
- Demandes de documents RH
- Génération automatique de documents
- Bibliothèque documentaire RH
- Assistant IA RH ARIA
- Recherche dans les documents RH approuvés
- Tableaux de bord RH
- Alertes et historique des actions
- Onboarding et offboarding
- Analyse QVT agrégée et respectueuse de la confidentialité

## Structure du projet

```text
frontend-new      Interface utilisateur principale
hr-ai-backend     Backend, API, base de données, IA et logique métier
```

Le dossier `frontend-pwa`, s'il est présent, correspond à un prototype mobile et n'est pas utilisé comme application principale de démonstration.

## Frontend

Le frontend est l'interface graphique utilisée par les collaborateurs, managers, RH, administrateurs et profils QVT.

Technologies principales :

- React
- TypeScript
- Vite
- Chakra UI
- TanStack Query
- React Router
- ApexCharts
- Vitest

Commandes :

```powershell
cd frontend-new
npm install
npm run dev
npm run build
npm test -- --run
```

URL locale :

```text
http://localhost:5173
```

## Backend

Le backend est une application NestJS modulaire. Il gère l'authentification, les rôles, les données RH, les documents, l'assistant IA, les tableaux de bord, les alertes et les journaux d'audit.

Technologies principales :

- Node.js
- NestJS
- TypeScript
- Prisma
- PostgreSQL
- pgvector
- Redis
- Docker Compose
- MinIO
- Swagger
- OpenCode Go LLM API
- RAG pour la recherche dans les documents RH
- Hugging Face Text Embeddings Inference
- Presidio pour l'anonymisation
- Gotenberg pour la génération PDF
- Jest

Commandes d'installation :

```powershell
cd hr-ai-backend
npm install
Copy-Item .env.example .env
npm run prisma:generate
```

Ajouter ensuite la clé IA dans le fichier `.env` :

```text
OPENCODE_GO_API_KEY=...
```

Lancer avec Docker :

```powershell
docker compose up --build
```

Commandes utiles :

```powershell
npm run prisma:migrate
npm run prisma:seed
npm run build
npm test
npx prisma validate
```

URLs backend :

```text
API:     http://localhost:3000/api
Swagger: http://localhost:3000/api/docs
Health:  http://localhost:3000/health
MinIO:   http://localhost:9001
```

## Modules backend principaux

- auth : connexion, MFA, JWT, refresh token et utilisateur connecté
- consents : consentement et CGU
- users : gestion des comptes, rôles et paramètres
- employees : collaborateurs, détails et imports
- dashboard : indicateurs RH par rôle
- documents : documents RH, validation, archivage et indexation
- generated-documents : documents générés
- rag : indexation et recherche dans les documents RH
- chat : assistant IA ARIA, historique et actions proposées
- onboarding : onboarding et offboarding
- notifications : notifications utilisateur
- hr-contact : messages et demandes vers les RH
- audit : historique des actions sensibles
- qvt : analyses QVT agrégées
- alerts : alertes RH et sécurité
- admin : fonctionnalités administrateur
- data-erasure : demandes de suppression de données

## Rôles utilisateurs

- Collaborateur : consulte ses informations, fait des demandes, suit ses congés et utilise ARIA.
- Manager : suit son équipe, valide les demandes et consulte des indicateurs agrégés.
- RH : gère les collaborateurs, demandes, documents, modèles et messages RH.
- Administrateur : gère les comptes, la supervision IA, les audits et la conformité.
- QVT : consulte uniquement des analyses anonymes et agrégées.

## Assistant IA RH ARIA

ARIA est l'assistant IA intégré à Intelli-Talent RH.

Il peut :

- Répondre aux questions RH
- Chercher dans les documents RH approuvés
- Utiliser uniquement les données autorisées selon le rôle
- Proposer des demandes de congés ou de documents
- Refuser de répondre lorsqu'une information n'est pas fiable ou autorisée

Les actions proposées par ARIA ne sont pas exécutées automatiquement. L'utilisateur doit toujours confirmer l'action.

## Sécurité et confidentialité

La plateforme applique plusieurs principes :

- Les droits sont contrôlés côté backend
- Chaque rôle accède uniquement aux données autorisées
- Les documents sensibles sont protégés
- Certaines données peuvent être anonymisées
- Les actions importantes sont enregistrées dans des audit logs
- Les réponses IA sont limitées aux données approuvées
- Les analyses QVT sont uniquement agrégées et ne montrent pas de scores individuels

## Comptes de démonstration

Les comptes de démonstration peuvent varier selon le fichier de seed, mais les comptes habituels sont :

```text
admin@ydays.local
hr@ydays.local
manager@ydays.local
collab@ydays.local
qvt@ydays.local
```

Le parcours de connexion peut demander une validation MFA lors de la première connexion.



## Limites du MVP

Le projet est une version de démonstration avancée, mais il ne couvre pas encore tous les besoins d'un SIRH complet.

Les éléments suivants peuvent être améliorés dans une version future :

- Intégration paie
- Synchronisation avec un SIRH externe
- Notifications email en production
- Déploiement cloud complet
- Supervision avancée des modèles IA
- Certifications sécurité
- Cycle complet de conformité DPO

## Résumé

Intelli-Talent RH est une solution RH intelligente qui aide les entreprises à centraliser leurs processus RH, réduire les tâches répétitives, sécuriser les données sensibles et améliorer l'expérience collaborateur grâce à une plateforme unique et un assistant IA contrôlé.
