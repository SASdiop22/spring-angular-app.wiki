Choix Technologiques

Justifiez brièvement vos outils :

    SGBD : H2 pour le développement, PostgreSQL pour la production).

    ORM JPA/Hibernate : Pour la transformation automatique des objets Java en tables SQL.

    Génération des tables : Utilisation du mode update ou create de Hibernate pour synchroniser le code et la base.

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