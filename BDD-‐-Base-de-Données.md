### 1. Implémentation du schéma de données 

```mermaid

erDiagram
    %% --- Noyau Utilisateurs ---
    USER {
        Long id
        String username
        String password
        String email
        String userType
        LocalDateTime createdAt
    }

    ROLE {
        Long id
        String name
    }

    USER ||--o{ ROLE : "possède"

    %% --- Spécialisation Utilisateurs ---
    CANDIDAT {
        Long id
        String ville
        LocalDateTime consentDate
    }

    EMPLOYE {
        Long id
        String departement
        String poste
        String telephoneInterne
        Boolean isRhPrivilege
        Boolean isAdminPrivilege
        Boolean isDemandeurDePoste
    }

    USER ||--|| CANDIDAT : "est"
    USER ||--|| EMPLOYE : "est"
    
    %% --- Référent / Hiérarchie (Spec 5.2) ---
    EMPLOYE ||--o{ CANDIDAT : "est référent de"

    %% --- Gestion des Offres ---
    JOB_OFFER {
        Long id
        String title
        String description
        String status
        Double salaryRange
        Integer remoteDays
    }

    EMPLOYE ||--o{ JOB_OFFER : "crée / possède"

    %% --- Candidatures ---
    APPLICATION {
        Long id
        String status
        String cvUrl
        String coverLetter
        String rejectionReason
    }

    CANDIDAT ||--o{ APPLICATION : "postule via"
    JOB_OFFER ||--o{ APPLICATION : "reçoit"

    %% --- Journal de recrutement (Spec 4.3) ---
    APPLICATION_NOTE {
        Long id
        String stepName
        String content
        LocalDateTime createdAt
    }

    APPLICATION ||--o{ APPLICATION_NOTE : "contient"
    USER ||--o{ APPLICATION_NOTE : "rédigée par (auteur)"

````

| Composant | Technologie / Mode | Usage & Description |
| :--- | :--- | :--- |
| **SGBD** | H2 & PostgreSQL | **H2** pour la rapidité en développement et **PostgreSQL** pour la robustesse en production. |
| **ORM** | JPA / Hibernate | Assure la transformation automatique des objets Java (Entities) en tables SQL. |
| **Génération** | Mode `update` / `create` | Synchronisation automatique du schéma de la base de données selon l'état du code. |