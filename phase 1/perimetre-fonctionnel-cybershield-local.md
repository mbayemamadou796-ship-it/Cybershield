# 2. Périmètre fonctionnel — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 2.1 Objectif du périmètre fonctionnel

CyberShield Local est une plateforme SaaS destinée aux petites organisations. Elle permet de réaliser une première évaluation de leur posture de cybersécurité, de prioriser les risques, de suivre les corrections et de sensibiliser les utilisateurs.

Le périmètre couvre les fonctions suivantes :

- gestion des organisations ;
- gestion des utilisateurs et des rôles ;
- questionnaire de maturité ;
- diagnostic technique passif ;
- moteur de scoring ;
- gestion des risques ;
- recommandations ;
- plan d’action ;
- suivi des corrections ;
- sensibilisation ;
- rapports ;
- notifications ;
- historique et audit.

La plateforme ne constitue pas un outil de pentest, un SOC, un antivirus, un EDR ou un service de réponse à incident. Les analyses techniques sont limitées aux actifs autorisés par l’organisation.

## 2.2 Gestion des organisations

### Objectif

Permettre à une personne de créer et de gérer l’espace de son entreprise, association ou structure.

### Fonctionnalités

- création d’une organisation ;
- modification du nom, du secteur, de la taille et des coordonnées ;
- ajout d’un ou plusieurs domaines autorisés ;
- définition du niveau de maturité initial ;
- configuration des préférences de langue et de notification ;
- invitation de membres ;
- archivage ou désactivation de l’organisation ;
- consultation des informations d’abonnement ou de la formule utilisée.

### Règles principales

- Une organisation possède un identifiant unique.
- Toutes les données métier sont rattachées à une organisation.
- Un utilisateur ne peut accéder qu’aux organisations auxquelles il appartient.
- Un domaine doit être vérifié avant tout diagnostic technique.
- Une organisation désactivée ne peut plus lancer d’analyse.

## 2.3 Gestion des utilisateurs et des rôles

### Rôles prévus

| Rôle | Principales permissions |
|---|---|
| Propriétaire | Gère l’organisation, les membres, les paramètres et les accès |
| Administrateur | Configure les diagnostics, les questionnaires et les actions |
| Responsable sécurité | Consulte les résultats et suit les corrections |
| Collaborateur | Accède aux formations et aux actions qui lui sont attribuées |
| Auditeur | Consulte les rapports et les résultats autorisés, sans modifier les données |

### Fonctionnalités

- inscription et connexion ;
- invitation par email ;
- acceptation ou révocation d’une invitation ;
- attribution et modification d’un rôle ;
- activation de l’authentification multifacteur pour les rôles sensibles ;
- réinitialisation du mot de passe ;
- gestion des sessions actives ;
- désactivation d’un utilisateur ;
- consultation de la dernière activité.

### Exigences de sécurité

- contrôle d’accès fondé sur les rôles ;
- isolation stricte entre organisations ;
- expiration des invitations ;
- journalisation des changements de permissions ;
- impossibilité pour un collaborateur de consulter les données d’une autre organisation.

## 2.4 Questionnaire de maturité

### Objectif

Évaluer les pratiques organisationnelles et techniques qui ne peuvent pas être détectées uniquement par un scan externe.

### Domaines couverts

- gouvernance et responsabilités ;
- gestion des comptes et des accès ;
- mots de passe et authentification multifacteur ;
- postes de travail et mises à jour ;
- sauvegardes et restauration ;
- protection des données ;
- sécurité des emails ;
- fournisseurs et services cloud ;
- sensibilisation des employés ;
- gestion des incidents.

### Fonctionnalités

- questionnaire composé de questions à choix contrôlés ;
- réponses : oui, non, partiellement, inconnu ou non applicable ;
- affichage d’une explication pour chaque question ;
- sauvegarde automatique de la progression ;
- possibilité de reprendre un questionnaire interrompu ;
- validation et soumission du questionnaire ;
- versionnement des questionnaires ;
- possibilité de relancer une évaluation.

### Règles de scoring

Une réponse « inconnu » ne doit pas être considérée comme une conformité. Elle doit générer une action de vérification ou être traitée comme un risque selon la criticité du domaine concerné.

## 2.5 Diagnostic technique passif

### Objectif

Détecter des erreurs de configuration visibles depuis l’extérieur, sans perturber les systèmes analysés.

### Contrôles du MVP

- résolution DNS ;
- présence et configuration de SPF ;
- présence de DMARC ;
- détection de DKIM lorsque cela est possible ;
- validité et expiration du certificat TLS ;
- redirection HTTP vers HTTPS ;
- présence de certains en-têtes de sécurité ;
- accessibilité du domaine ;
- détection de sous-domaines publiquement visibles selon une méthode autorisée.

