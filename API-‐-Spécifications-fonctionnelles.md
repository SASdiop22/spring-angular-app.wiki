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


***

### 1. Spécifications non implémentées (Absentes)

Le Matching automatique (Spec 3.A) :

    La comparaison entre les skillsRequired de l'offre et les compétences du profil candidat n'est pas codée.

    État actuel : Le code contient des commentaires "Version B" mais aucune logique de calcul de score.

La Gestion de l'échec d'embauche (Spec 5.1) :

    Si un candidat refuse l'offre (TENTATIVE_RECRUTEMENT_ÉCHOUÉE), le système doit vérifier s'il reste des candidats PRÉSELECTIONNÉE ou rouvrir l'offre.

    État actuel : Cette logique conditionnelle manque dans le ApplicationServiceImpl.
Création automatique du profil EmployeEntity (Spec 6) :

    Lors du passage à HIRED, vous changez bien le UserType et le rôle, mais vous ne créez pas l'entrée correspondante dans la table EmployeEntity. Le nouvel employé aura un compte mais pas de "fiche employé" (poste, département interne, etc.).

Le Tableau de bord visuel (Spec 4.3) :

    L'organisation "par onglets ou colonnes" est une spécification Front-End. Côté API, il manque un endpoint spécifique pour récupérer les candidatures groupées par statut (ex: GET /api/applications/kanban).

### 2. Spécifications partiellement implémentées

Les Notifications E-mail (Spec 4.2, 4.4, 5.1) :

    Problème : Pour l'instant, le code se contente de System.out.println("E-MAIL AUTO...").
    Reste à faire : Intégrer un vrai service de mail (JavaMailSender) pour envoyer les convocations, les motifs de rejet et les propositions d'embauche.

Planification et RDV (Spec 4.2) :

    Problème : Le système impose bien la saisie de la date/lieu dans le DTO, mais il n'y a aucune vérification de cohérence (ex: vérifier que la date du RDV n'est pas dans le passé).

Système de permissions cumulées (Spec 7) :

    Bien que le UserRoleEntity existe, les tests montrent que l'attribution de rôles multiples (un Employé qui devient aussi RH) n'est pas encore gérée par une interface ou un service dédié.



***


### _Prompt Contexte Specifications Fonctionnelle_


