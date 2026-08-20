# 3. Parcours utilisateurs — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 3.1 Objectif des parcours utilisateurs

Les parcours utilisateurs décrivent les actions réalisées par chaque profil dans CyberShield Local, depuis sa première connexion jusqu’à l’utilisation régulière de la plateforme.

Chaque rôle dispose d’une expérience adaptée à ses responsabilités :

- le dirigeant cherche une vision globale et des priorités claires ;
- le responsable informatique réalise les contrôles et les corrections techniques ;
- le responsable sécurité pilote les risques et le plan d’action ;
- l’employé suit les formations et applique les bonnes pratiques ;
- l’auditeur ou le consultant accompagne l’organisation avec un accès contrôlé.

## 3.2 Principes communs

Tous les parcours doivent respecter les principes suivants :

- interface compréhensible sans expertise cyber avancée ;
- affichage des priorités avant les détails techniques ;
- accès limité aux permissions du rôle ;
- traçabilité des actions sensibles ;
- séparation stricte des données entre organisations ;
- possibilité de reprendre une tâche interrompue ;
- explication claire des limites du diagnostic.

## 3.3 Parcours du dirigeant de TPE/PME

### Objectif du rôle

Le dirigeant souhaite comprendre le niveau de sécurité de son organisation, connaître les risques les plus importants et décider des actions à financer ou à confier à un prestataire.

### Parcours principal

1. Le dirigeant crée son organisation.
2. Il renseigne le secteur d’activité, la taille et les coordonnées.
3. Il invite le responsable informatique ou le responsable sécurité.
4. Il répond, seul ou avec son équipe, au questionnaire de maturité.
5. Il ajoute le domaine de l’organisation.
6. Il valide le périmètre du diagnostic technique.
7. Il consulte le score global et le niveau de maturité.
8. Il examine les trois à cinq risques prioritaires.
9. Il consulte le plan d’action recommandé.
10. Il affecte certaines actions à un responsable.
11. Il reçoit un rapport exécutif PDF.
12. Il consulte périodiquement l’évolution du score.

### Informations affichées en priorité

- score global ;
- niveau de maturité ;
- risques critiques ;
- actions urgentes ;
- effort estimé ;
- évolution depuis le dernier diagnostic ;
- besoin éventuel d’un expert externe.

### Actions autorisées

- modifier les informations de l’organisation ;
- inviter des membres ;
- consulter les résultats ;
- approuver ou prioriser une action ;
- affecter une tâche ;
- exporter un rapport ;
- demander l’aide d’un consultant.

Le dirigeant ne doit pas être confronté par défaut aux détails DNS, aux preuves techniques ou aux journaux complexes. Ceux-ci doivent être accessibles dans une vue secondaire.

### Résultat attendu

Le dirigeant doit pouvoir répondre rapidement à trois questions :

1. Quels sont mes principaux risques ?
2. Que dois-je corriger en premier ?
3. De quelles ressources ou compétences ai-je besoin ?

## 3.4 Parcours du responsable informatique

### Objectif du rôle

Le responsable informatique configure les actifs autorisés, lance les diagnostics techniques, analyse les résultats et réalise ou vérifie les corrections.

### Parcours principal

1. Il accepte son invitation.
2. Il active l’authentification multifacteur.
3. Il vérifie les domaines et actifs associés à l’organisation.
4. Il confirme le périmètre des contrôles autorisés.
5. Il lance un diagnostic technique passif.
6. Il consulte les résultats détaillés.
7. Il analyse les preuves techniques et les faux positifs éventuels.
8. Il transforme les risques en tâches correctives.
9. Il affecte les actions aux personnes concernées.
10. Il réalise les corrections dans les services concernés.
11. Il relance une vérification.
12. Il ajoute un commentaire ou une preuve de correction.
13. Il clôture les risques validés.

### Informations affichées en priorité

- domaines et actifs analysés ;
- statut de chaque contrôle ;
- détails SPF, DKIM, DMARC, TLS et HTTPS ;
- en-têtes de sécurité ;
- date de dernière analyse ;
- erreurs et résultats nécessitant une vérification ;
- actions techniques ouvertes.

### Actions autorisées

