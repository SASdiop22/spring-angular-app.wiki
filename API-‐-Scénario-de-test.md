### 1. Cycle de vie de l'Offre (Scénarios 1 & 8)

    Validation du flux métier : Tu testes la création par un employé (Demandeur) qui arrive en statut PENDING, l'invisibilité pour le public à ce stade, puis l'enrichissement par le RH (salaire, télétravail) pour passer en OPEN.

    Sécurité : Vérification que seul le RH peut publier (/publish).

### 2. Candidature et RGPD (Scénario 2)

    Logique de conformité : Ce test simule le cas de Jean, dont le consentement a expiré (plus de 2 ans). Tu valides :

        L'échec de la candidature si non compliant.

        L'appel à l'endpoint /renew-consent.

        Le succès de la candidature après renouvellement.

### 3. Workflow de Recrutement & Onboarding (Scénario 3)

C'est le scénario le plus complexe (le "Happy Path" complet) :

    Évolution : RECEIVED -> INTERVIEW_PENDING -> HIRED.

    Automatismes : Tu vérifies qu'une fois le candidat passé à HIRED, l'offre d'emploi bascule automatiquement en FILLED.

    Mutation de profil : Vérification que le candidat devient bien un employé en base après l'embauche.

### 4. Journal de Recrutement & Notes (Scénario 6)

    Collaboration : Tu testes l'ajout de notes par le RH puis par le Demandeur.

    Confidentialité : Un test crucial vérifie qu'un candidat reçoit une erreur 403 Forbidden s'il tente d'accéder aux notes de sa propre candidature (Spec 4.3).

### 5. Gestion des Rejets (Scénario 7)

    Contrainte métier : Tu valides que le système refuse un passage au statut REJECTED si le champ reason est absent, mais l'accepte s'il est fourni (Spec 4.4).

### 6. Sécurité et Séparation des Pouvoirs (Scénario 4)

    Tests de robustesse : Tu tentes des actions interdites pour vérifier la solidité de tes @PreAuthorize :

        Un employé qui tente de valider une candidature.

        Un candidat qui tente de publier une offre.

        Une RH qui tente d'accéder à la liste d'administration des utilisateurs (réservée à l'Admin).