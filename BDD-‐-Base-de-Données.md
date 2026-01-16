### 1. Implémentation du schéma de données 

```mermaid

erDiagram
    %% --- Noyau Utilisateurs ---
    USER {
        Long id PK
        String username
        String password
        String nom
        String prenom
        String email
        String telephone
        String userType
        LocalDateTime createdAt
    }

    ROLE {
        Long id PK
        String name
    }

    %% Relation Many-to-Many via user_roles_map
    USER }o--o{ ROLE : "user_roles_map"

    %% --- Spécialisation via @MapsId ---
    CANDIDAT {
        Long user_id PK, FK
        String telephone
        String ville
        Boolean archived
        LocalDateTime consentDate
    }

    EMPLOYE {
        Long user_id PK, FK
        String poste
        String departement
        String telephoneInterne
        Boolean demandeurDePoste
        Boolean rhPrivilege
        Boolean adminPrivilege
    }

    USER ||--o| CANDIDAT : "profile (OneToOne)"
    USER ||--o| EMPLOYE : "profile (OneToOne)"
    
    %% --- Hiérarchie & Parrainage ---
    EMPLOYE ||--o{ EMPLOYE : "est le référent (manager) de"
    EMPLOYE ||--o{ USER : "encadre (recrues liées)"

    %% --- Gestion des Offres ---
    JOB_OFFER {
        Long id PK
        String title
        String description
        String status
        Double salaryRange
        Integer remoteDays
        String location
        LocalDateTime publishedAt
    }

    EMPLOYE ||--o{ JOB_OFFER : "creator_id"

    %% --- Candidatures ---
    APPLICATION {
        Long id PK
        String current_status
        String cvUrl
        String coverLetter
        String rejectionReason
        LocalDateTime meetingDate
        String meetingLocation
        Integer matchingScore
        String technicalFeedback
    }

    CANDIDAT ||--o{ APPLICATION : "candidate_id"
    JOB_OFFER ||--o{ APPLICATION : "job_id"
    EMPLOYE ||--o{ APPLICATION : "interviewer_id"

    %% --- Journal de recrutement ---
    APPLICATION_NOTE {
        Long id PK
        String stepName
        String content
        LocalDateTime createdAt
    }

    APPLICATION ||--o{ APPLICATION_NOTE : "application_id"
    USER ||--o{ APPLICATION_NOTE : "author_id"

````

| Composant | Technologie / Mode | Usage & Description |
| :--- | :--- | :--- |
| **SGBD** | H2 & PostgreSQL | **H2** pour la rapidité en développement et **PostgreSQL** pour la robustesse en production. |
| **ORM** | JPA / Hibernate | Assure la transformation automatique des objets Java (Entities) en tables SQL. |
| **Génération** | Mode `update` / `create` | Synchronisation automatique du schéma de la base de données selon l'état du code. |