- ajouter ou retirer un domaine autorisé ;
- lancer une analyse ;
- consulter les résultats techniques ;
- créer, modifier et commenter une action ;
- joindre une preuve ;
- demander une nouvelle vérification ;
- exporter un rapport technique.

### Résultat attendu

Le responsable informatique doit savoir précisément :

- quel contrôle a échoué ;
- pourquoi il est important ;
- quelle configuration doit être vérifiée ;
- comment confirmer la correction.

## 3.5 Parcours du responsable sécurité

### Objectif du rôle

Le responsable sécurité pilote la posture globale de l’organisation, priorise les risques, coordonne les responsables et suit la réduction du niveau d’exposition.

### Parcours principal

1. Il consulte le tableau de bord de sécurité.
2. Il examine le résultat du questionnaire de maturité.
3. Il compare les résultats techniques et organisationnels.
4. Il valide ou ajuste la criticité des risques.
5. Il définit les priorités du plan d’action.
6. Il affecte les actions aux responsables concernés.
7. Il suit les échéances et les blocages.
8. Il vérifie les preuves de correction.
9. Il demande une nouvelle analyse si nécessaire.
10. Il présente l’évolution au dirigeant.
11. Il génère un rapport de suivi.

### Informations affichées en priorité

- risques par catégorie ;
- risques critiques et élevés ;
- actions en retard ;
- taux de correction ;
- score par domaine ;
- évolution du score ;
- niveau de sensibilisation des employés ;
- risques acceptés par l’organisation.

### Actions autorisées

- consulter tous les résultats de l’organisation ;
- modifier la priorité d’un risque ;
- accepter temporairement un risque ;
- créer et affecter des actions ;
- valider la clôture d’un risque ;
- programmer des analyses ;
- gérer les parcours de sensibilisation ;
- produire des rapports exécutifs et techniques.

### Résultat attendu

Le responsable sécurité doit pouvoir démontrer que l’organisation progresse, que les risques sont pris en charge et que les décisions sont documentées.

## 3.6 Parcours de l’employé

### Objectif du rôle

L’employé utilise CyberShield Local pour suivre les formations, répondre aux quiz et réaliser les actions qui lui sont attribuées.

### Parcours principal

1. Il reçoit une invitation ou une notification.
2. Il crée son compte et active le MFA si nécessaire.
3. Il consulte son tableau de bord personnel.
4. Il découvre les formations obligatoires ou recommandées.
5. Il suit un module court.
6. Il répond au quiz.
7. Il consulte son résultat et les explications.
8. Il recommence le module si le score minimal n’est pas atteint.
9. Il consulte les actions qui lui sont attribuées.
10. Il indique qu’une action est terminée ou signale un blocage.

### Informations affichées en priorité

- formations à réaliser ;
- échéances ;
- score ou progression personnelle ;
- actions attribuées ;
- consignes de sécurité ;
- bouton de signalement d’un incident.

### Actions autorisées

- consulter les contenus autorisés ;
- répondre aux quiz ;
- consulter ses propres résultats ;
- mettre à jour le statut d’une action attribuée ;
- ajouter un commentaire ;
- signaler un problème au responsable.

L’employé ne doit pas avoir accès au score global de l’organisation, aux résultats individuels de ses collègues ou aux informations techniques sensibles, sauf autorisation explicite.

### Résultat attendu

L’employé doit comprendre les comportements attendus et savoir comment signaler une situation suspecte sans crainte de représailles.

## 3.7 Parcours de l’auditeur ou du consultant

### Objectif du rôle

L’auditeur ou le consultant accompagne l’organisation dans l’interprétation des résultats, la définition des actions et la mise en œuvre des améliorations.

### Parcours principal

1. L’organisation lui envoie une invitation contrôlée.
2. Il accepte les conditions d’accès et la durée de la mission.
3. Il active une authentification forte.
4. Il consulte les résultats autorisés.
5. Il analyse les risques et les recommandations.
6. Il ajoute des commentaires professionnels.
7. Il propose des actions complémentaires.
8. Il suit les corrections avec l’équipe interne.
9. Il exporte un rapport autorisé.
10. Son accès est automatiquement retiré à la fin de la mission.

### Informations accessibles

Selon le niveau d’autorisation :

