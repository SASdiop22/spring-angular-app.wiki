Seeders. Ils constituent la base de données de test.

Voici ce que j'ai retenu de la logique de peuplement de  la base de données :
### 1. Hiérarchie et Dépendances de Données

L'ordre d'exécution est crucial et respecté dans votre logique de "Data Populating" : 
| Seeder | Description & Rôles | Relations & Spécificités |
| :--- | :--- | :--- |
| **UserSeeder** | Crée les comptes de base (identifiants). | Assigne les rôles Spring Security (`ROLE_CANDIDAT`, `ROLE_RH`, etc.). |
| **CandidatSeeder** & **EmployeSeeder** | Étendent les `UserEntity`. | Utilise `@MapsId`. Définit les privilèges RH et les statuts "demandeur de poste". |
| **JobOfferSeeder** | Génère les offres d'emploi. | S'appuie sur les employés typés "Demandeurs". États : `DRAFT`, `OPEN`, `FILLED`. |
| **ApplicationSeeder** | Gère les candidatures. | Crée les liens (jointures) entre les candidats et les offres. |
| **ApplicationNoteSeeder** | Gère les retours d'entretiens. | Ajoute la couche de feedback interne sur les candidatures. |

### 2. Etat au démarrage de l'application

Utilisateurs & Rôles (UserSeeder)
| ID | Username | Type / Rôle | Profil lié | Détails spécifiques |
| :--- | :--- | :--- | :--- | :--- |
| 1 | alice.rh | **RH** | Employé | Dpt: RH, RH Privilege: true |
| 2 | bob.admin | **ADMIN** | Employé | Dpt: IT, Admin Privilege: true |
| 3 | cathy.employe | **EMPLOYE** | Employé | Dpt: Ventes |
| 4 | jean.rgpd | **CANDIDAT** | Candidat | Consentement expiré (il y a 23 mois) |
| 5 | marie.hired | **CANDIDAT** | Candidat | Consentement valide (il y a 1 mois) |
| 6 | sophie.onboard | **CANDIDAT** | Candidat | Consentement valide (il y a 2 mois) |
| 7 | dylan.demandeur | **EMPLOYE** | Employé | Dpt: Technique |
| 8 | paul.rejet | **CANDIDAT** | Candidat | Consentement valide (il y a 5 jours) |


Offres d'Emploi (JobOfferSeeder)
| ID | Titre de l'offre | Créateur (ID) | Statut Initial | Scénario de test |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Dev Java S1 | Cathy (3) | **DRAFT** | Cycle de vie & Sécurité |
| 2 | Data Analyst S2 | Dylan (7) | **OPEN** | Test RGPD (Jean) |
| 3 | Product Manager S3 | Dylan (7) | **OPEN** | Recrutement complet (Sophie) |


Candidatures & Processus (ApplicationSeeder)
| ID | Candidat (ID) | Offre (ID) | Statut | CV URL |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Jean (4) | Offre 2 | **RECEIVED** | `.../jean_cv.pdf` |
| 2 | Sophie (6) | Offre 3 | **RECEIVED** | `.../sophie_cv.pdf` |
| 3 | Marie (5) | Offre 3 | **SHORTLISTED** | `.../marie_cv.pdf` |


Journal de recrutement (ApplicationNoteSeeder)
| Lié à l'App ID | Auteur (ID) | Étape | Contenu |
| :--- | :--- | :--- | :--- |
| 1 (Jean) | Dylan (7) | **Entretien Technique** | Profil technique solide... |
| 3 (Marie) | Alice (1) | **Revue de dossier** | Préavis de 3 mois à négocier. |
| 2 (Sophie) | Alice (1) | **Validation Finale** | Lancement onboarding. |
