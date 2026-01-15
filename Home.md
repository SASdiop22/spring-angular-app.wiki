# 🚀 Bienvenue sur le Wiki du Projet Recruit-MIAGE

Ce wiki centralise la documentation technique, fonctionnelle et les procédures de test de notre application de gestion de recrutement Spring Boot.
## 📌 Présentation du Projet

L'application est une plateforme ATS (Applicant Tracking System) permettant de gérer le cycle de vie complet d'une offre d'emploi, de la création du besoin par un manager jusqu'à l'onboarding du candidat.

## 🛠 Architecture & Technologies

    Backend : Java 17, Spring Boot 3, Spring Security (JWT).

    Base de données : H2 (Développement) / PostgreSQL (Production).

    Sécurité : RBAC (Role-Based Access Control) avec 4 rôles : CANDIDAT, EMPLOYE, RH, ADMIN.

    Tests : Fichiers .http pour les tests d'intégration API.


## 📖 Navigation Rapide

### 1. Cycle de vie des Offres (Spec 2)

Découvrez comment une offre passe du statut DRAFT (créée par un employé) à OPEN (publiée par les RH), jusqu'à sa clôture CLOSED ou FILLED.

    🔗 [Consulter la documentation des Job Offers](https://www.google.com/search?q=./test_joboffer_controller.http)

### 2. Candidatures & RGPD (Spec 3)

Détails sur le processus de candidature, la gestion du consentement (valide 2 ans) et le droit à l'oubli.

    🔗 [Consulter la gestion Candidats](https://www.google.com/search?q=./test_candidat_controller.http)

### 3. Processus de Recrutement (Spec 4 & 5)

Suivi du journal de recrutement (notes d'entretien), changement de statut des candidatures et automatisation de l'onboarding lors d'une embauche.

    🔗 [Détails du Workflow de Recrutement](https://www.google.com/search?q=./test_scenario_3.http)

### 4. Sécurité & Permissions

Tableau croisé des droits d'accès par endpoint et par rôle.

    🔗 [Matrice des droits (RBAC)](https://www.google.com/search?q=./SecurityConfig.java)


## 🧪 Guide des Tests

Pour valider le fonctionnement du système, nous utilisons des scénarios de test complets :

Le système distingue les utilisateurs techniques (comptes) des profils métiers (Candidats ou Employés).
| Scénario | Description | Fichier |
| :--- | :--- | :--- |
| **S1** | Cycle de vie de l'offre | `test_scenario_1.http` |
| **S2** | Renouvellement RGPD | `test_scenario_2.http` |
| **S5** | Embauche & Mutation de profil | `test_scenario_5.http` |
| **S6** | Journal de recrutement | `test_scenario_6.http` |


## 🚀 Démarrage Rapide (API)

    Aller dans le dossier : cd backend

    Lancer l'application : mvn spring-boot:run

    Initialisation : Les Seeders (User, Job, etc.) s'exécutent automatiquement pour peupler la base de test.

    Authentification : Utilisez l'endpoint /api/auth/login pour récupérer un token JWT.
