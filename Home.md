# 🚀 Bienvenue sur le Wiki du Projet Recruit-MIAGE


Ce wiki centralise la documentation technique, fonctionnelle et les procédures de test de notre application de gestion de recrutement Spring Boot.


## 📌 Présentation du Projet

L'application est une plateforme ATS (Applicant Tracking System) permettant de gérer le cycle de vie complet d'une offre d'emploi, de la création du besoin par un manager jusqu'à l'onboarding du candidat.


## 🛠 Architecture & Technologies

    Backend : Java 17, Spring Boot 3, Spring Security (JWT).

    Base de données : H2 (Développement) / PostgreSQL (Production).

    Sécurité : RBAC (Role-Based Access Control) avec 4 rôles : CANDIDAT, EMPLOYE, RH, ADMIN.

    Tests : Fichiers .http pour les tests d'intégration API.


## 🧪 Guide des Tests

Pour valider le fonctionnement du système, nous utilisons des scénarios de test complets :

Le système distingue les utilisateurs techniques (comptes) des profils métiers (Candidats ou Employés).
| Scénario | Description | Fichier |
| :--- | :--- | :--- |
| **S1** | Cycle de vie de l'offre | `test_scenario_1.http` |
| **S2** | Renouvellement RGPD | `test_scenario_2.http` |
| **S5** | Embauche & Mutation de profil | `test_scenario_5.http` |
| **S6** | Journal de recrutement | `test_scenario_6.http` |


## 🚀 Démarrage Rapide 

Backend

    Aller dans le dossier : cd backend

    Lancer l'application : mvn clean install

    Initialisation : Les Seeders (User, Job, etc.) s'exécutent automatiquement pour peupler la base de test.

    Authentification : Utilisez l'endpoint /api/auth/login pour récupérer un token JWT.

Frontend

    Dans un autre terminal : cd frontend

    Lancer l'interface : >> npm install  # First time only  
                         >> npm start          
                         >> npm start                  