- questionnaire de maturité ;
- résultats techniques ;
- risques ;
- plan d’action ;
- historique des analyses ;
- rapports ;
- commentaires et preuves.

### Restrictions

- accès limité à l’organisation concernée ;
- date d’expiration obligatoire ;
- impossibilité de modifier les paramètres de facturation ;
- impossibilité d’ajouter des membres sans autorisation ;
- export soumis à une permission ;
- journalisation de toutes les consultations et exportations.

### Résultat attendu

Le consultant doit pouvoir produire un accompagnement contextualisé sans obtenir plus de données que nécessaire.

## 3.8 Parcours transversal d’un diagnostic

Le parcours suivant est commun à plusieurs profils :

```text
Création de l’organisation
        ↓
Invitation des membres
        ↓
Questionnaire de maturité
        ↓
Vérification du domaine
        ↓
Diagnostic technique passif
        ↓
Calcul du score
        ↓
Création des risques
        ↓
Génération des recommandations
        ↓
Création du plan d’action
        ↓
Affectation des tâches
        ↓
Correction
        ↓
Nouvelle vérification
        ↓
Mise à jour du score et du rapport
```

## 3.9 Parcours de traitement d’un risque

Lorsqu’un risque est détecté :

1. Le système crée un risque avec sa source et sa preuve.
2. Le moteur détermine sa gravité et sa priorité.
3. Une recommandation adaptée est proposée.
4. Le responsable sécurité valide ou ajuste la priorité.
5. Une tâche est créée dans le plan d’action.
6. La tâche est affectée à un responsable.
7. Le responsable réalise la correction.
8. Une preuve ou un commentaire est ajouté.
9. Le responsable demande une revérification.
10. Le système confirme, maintient ou rouvre le risque.
11. Le score et les rapports sont actualisés.

## 3.10 Gestion des états et erreurs

La plateforme doit prévoir les cas suivants :

- invitation expirée ;
- utilisateur désactivé ;
- domaine non vérifié ;
- analyse interrompue ;
- résultat inconclusif ;
- faux positif ;
- service temporairement indisponible ;
- correction non confirmée ;
- accès consultant expiré ;
- export non autorisé.

Chaque erreur doit être expliquée en langage clair et proposer une action corrective. Un message technique brut ne doit pas être affiché seul à un dirigeant ou à un employé.

## 3.11 Notifications par profil

| Événement | Dirigeant | Responsable informatique | Responsable sécurité | Employé | Auditeur |
|---|---:|---:|---:|---:|---:|
| Fin d’un diagnostic | Oui | Oui | Oui | Non | Oui |
| Risque critique | Oui | Oui | Oui | Non | Selon permission |
| Action attribuée | Selon rôle | Oui | Oui | Oui | Selon permission |
| Échéance proche | Oui | Oui | Oui | Oui | Non |
| Formation disponible | Optionnel | Optionnel | Oui | Oui | Non |
| Rapport disponible | Oui | Oui | Oui | Non | Oui |
| Accès bientôt expiré | Non | Non | Oui | Non | Oui |

## 3.12 Critères de réussite des parcours

Les parcours seront considérés comme réussis si :

- un dirigeant comprend son score et ses priorités sans assistance technique ;
- un responsable informatique peut identifier et revérifier une configuration incorrecte ;
- un responsable sécurité peut suivre les risques et les échéances ;
- un employé peut terminer une formation et signaler un incident ;
- un consultant peut accompagner l’organisation avec un accès limité et temporaire ;
- chaque action sensible est traçable ;
- aucun rôle ne peut accéder à des données non autorisées.

## 3.13 Parcours MVP recommandé

Pour la première version, les parcours peuvent être limités à :

### Dirigeant

Création de l’organisation, questionnaire, consultation du score, lecture des risques et export du rapport.

### Responsable informatique

Ajout du domaine, lancement du diagnostic passif, consultation des résultats et suivi des corrections.

### Responsable sécurité

Consultation des risques, priorisation des actions et suivi de l’évolution du score.

### Employé

Invitation, formation courte, quiz et consultation des actions attribuées.

### Auditeur ou consultant

Invitation temporaire, consultation des résultats autorisés, commentaires et export contrôlé.