```txt
Spécifications Fonctionnelles : Plateforme Job Dating

1. Gestion des Utilisateurs et Rôles
L'accès à l'application est segmenté en cinq types d'utilisateurs via UserTypeEnum et un système de permissions fines :
Visiteur : Peut consulter les offres et postuler.
Candidat : Gère son profil, ses candidatures et ses documents.
Employé (Standard) : Utilisateur interne de l'entreprise.
RH : Gère la publication, la modération et la clôture administrative des offres. Possède le flag rhPrivilege.
Administrateur : Gestion technique du système et des droits. Possède le flag adminPrivilege.
Le rôle "Demandeur" : Il s'agit d'un Employé possédant le flag demandeurDePoste. Il peut formuler des besoins en recrutement et évaluer techniquement les candidats.

2. Cycle de vie d'une Offre d'Emploi
A. Création et Publication
Demande de poste (Draft) : Un Employé (demandeurDePoste) crée une offre. Il doit spécifier : le département (ex: IT, SI, Finance), l'intitulé, la description et les compétences clés (skillsRequired).
Validation et Enrichissement (Pending) : L'offre passe en statut PENDING. Un membre RH enrichit l'offre avec le salaire (Double), le nombre de jours de télétravail (Integer) et publie l'offre.
Visibilité (Open) : Une fois publiée (OPEN), l'offre est accessible publiquement.
B. États de l'offre (JobStatusEnum)
L'offre peut prendre les statuts suivants dans le code :
DRAFT : Brouillon initial.
PENDING : En attente de validation RH.
OPEN : Publiée et ouverte aux candidatures.
CLOSED : Retirée de la liste publique.
FILLED : Poste pourvu.

3. Gestion des Candidatures
A. Dépôt et RGPD
Le candidat postule via son compte.
Vérification RGPD : Le système vérifie automatiquement que le consentement du candidat est valide (date de création du profil < 2 ans).
Matching : (À implémenter) Comparaison entre les tags de l'offre et le profil.
B. Suivi
Le candidat dispose d'un tableau de bord pour suivre l'évolution de son statut (de RECEIVED à HIRED).

4. Processus de Recrutement (Back-Office)
A. Évaluation et Privilèges
RH : Seuls les utilisateurs avec rhPrivilege peuvent changer le statut d'une offre en "Publiée".
Demandeur : Accède au détail technique et ajoute des notes de feedback.
4.1. Gestion du Workflow de Candidature
Le système doit permettre aux RH et au Demandeur de poste de faire progresser une candidature à travers un cycle de vie précis. Chaque changement de statut doit être historisé et peut déclencher des actions automatiques.
Les différents statuts d'une candidature :
Initial : REÇUE
Évaluation : ATTENTE_ENTRETIEN, ATTENTE_TEST_TECHNIQUE, ENTRETIEN_RÉALISÉ.
Sélection : PRÉSELECTIONNÉE, REJETÉE.
Finalisation : TENTATIVE_RECRUTEMENT_ATTENTE, TENTATIVE_RECRUTEMENT_ÉCHOUÉE, EMBAUCHE.
4.2. Planification et Rendez-vous
Pour les étapes clés nécessitant un échange direct, le système impose la saisie d'informations logistiques.
Déclenchement : Obligatoire lorsque le statut passe à ATTENTE_ENTRETIEN, ATTENTE_TEST_TECHNIQUE ou TENTATIVE_RECRUTEMENT_ATTENTE.
Données requises : Date et heure du rendez-vous (LocalDateTime) et lieu/lien de réunion.
Action Automatique : Envoi d'un e-mail de confirmation au candidat avec les détails du rendez-vous dès la validation du statut.
Modification : En cas d'indisponibilité du candidat, le RH ou le demandeur peut modifier manuellement la date dans le système suite à un échange externe (e-mail/téléphone).
4.3. Système de Suivi et de Notes
Afin de centraliser l'évaluation, une interface de prise de notes doit être disponible pour chaque candidature.
Tableau de bord de suivi : Les candidatures sont organisées visuellement (par onglets ou colonnes) selon leur état d'avancement.
Journal de recrutement : À chaque étape, les recruteurs (RH et Demandeur) peuvent saisir des commentaires.
Confidentialité : Ces notes sont strictement internes et ne sont jamais visibles par le candidat.
4.4. Gestion des Rejets
Le processus de rejet doit être documenté et transparent pour le candidat.
Motif de rejet : Lors du passage au statut REJETÉE, le recruteur doit obligatoirement saisir un commentaire de justification dans l'onglet "Rejet".
Notification : Un e-mail automatique est envoyé au candidat, incluant le motif de rejet saisi par le recruteur pour garantir un feedback constructif.

5. Clôture de l'Offre et Embauche
5.1. Processus de Décision Finale
Offre d'embauche : Le passage au statut TENTATIVE_RECRUTEMENT_ATTENTE déclenche l'envoi de la proposition formelle par e-mail.
Gestion de l'échec : Si le candidat refuse (TENTATIVE_RECRUTEMENT_ÉCHOUÉE), le recruteur doit puiser dans le vivier des candidatures PRÉSELECTIONNÉE. Si aucune autre candidature n'est disponible, l'offre d'emploi repasse automatiquement en statut OUVERT.
5.2. Finalisation (Onboarding Technique)
Lorsque le statut EMBAUCHE est validé, le système effectue les opérations atomiques suivantes :
Clôture de l'offre : Le statut de l'offre d'emploi devient EMBAUCHE_EFFECTUÉE et elle disparaît des listes publiques.
Mutation du profil : Le compte User du candidat est mis à jour : son type devient EMPLOYE et son rôle de sécurité devient ROLE_EMPLOYE.
Archivage : Le profil Candidat est marqué comme archivé.
Lien Hiérarchique : Le demandeur de poste (créateur de l'offre) est automatiquement enregistré comme le référent/manager du nouvel employé dans la base de données.


6. Clôture et Succès (Onboarding) Lorsqu'une candidature est retenue (HIRED) :
Automatisation du statut : L'offre d'emploi passe automatiquement en statut FILLED.
Lien Hiérarchique : Le candidat recruté est officiellement lié à son recruteur en base de données via le champ referent_employe_id dans la table users.
Transformation du profil:
Le compte utilisateur du candidat est mis à jour : son UserType passe de CANDIDAT à EMPLOYE.
Le profil CandidatEntity est marqué comme archivé (pour conserver l'historique des candidatures).
Un nouveau profil EmployeEntity est automatiquement créé et lié à l'utilisateur, lui ouvrant les accès aux fonctionnalités internes (ex: consulter les collègues, devenir futur demandeur de poste).

7. Sécurité et Audit
Gestion des accès : Utilisation de UserRoleEntity (système Many-to-Many) pour cumuler des droits (ex: un Employé qui est aussi RH).
Traçabilité : Chaque utilisateur possède une date de création (createdAt) pour l'audit et le respect des durées de conservation de données.

````