### Fonctionnement

1. L’administrateur ajoute un domaine.
2. La plateforme demande une preuve de contrôle du domaine.
3. L’utilisateur accepte les conditions du diagnostic.
4. Une tâche d’analyse est créée.
5. Un worker exécute les contrôles passifs.
6. Les résultats sont enregistrés avec leur date et leur source.
7. Le moteur de scoring met à jour le score et les risques.
8. L’utilisateur reçoit un rapport et des recommandations.

### Limites et sécurité

- Aucun scan actif non autorisé.
- Aucun test d’exploitation.
- Aucun contournement d’authentification.
- Limitation du nombre de requêtes.
- Respect du périmètre validé par l’organisation.
- Conservation des preuves techniques strictement nécessaire.
- Affichage d’un avertissement précisant que le diagnostic ne remplace pas un audit.

## 2.6 Moteur de scoring

### Objectif

Transformer les réponses du questionnaire et les résultats techniques en un indicateur lisible et comparable dans le temps.

### Domaines proposés

| Domaine | Pondération indicative |
|---|---:|
| Identités et accès | 25 % |
| Sauvegardes et protection des données | 25 % |
| Infrastructure et services exposés | 20 % |
| Postes et mises à jour | 15 % |
| Sensibilisation | 10 % |
| Gestion des incidents | 5 % |

### Niveaux

| Score | Niveau | Signification |
|---:|---|---|
| 0–29 | Critique | Mesures fondamentales absentes ou risques majeurs |
| 30–49 | Fragile | Protections incomplètes et actions urgentes nécessaires |
| 50–69 | Intermédiaire | Mesures présentes mais encore irrégulières |
| 70–84 | Bon | Niveau satisfaisant avec des améliorations possibles |
| 85–100 | Avancé | Posture structurée nécessitant un suivi régulier |

### Principes

- Les risques critiques doivent avoir plus d’impact que les problèmes cosmétiques.
- Une organisation ne doit pas atteindre un score élevé uniquement grâce à de bonnes configurations techniques.
- Chaque score doit être expliqué par les éléments qui l’ont influencé.
- Le score doit être historisé.
- Le score ne constitue ni une certification ni une garantie de sécurité.

## 2.7 Gestion des risques

### Objectif

Centraliser les risques identifiés par le questionnaire, le diagnostic technique ou une saisie manuelle.

### Informations d’un risque

- titre ;
- description ;
- origine ;
- catégorie ;
- gravité ;
- probabilité ;
- impact ;
- niveau de priorité ;
- actif ou domaine concerné ;
- responsable ;
- date de détection ;
- statut ;
- preuve ou résultat associé ;
- recommandations liées.

### Statuts possibles

- nouveau ;
- confirmé ;
- accepté ;
- en traitement ;
- corrigé ;
- à revérifier ;
- clôturé ;
- faux positif.

### Priorisation

La priorité peut être calculée à partir de la gravité, de la probabilité, de l’impact et de l’effort de correction. Un problème critique facilement corrigeable doit apparaître en premier dans le tableau de bord.

## 2.8 Recommandations

### Objectif

Fournir une réponse concrète à chaque risque détecté.

### Contenu d’une recommandation

- problème concerné ;
- explication en langage simple ;
- risque associé ;
- étapes de correction ;
- niveau technique requis ;
- difficulté estimée ;
- temps estimé ;
- priorité ;
- documentation utile ;
- méthode de vérification après correction.

### Exemple

**Risque : politique DMARC absente**

- Priorité : élevée.
- Explication : des emails frauduleux peuvent plus facilement imiter le domaine de l’organisation.
- Action : configurer progressivement une politique DMARC adaptée au fournisseur de messagerie.
- Vérification : relancer l’analyse DNS après modification.

Les recommandations doivent être validées par un responsable cyber ou un administrateur avant toute mise en œuvre automatique.

## 2.9 Plan d’action

### Objectif

Transformer les recommandations en tâches planifiées et suivies.

### Fonctionnalités

- création automatique d’une tâche à partir d’un risque ;
- création manuelle d’une tâche ;
- affectation à un utilisateur ;
- définition d’une échéance ;
- estimation de l’effort ;
- ajout de commentaires et de pièces justificatives ;
- définition d’une priorité ;
- filtrage par responsable, statut ou gravité ;
- vue liste et vue Kanban ;
- clôture avec validation.

### Statuts

- à faire ;
- en cours ;
- bloqué ;
- terminé ;
- à revérifier ;
- annulé.

## 2.10 Suivi des corrections

### Objectif

Vérifier qu’une action a réellement amélioré la sécurité au lieu de simplement la marquer comme terminée.

### Fonctionnement

