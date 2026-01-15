Controllers REST. Ils constituent la porte d'entrée de votre API et gèrent la sécurité applicative via Spring Security (annotations @PreAuthorize).

| Action | Rôle(s) autorisé(s) | Point d'entrée (URL) | Condition de sécurité spécifique |
| :--- | :--- | :--- | :--- |
| **Enrichir & Publier** | RH / Admin | `PATCH /api/joboffers/{id}/publish` | `@securityService.hasPrivilegedRole()` |
| **Planifier entretien** | RH / Admin | `POST /api/applications/{id}/schedule-interview` | `hasAnyAuthority('ROLE_RH', 'ROLE_ADMIN')` |
| **Voir ses candidatures** | Candidat / Admin | `GET /api/applications/candidate/{candidateId}` | `@securityService.isApplicationOwner(#candidateId)` |
| **Ajouter une note** | RH / Admin / Demandeur | `POST /api/applications/{id}/notes` | `@securityService.isJobOfferOwnerFromApplication` |
| **Promouvoir un RH** | Admin uniquement | `PATCH /api/employes/{id}/rh-privilege` | `hasRole('ROLE_ADMIN')` |
| **Droit à l'oubli** | Candidat / Admin | `DELETE /api/candidates/{id}` | `isOwner(#id)` ou `hasRole('ADMIN')` |
| **Clôturer une offre** | RH / Admin | `PATCH /api/joboffers/{id}/close` | `@securityService.hasPrivilegedRole()` |
| **Assigner un référent** | RH / Admin | `PATCH /api/users/{candidatId}/assign-referent/{id}` | `@securityService.hasPrivilegedRole()` |
| **Renouveler RGPD** | Candidat uniquement | `PATCH /api/candidates/{id}/renew-consent` | `hasRole('CANDIDAT')` et `isOwner(#id)` |
| **Voir tous les users** | Admin uniquement | `GET /api/users` | `hasAuthority('ROLE_ADMIN')` |

### 1. Gestion des Candidatures (ApplicationController)

Ce contrôleur centralise le cycle de vie d'une postulation, de sa création à sa conclusion :

    Soumission de candidature : L'endpoint /apply gère l'acte de postuler. Il ne se contente pas de créer une entrée ; il doit valider la conformité RGPD avant d'autoriser l'enregistrement.

    Suivi du Candidat : Permet aux candidats de consulter l'historique de leurs propres démarches via une sécurisation par ID.

    Workflow Recruteur : Un endpoint de type PATCH (/{id}/status) permet aux RH de faire progresser la candidature dans l'entonnoir de recrutement (tests, entretiens, embauche).


    Interviews : Gestion de la logistique d'entretien : Un endpoint dédié /schedule-interview permet de fixer une date, un lieu et un examinateur, automatisant le passage au statut INTERVIEW_PENDING.




* Sécurité Granulaire : Utilisation massive de @PreAuthorize. On distingue le ROLE_RH pour la gestion globale et une vérification de propriété (@securityService.isApplicationOwner) pour que les candidats ne voient que leurs données.

* Gestion des Erreurs Métier : Le contrôleur capture les IllegalArgumentException (comme un consentement RGPD expiré) pour renvoyer des codes 400 Bad Request avec des en-têtes d'erreur personnalisés (X-Error-Message).

* Intégration du Workflow : Le passage au statut HIRED dans ce contrôleur déclenche, via le service, la mise à jour automatique du statut de l'offre d'emploi liée en FILLED.

### 2. Interaction avec les Offres (JobOfferController)

Ce contrôleur expose les offres d'emploi selon deux niveaux de visibilité :

    Accès Public : Les visiteurs et candidats accèdent uniquement aux offres dont le statut est OPEN. Des fonctions de recherche par mots-clés sont disponibles pour filtrer le catalogue.

    Back-office RH : Les utilisateurs privilégiés disposent d'un accès étendu (/privilege) pour voir les brouillons (DRAFT) et les offres en attente de validation (PENDING).

    Processus d'Enrichissement : L'endpoint /publish matérialise l'étape où le RH injecte les données de salaire et de télétravail pour transformer un besoin interne en offre publique.



* Filtrage par État : Séparation stricte des méthodes de lecture : findAllOpen() pour le public vs findAll() pour les RH, garantissant qu'aucun brouillon ne fuite sur le site public.

* Validation de Publication : L'utilisation de @RequestParam pour le salaire et le télétravail lors de la publication force le respect des règles métier définies dans l'entité.

* Clôture Administrative : Implémentation de la spécification 2.B via un PatchMapping dédié pour fermer une offre (CLOSED) manuellement si nécessaire.

### 3. Administration des Utilisateurs et Profils (Candidat, Employe & UserController)

Ces contrôleurs gèrent l'identité et les extensions de profils (Candidat ou Employé) :

    Maintenance du Consentement : Le CandidatController offre un endpoint spécifique pour renouveler la date de consentement RGPD, prolongeant ainsi la validité du profil pour 2 ans.

    Hiérarchie et Parrainage : Le UserController gère la transition finale du recrutement via l'assignation d'un référent (employé) à un candidat embauché.

    Visibilité Interne : L' EmployeController permet notamment aux administrateurs de lister le personnel RH ou de voir les recrues liées à un manager spécifique.


* Mapping DTO complexe : Les contrôleurs utilisent des mappers (ou méthodes de conversion internes) pour "aplatir" les données, transformant par exemple les relations User + Candidat en un seul CandidatDTO scannable.

* Droit à l'oubli : Implémentation du @DeleteMapping pour les candidats, permettant la suppression complète du profil et du compte utilisateur associé conformément à la réglementation.

* Partage d'Identité via @MapsId : Les contrôleurs exploitent le fait que l'ID de l'employé ou du candidat est identique à celui du User, simplifiant les appels d'API (un seul ID à retenir).

### 4. Journalisation Interne (ApplicationNoteController)

C'est le journal de bord confidentiel du recrutement :

    Consultation Restreinte : Seuls les RH, les Admins et le créateur de l'offre (le futur manager) peuvent lire les notes.

    Évaluation Collaborative : Permet d'ajouter des feedbacks à chaque étape (entretien technique, test, etc.) pour justifier le choix final.


* Audit Automatique : L'auteur de la note n'est pas passé en paramètre dans le JSON, mais récupéré directement depuis le SecurityContextHolder pour garantir l'intégrité de la traçabilité.

* Sécurité Spécifique : Utilisation d'une méthode de sécurité personnalisée @securityService.isJobOfferOwnerFromApplication qui vérifie si l'utilisateur connecté est bien le "demandeur" à l'origine de l'offre liée à cette candidature.

