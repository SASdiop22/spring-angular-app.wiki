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


    DRAFT (Brouillon)
        Description : État initial de création de l'offre.
        Acteur Clé: Demandeur.
        Conditions de passage : Nécessite la saisie de l'intitulé du poste et des compétences requises.


    PENDING (En attente)
        Description : Phase de révision administrative.
        Acteur Clé : RH.
        Conditions de passage : L'offre est officiellement soumise pour validation interne.


    OPEN (Ouverte)
        Description : L'offre est publiée officiellement et visible par les candidats.
        Acteur Clé : RH.
        Conditions de passage : Finalisation du dossier avec la saisie du salaire et des modalités de télétravail.


    CLOSED (Clôturée)
        Description : L'offre est retirée du site de recrutement.
        Acteur Clé : RH.
        Conditions de passage : Action manuelle de clôture ou expiration de la date de validité.


    FILLED (Pourvue)
        Description : Le processus de recrutement est terminé avec succès.
        Acteur Clé : Système.
        Conditions de passage : Changement automatique déclenché par la validation d'une embauche dans l'outil.

### 3. Gestion des Candidatures (ApplicationEntity)
A. Dépôt et Conformité RGPD

    Validation : Un candidat ne peut postuler que si son consentement est valide (isRgpdCompliant()).

    Règle : Date du jour - consentDate < 2 ans.

B. Workflow de Recrutement

Le passage d'un statut à l'autre déclenche des obligations de saisie de données :

    Phase d'Évaluation : Les statuts ATTENTE_ENTRETIEN et ATTENTE_TEST_TECHNIQUE exigent la saisie d'un LocalDateTime et d'un lieu/lien de réunion.

    Notification : Un e-mail automatique est envoyé au candidat dès la validation de ces statuts.

    Notes Internes : Le Demandeur et les RH utilisent les ApplicationNoteEntity pour échanger des feedbacks confidentiels.

C. Gestion des Rejets

    Statut REJETÉE : Obligation de saisir un commentaire de justification.

    Feedback : Le commentaire est automatiquement transmis au candidat par e-mail pour garantir un retour constructif.