- l’utilisateur indique qu’une correction est terminée ;
- il peut fournir un commentaire ou une preuve ;
- la plateforme relance le contrôle technique concerné lorsque cela est possible ;
- le résultat est comparé à la valeur précédente ;
- le risque est clôturé, maintenu ou rouvert ;
- le score est recalculé.

### Exemple

Après l’ajout d’un enregistrement DMARC :

1. la tâche passe à « à revérifier » ;
2. le worker contrôle à nouveau le DNS ;
3. la configuration est confirmée ;
4. le risque est clôturé ;
5. le score de l’organisation est mis à jour.

## 2.11 Sensibilisation

### Objectif

Développer les comportements de sécurité des employés par des contenus courts et pratiques.

### Fonctionnalités

- catalogue de modules ;
- parcours par niveau ;
- quiz ;
- score individuel et score global anonymisé ;
- badges ou attestations internes ;
- suivi du taux de complétion ;
- rappels de formation ;
- contenus sur le phishing, les mots de passe, le MFA, les sauvegardes et les incidents.

Les simulations de phishing sont exclues du MVP. Si elles sont ajoutées plus tard, elles devront être activées avec le consentement explicite de l’organisation, une finalité pédagogique claire et des règles de protection des données.

## 2.12 Rapports

### Rapport exécutif

Destiné au dirigeant :

- score global ;
- niveau de maturité ;
- trois à cinq risques prioritaires ;
- évolution depuis le dernier diagnostic ;
- plan d’action recommandé ;
- effort estimé ;
- limites du diagnostic.

### Rapport technique

Destiné au responsable informatique ou au prestataire :

- résultats détaillés ;
- domaines et actifs analysés ;
- preuves techniques ;
- dates des contrôles ;
- recommandations ;
- risques ouverts et clôturés ;
- historique des changements.

### Formats

- consultation dans le tableau de bord ;
- export PDF ;
- export CSV des risques et des actions ;
- partage contrôlé avec un auditeur ou un prestataire.

## 2.13 Notifications

### Événements déclencheurs

- invitation d’un utilisateur ;
- fin d’une analyse ;
- apparition d’un risque critique ;
- échéance proche ;
- certificat bientôt expiré ;
- correction à revérifier ;
- baisse significative du score ;
- nouvelle formation disponible.

### Canaux

- notifications dans l’application ;
- email ;
- notifications périodiques regroupées.

Les notifications doivent être configurables pour éviter la surcharge d’alertes.

## 2.14 Historique et audit

### Objectif

Garantir la traçabilité des actions réalisées dans la plateforme.

### Événements à journaliser

- connexion et déconnexion ;
- création ou suppression d’une organisation ;
- ajout ou retrait d’un membre ;
- changement de rôle ;
- lancement d’une analyse ;
- modification d’une réponse ;
- création ou clôture d’un risque ;
- changement du plan d’action ;
- export d’un rapport ;
- modification des paramètres de sécurité.

### Données du journal

- utilisateur ;
- organisation ;
- action ;
- date et heure ;
- adresse IP ou contexte technique selon le besoin ;
- ressource concernée ;
- résultat de l’action.

Les journaux doivent être protégés contre la modification par les utilisateurs ordinaires et conservés pendant une durée définie par la politique de l’application.

## 2.15 Priorisation fonctionnelle

### MVP — première version

- gestion des organisations ;
- utilisateurs et rôles de base ;
- questionnaire de maturité ;
- diagnostic HTTPS, TLS, SPF et DMARC ;
- moteur de scoring initial ;
- risques et recommandations ;
- plan d’action simple ;
- rapport PDF ;
- historique des analyses ;
- journal d’audit minimal.

### Version 2

- MFA obligatoire pour les administrateurs ;
- suivi détaillé des corrections ;
- notifications ;
- invitations avancées ;
- formations et quiz ;
- rapports exécutifs et techniques séparés ;
- analyses planifiées.

### Version 3

- intégrations Google Workspace et Microsoft 365 ;
- intégrations OVH, Vercel, Supabase et GitHub ;
- espace prestataire ;
- recommandations adaptées au secteur ;
- gestion de plusieurs sites ou domaines ;
- contrôles supplémentaires réalisés avec autorisation explicite.

## 2.16 Limites fonctionnelles

CyberShield Local ne doit pas, dans son périmètre initial :

- réaliser de pentest automatique ;
- exploiter une vulnérabilité ;
- surveiller en continu les postes de travail ;
- remplacer un antivirus, un EDR ou un SOC ;
- garantir l’absence de compromission ;
- fournir un avis juridique définitif ;
- lancer une action corrective automatiquement sans validation humaine.

Ces limites protègent les utilisateurs, réduisent les risques d’usage abusif et permettent de maintenir un produit MVP réaliste.
