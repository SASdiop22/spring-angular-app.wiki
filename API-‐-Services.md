## IMPLEMENTATIONS
Classes de services. Elles constituent le cœur logique de votre application et orchestrent les interactions entre vos entités et vos repositories pour répondre aux spécifications métier.

### 1. Gestion du Workflow de Recrutement (ApplicationServiceImpl & NoteService)

Le système orchestre les transitions d'état des candidatures et la traçabilité des échanges :

    Transitions d'États : ApplicationServiceImpl gère le cycle de vie via updateStatus. Il impose des contraintes logistiques (date de RDV obligatoire) pour les statuts d'entretien ou de test technique (Spec 4.2).

    Journal de Bord : ApplicationNoteServiceImpl centralise la création des feedbacks internes. Il utilise le SecurityContext pour identifier automatiquement l'auteur (RH ou Demandeur) et garantir l'intégrité du journal (Spec 4.3).

    Gestion des Rejets : Le service automatise l'envoi d'emails de rejet et impose la saisie d'un motif, assurant la transparence envers le candidat (Spec 4.4).

    Entretiens : La méthode scheduleInterview dans ApplicationServiceImpl centralise la logistique : elle assigne un interviewerId, une date et un lieu, tout en faisant basculer le statut en INTERVIEW_PENDING.



* Logique Transactionnelle : Utilisation de @Transactional pour garantir l'atomicité des changements d'état complexes.

* Sécurité Contextuelle : Récupération de l'utilisateur courant via SecurityContextHolder pour la traçabilité des notes sans passage d'ID en paramètre API.

* Contraintes Métiers : Méthode privée isStatusRequiringMeeting pour valider l'intégrité des données selon le statut visé.

### 2. Automatisation du Onboarding et Mutation (ApplicationServiceImpl & UserServiceImpl)

Ces services gèrent la transformation critique d'un candidat en employé lors du succès d'un recrutement (Spec 5.2 & 6) :

    Mutation de Profil : Lors du passage au statut HIRED, le service réalise des opérations atomiques : clôture de l'offre (FILLED), archivage du profil candidat, et mise à jour du UserType vers EMPLOYE.

    Lien Hiérarchique : La méthode finaliserEmbauche dans UserServiceImpl réalise l'ancrage hiérarchique final en liant le candidat recruté à son référent (le demandeur original)

    Sécurité des Accès : Mise à jour dynamique des rôles Spring Security (ROLE_EMPLOYE) pour ouvrir les droits internes au nouvel arrivant.



* Opérations Atomiques : Utilisation de saveAndFlush pour forcer la synchronisation en base avant le mapping DTO, assurant que le referentId est bien présent.

* Gestion des Privilèges : Méthodes dédiées (updateRhPrivilege) pour manipuler les flags techniques et les rôles associés de manière cohérente.

### 3. Publication et Services Transverses (JobOfferServiceImpl & CvExtractor)

Cette partie gère l'amont du processus, de la définition du besoin à la réception technique des dossiers :

    Cycle de l'Offre : JobOfferServiceImpl implémente le flux de validation RH. Il utilise la méthode métier de l'entité validateAndPublish pour s'assurer que les données de salaire et de télétravail sont présentes (Spec 2.A).

    Extraction de Données : CvTextExtractorServiceImpl utilise Apache Tika pour transformer les documents (PDF/Docx) en texte brut, préparant ainsi le terrain pour le futur moteur de matching (Spec 3.A).

    Moteur de recherche intelligent : Le service de recherche de JobOfferServiceImpl adapte dynamiquement les résultats : les profils privilégiés (RH/Admin) accèdent à tous les dossiers (DRAFT, PENDING), tandis que les candidats ne voient que les offres OPEN.



* Délégation Métier : Le service appelle les méthodes internes de l'entité (entity.validateAndPublish), respectant le principe d'un modèle métier riche.

