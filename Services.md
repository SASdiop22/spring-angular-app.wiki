### 1. Gestion du Workflow de Recrutement (ApplicationServiceImpl & NoteService)

Le système orchestre les transitions d'état des candidatures et la traçabilité des échanges :

    Transitions d'États : ApplicationServiceImpl gère le cycle de vie via updateStatus. Il impose des contraintes logistiques (date de RDV obligatoire) pour les statuts d'entretien ou de test technique (Spec 4.2).

    Journal de Bord : ApplicationNoteServiceImpl centralise la création des feedbacks internes. Il utilise le SecurityContext pour identifier automatiquement l'auteur (RH ou Demandeur) et garantir l'intégrité du journal (Spec 4.3).

    Gestion des Rejets : Le service automatise l'envoi d'emails de rejet et impose la saisie d'un motif, assurant la transparence envers le candidat (Spec 4.4).



* Logique Transactionnelle : Utilisation de @Transactional pour garantir l'atomicité des changements d'état complexes.

* Sécurité Contextuelle : Récupération de l'utilisateur courant via SecurityContextHolder pour la traçabilité des notes sans passage d'ID en paramètre API.

* Contraintes Métiers : Méthode privée isStatusRequiringMeeting pour valider l'intégrité des données selon le statut visé.

### 2. Automatisation du Onboarding et Mutation (ApplicationServiceImpl & UserServiceImpl)

Ces services gèrent la transformation critique d'un candidat en employé lors du succès d'un recrutement (Spec 5.2 & 6) :

    Mutation de Profil : Lors du passage au statut HIRED, le service réalise des opérations atomiques : clôture de l'offre (FILLED), archivage du profil candidat, et mise à jour du UserType vers EMPLOYE.

    Lien Hiérarchique : UserServiceImpl (via assignReferent) et la logique de finalisation créent automatiquement la relation entre le recrue et le demandeur de poste original.

    Sécurité des Accès : Mise à jour dynamique des rôles Spring Security (ROLE_EMPLOYE) pour ouvrir les droits internes au nouvel arrivant.



* Opérations Atomiques : Utilisation de saveAndFlush pour forcer la synchronisation en base avant le mapping DTO, assurant que le referentId est bien présent.

* Gestion des Privilèges : Méthodes dédiées (updateRhPrivilege) pour manipuler les flags techniques et les rôles associés de manière cohérente.

### 3. Publication et Services Transverses (JobOfferServiceImpl & CvExtractor)

Cette partie gère l'amont du processus, de la définition du besoin à la réception technique des dossiers :

    Cycle de l'Offre : JobOfferServiceImpl implémente le flux de validation RH. Il utilise la méthode métier de l'entité validateAndPublish pour s'assurer que les données de salaire et de télétravail sont présentes (Spec 2.A).

    Extraction de Données : CvTextExtractorServiceImpl utilise Apache Tika pour transformer les documents (PDF/Docx) en texte brut, préparant ainsi le terrain pour le futur moteur de matching (Spec 3.A).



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