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