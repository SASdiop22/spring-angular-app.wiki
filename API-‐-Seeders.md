Seeders. Ils constituent la base de données de test.

Voici ce que j'ai retenu de la logique de peuplement de  la base de données :
### 1. Hiérarchie et Dépendances de Données

L'ordre d'exécution est crucial et respecté dans votre logique de "Data Populating" :

    UserSeeder : Crée les comptes de base avec les identifiants de connexion et les rôles Spring Security (ROLE_CANDIDAT, ROLE_RH, etc.).

    CandidatSeeder & EmployeSeeder : Étendent les UserEntity via @MapsId. Le EmployeSeeder définit notamment qui possède le rhPrivilege ou est demandeurDePoste.

    JobOfferSeeder : Utilise les employés typés "Demandeurs" pour créer des offres dans différents états (DRAFT, OPEN, FILLED).

    ApplicationSeeder : Crée les liens entre les candidats et les offres.

    ApplicationNoteSeeder : Ajoute la couche de feedback interne.

| Statut | Description | Acteur Clé |
| :--- | :--- | :--- |
| **DRAFT** | Brouillon initial | Demandeur |
| **OPEN** | Publiée officiellement | RH |