* Robustesse : Nettoyage des caractères spéciaux et des espaces superflus lors de l'extraction de texte pour optimiser le traitement ultérieur.

### 4. Sécurité et Contrôle d'Accès (SecurityService)

Une couche de sécurité granulaire pour protéger les ressources :

    Vérification de Propriété : Le SecurityService valide que seul le créateur d'une offre (ou le propriétaire d'une candidature) peut effectuer des modifications sensibles.

    Logique de Remontée : Capacité à vérifier la légitimité d'un utilisateur en "remontant" les relations (ex: de la Candidature vers le Créateur de l'Offre parente).


* Abstractions de Sécurité : Utilisation de l'expression @Service("securityService") permettant d'utiliser ces méthodes directement dans les annotations @PreAuthorize des contrôleurs.

### 5. À consolider :

    Gestion des Exceptions : Plusieurs services lancent des RuntimeException génériques. Il serait préférable de créer des exceptions personnalisées (ex: IllegalStatusTransitionException) pour un meilleur traitement par un GlobalExceptionHandler.

    Synchronisation Onboarding : La logique de création de l'entité EmployeEntity lors de l'embauche (HIRED) semble répartie entre le service de candidature et d'utilisateur. Une centralisation dans un OnboardingService pourrait simplifier la maintenance.


***
## INTERFACES
Interfaces de services. Elles définissent le contrat que vos implémentations doivent respecter et structurent les points d'entrée de votre logique métier en accord avec vos spécifications fonctionnelles.

### 1. Gestion des Candidatures (ApplicationService)

Cette interface définit les interactions critiques entre les candidats et les offres d'emploi :

    Action de Postuler : La méthode apply centralise le dépôt de dossier, incluant la gestion documentaire (CV, lettre de motivation).

    Pilotage du Statut : La méthode updateStatus est le pivot du workflow de recrutement (Spec 4.1), permettant de faire transiter un dossier de RECEIVED jusqu'à HIRED.

    Accès Sécurisé : Les méthodes de recherche (findAll, findByCandidateId) permettent de dissocier les vues administratives (RH) des tableaux de bord personnels (Candidats).

    Récapitulatif technique
* Contrats de Données : Utilisation systématique de DTO (ApplicationDTO, ApplicationStatusUpdateDTO) pour l'échange d'informations avec la couche Web.
* Identification Métier : Passage d'IDs longs (Long jobOfferId, Long candidateId) pour garantir la traçabilité des relations entre entités.

### 2. Gestion des Offres et Publication (JobOfferService)

Cette interface encadre le cycle de vie des besoins en recrutement, de la création à la clôture :

    Processus d'Enrichissement : La méthode enrichAndPublish (Spec 2.A) est cruciale : elle permet aux RH de transformer un brouillon technique en offre publique en y injectant les données de salaire et de télétravail.

    Visibilité Publique : findAllOpen assure que seuls les postes actifs sont exposés aux visiteurs.

    Maintenance : Les méthodes de CRUD standard (create, update, delete) sont complétées par une recherche par mot-clé pour le back-office.



* Workflow RH : Typage strict via JobStatusEnum pour les mises à jour de statut globales.

* Séparation des Rôles : Distinction entre la création (Demandeur) et l'enrichissement/publication (RH) via des méthodes dédiées.

### 3. Gestion du Profil Candidat et RGPD (CandidatService)

Cette interface assure le suivi des utilisateurs externes et la conformité légale :

    Maintenance RGPD : La méthode renewConsent implémente directement la spécification 3.A, permettant de réinitialiser la période de validité de 2 ans.

    Cycle de Vie Utilisateur : Gestion complète du profil, de la mise à jour des coordonnées à la suppression (deleteCandidat) qui doit entraîner le nettoyage des données liées.



* Couplage Identité : La méthode findByUsername assure le lien entre le compte de sécurité (UserEntity) et le profil métier (CandidatEntity).

* Abstraction : Masquage de la complexité de l'archivage derrière une interface simple de gestion de profil.