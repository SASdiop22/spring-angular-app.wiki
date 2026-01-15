### 1. Architecture des Utilisateurs & Gestion des Rôles

Le système repose sur une séparation stricte entre l'authentification technique et les profils métiers.
Types d'utilisateurs (UserTypeEnum)

    Visiteur : Accès public (consultation et dépôt de candidature).

    Candidat : Utilisateur externe gérant son dossier.

    Employé : Collaborateur interne.

    RH : Gestionnaire administratif (possède rhPrivilege).

    Administrateur : Gestion technique (possède adminPrivilege).

Rôles Spécifiques

    Le Demandeur : Un Employé ayant le flag demandeurDePoste. Il initie le besoin en recrutement et valide les compétences techniques.

    Le Référent : Lors d'une embauche, le Demandeur devient automatiquement le référent hiérarchique du nouveau collaborateur (referent_employe_id).

### 2. Cycle de Vie d'une Offre d'Emploi (JobOfferEntity)

Le processus de publication est collaboratif entre le Demandeur et les RH.

| Statut | Description | Acteur Clé | Conditions de passage |
| :--- | :--- | :--- | :--- |
| **DRAFT** | Brouillon initial. | Demandeur | Saisie de l'intitulé et des compétences. |
| **PENDING** | En attente de validation. | RH | L'offre est soumise pour révision. |
| **OPEN** | Publiée officiellement. | RH | Saisie du salaire et du télétravail. |
| **CLOSED** | Retirée du site. | RH | Clôture manuelle ou fin de validité. |
| **FILLED** | Poste pourvu. | Système | Déclenché par la validation d'une embauche. |

### 3. Gestion des Candidatures (ApplicationEntity)
Dépôt et Conformité RGPD

    Validation : Un candidat ne peut postuler que si son consentement est valide (isRgpdCompliant()).

    Règle : Date du jour - consentDate < 2 ans.
Workflow de Recrutement

Le passage d'un statut à l'autre déclenche des obligations de saisie de données :

    Phase d'Évaluation : Les statuts ATTENTE_ENTRETIEN et ATTENTE_TEST_TECHNIQUE exigent la saisie d'un LocalDateTime et d'un lieu/lien de réunion.

    Notification : Un e-mail automatique est envoyé au candidat dès la validation de ces statuts.

    Notes Internes : Le Demandeur et les RH utilisent les ApplicationNoteEntity pour échanger des feedbacks confidentiels.

Gestion des Rejets

    Statut REJETÉE : Obligation de saisir un commentaire de justification.

    Feedback : Le commentaire est automatiquement transmis au candidat par e-mail pour garantir un retour constructif.

### 4. Finalisation et Onboarding

C'est l'étape la plus critique du système, impliquant une mutation atomique des données.
Processus d'Embauche (HIRED)

Dès qu'une candidature est marquée comme EMBAUCHE, le système exécute les actions suivantes :

    Mutation de l'Utilisateur : Le UserType passe de CANDIDAT à EMPLOYE. Les droits Spring Security sont mis à jour (ROLE_EMPLOYE).

    Gestion des Profils : Le CandidatEntity est archivé. Un nouveau EmployeEntity est créé et lié au UserEntity existant via @MapsId.

    Lien Hiérarchique : L'ID du Demandeur est injecté dans le champ referent_employe_id du nouvel employé.

    Clôture : L'offre d'emploi passe automatiquement en statut FILLED.