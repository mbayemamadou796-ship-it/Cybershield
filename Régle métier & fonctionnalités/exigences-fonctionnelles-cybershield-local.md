# Exigences fonctionnelles — CyberShield Local

> **Version :** 1.0  
> **Date :** 14 août 2026  
> **Statut :** Spécification fonctionnelle de référence  
> **Dépendances :** Vision, Périmètre fonctionnel, Parcours utilisateurs, Fonctionnement du diagnostic, Diagnostic technique, Gestion des risques, Scoring, MVP et Règles métier.

---

## 1. Objectif

Ce document transforme les règles métier de CyberShield Local en exigences fonctionnelles directement exploitables pour la conception.

Chaque exigence précise :
- l'acteur concerné ;
- la fonctionnalité attendue ;
- les conditions ;
- le comportement du système ;
- les erreurs ou cas particuliers ;
- le critère d'acceptation.

Les exigences sont regroupées par domaine fonctionnel.

---

# 2. Gestion de l'organisation

## EF-ORG-001 — Création d'une organisation

**Acteur :** Propriétaire / Administrateur

Le système doit permettre à un utilisateur de créer une organisation.

### Données minimales
- nom ;
- secteur d'activité ;
- nombre d'employés ;
- pays ;
- langue ;
- niveau technique ;
- domaine principal, s'il est déjà connu.

### Comportement
À la validation :
1. créer l'organisation ;
2. créer l'association entre l'utilisateur et l'organisation ;
3. attribuer le rôle Propriétaire / Administrateur ;
4. journaliser la création ;
5. rediriger l'utilisateur vers l'espace de configuration.

### Critères d'acceptation
- une organisation valide peut être créée ;
- l'utilisateur créateur devient administrateur ;
- aucune donnée d'une autre organisation n'est accessible ;
- la création est journalisée.

---

## EF-ORG-002 — Consultation des informations

Un administrateur doit pouvoir consulter et modifier les informations générales de son organisation.

### Critères d'acceptation
- les modifications sont enregistrées ;
- l'utilisateur doit disposer du rôle requis ;
- la modification est journalisée.

---

## EF-ORG-003 — Suspension d'une organisation

Le système doit permettre de suspendre une organisation selon les droits d'administration prévus.

Une organisation suspendue :
- reste consultable selon la politique de conservation ;
- ne peut pas lancer de nouveau diagnostic ;
- ne peut pas exécuter de nouvelles opérations sensibles.

---

# 3. Gestion des utilisateurs et rôles

## EF-USR-001 — Invitation d'un utilisateur

**Acteur :** Administrateur

L'administrateur doit pouvoir inviter un utilisateur dans son organisation.

### Données
- adresse email ;
- rôle ;
- organisation.

### Comportement
Le système crée une invitation temporaire et envoie le lien d'inscription.

### Critères d'acceptation
- l'invitation est liée à une organisation ;
- elle possède une durée de validité ;
- elle ne peut être utilisée que conformément à son destinataire ;
- l'opération est journalisée.

---

## EF-USR-002 — Gestion des rôles

Le système doit gérer les trois profils MVP :

| Rôle | Fonctions principales |
|---|---|
| Propriétaire / Administrateur | Organisation, utilisateurs, domaines, diagnostics, risques, actions, rapports, journaux |
| Responsable sécurité / informatique | Diagnostics, risques, actions, résultats, rapports |
| Collaborateur | Actions attribuées, sensibilisation, quiz |

Le contrôle des permissions doit être effectué côté serveur.

---

## EF-USR-003 — Désactivation d'un utilisateur

Un administrateur doit pouvoir désactiver l'accès d'un membre.

Après désactivation :
- les nouvelles connexions doivent être refusées ;
- les sessions actives doivent pouvoir être révoquées ;
- l'historique des actions précédentes doit être conservé.

---

# 4. Authentification et MFA

## EF-AUTH-001 — Authentification

Le système doit permettre à un utilisateur de s'authentifier de manière sécurisée.

Il doit associer la session :
- à l'utilisateur ;
- à l'organisation ;
- aux permissions correspondantes.

---

## EF-AUTH-002 — MFA administrateur

Le MFA est obligatoire pour les comptes administrateurs dans le MVP.

### Critères d'acceptation
- un administrateur sans MFA configuré ne peut pas accéder aux fonctions sensibles ;
- la configuration MFA est enregistrée ;
- une session MFA valide est nécessaire selon la politique d'authentification.

---

## EF-AUTH-003 — Révocation de session

Le système doit permettre de révoquer une session.

Une session révoquée ne doit plus être utilisable.

---

# 5. Gestion du domaine

## EF-DOM-001 — Ajout du domaine principal

Le MVP doit permettre d'associer un domaine principal à une organisation.

Une organisation ne peut avoir qu'un domaine principal dans le MVP.

---

## EF-DOM-002 — Vérification du domaine

Le système doit permettre de vérifier que l'organisation est autorisée à analyser le domaine.

Les mécanismes peuvent inclure :
- TXT DNS ;
- fichier de vérification ;
- email administratif ;
- autre mécanisme explicitement validé dans la conception.

### Critères d'acceptation
Un domaine doit être marqué comme vérifié avant qu'un diagnostic technique puisse être lancé.

---

## EF-DOM-003 — État du domaine

Le système doit afficher au minimum :
- non configuré ;
- en attente de vérification ;
- vérifié ;
- erreur de vérification ;
- retiré.

---

## EF-DOM-004 — Retrait du domaine

Un administrateur doit pouvoir retirer le domaine.

Le retrait :
- bloque les nouveaux diagnostics ;
- conserve l'historique selon la politique de conservation ;
- est journalisé.

---

# 6. Questionnaire de maturité

## EF-ASM-001 — Création d'une campagne de diagnostic

Le système doit permettre de démarrer un questionnaire associé à une organisation.

Le questionnaire doit utiliser une version déterminée du référentiel.

---

## EF-ASM-002 — Présentation des questions

Les questions doivent être regroupées dans les sept domaines officiels :

1. Gouvernance et actifs — 10 %
2. Identités et accès — 20 %
3. Postes et mises à jour — 15 %
4. Sauvegardes et continuité — 20 %
5. Données et services cloud — 15 %
6. Sécurité email et exposition web — 10 %
7. Sensibilisation et incidents — 10 %

Le système doit afficher la progression de l'utilisateur.

---

## EF-ASM-003 — Réponses

Pour chaque question, le système doit proposer :
- Oui ;
- Non ;
- Partiellement ;
- Je ne sais pas ;
- Non applicable.

---

## EF-ASM-004 — Gestion de « Je ne sais pas »

Le système doit distinguer explicitement « Je ne sais pas » d'une réponse conforme.

Une telle réponse :
- ne doit pas être considérée comme positive ;
- peut générer une recommandation de vérification ;
- doit contribuer à l'indicateur d'incertitude.

---

## EF-ASM-005 — Gestion de « Non applicable »

Le système doit permettre de déclarer une question non applicable.

Pour les questions définies comme critiques, une justification peut être demandée.

Une question non applicable est exclue du calcul correspondant.

---

## EF-ASM-006 — Reprise d'un questionnaire

Un utilisateur autorisé doit pouvoir reprendre un questionnaire commencé.

Le système doit conserver les réponses déjà enregistrées.

---

## EF-ASM-007 — Finalisation

À la finalisation :
1. vérifier que les questions obligatoires ont été traitées ;
2. calculer l'état de complétude ;
3. enregistrer la version du référentiel ;
4. rendre les réponses disponibles pour le moteur de scoring.

Si le questionnaire est incomplet, le résultat doit être explicitement marqué comme provisoire.

---

# 7. Preuves et niveau de confiance

## EF-CONF-001 — Association d'une preuve

Le système doit pouvoir associer une preuve à certaines réponses.

La preuve peut être :
- une description ;
- un document ;
- une capture ;
- une information de configuration.

La collecte doit rester limitée aux informations nécessaires.

---

## EF-CONF-002 — Niveau de confiance

Le système doit pouvoir attribuer un niveau de confiance à une information :
- élevé ;
- moyen ;
- faible.

Le niveau de confiance doit être distinct du score.

---

## EF-CONF-003 — Contradiction déclaration / contrôle

Lorsque les contrôles techniques produisent un résultat incompatible avec une déclaration utilisateur, le système doit signaler la réponse comme « à vérifier ».

Il ne doit pas supprimer automatiquement la réponse déclarative.

---

# 8. Diagnostic technique

## EF-SCAN-001 — Lancement d'une analyse

**Acteurs :** Administrateur, Responsable sécurité / informatique

Le système doit permettre de lancer une analyse lorsque :
- l'organisation est active ;
- le domaine est vérifié ;
- l'utilisateur possède le rôle requis ;
- aucun diagnostic incompatible n'est en cours.

---

## EF-SCAN-002 — Création d'une tâche d'analyse

Lors du lancement, le système doit créer une tâche contenant :
- organisation ;
- domaine ;
- utilisateur initiateur ;
- date/heure ;
- version des règles ;
- statut.

---

## EF-SCAN-003 — Contrôles du MVP

Le moteur doit pouvoir contrôler :
- résolution DNS ;
- SPF ;
- DMARC ;
- DKIM lorsqu'un sélecteur est connu ou fourni ;
- TLS ;
- HTTPS ;
- HSTS ;
- certains en-têtes HTTP ;
- DNSSEC.

---

## EF-SCAN-004 — Résultat d'un contrôle

Chaque contrôle doit pouvoir retourner au minimum :
- conforme ;
- non conforme ;
- inconnu ;
- non applicable ;
- erreur temporaire ;
- analyse incomplète.

Un résultat inconnu ne doit pas être transformé automatiquement en non-conformité.

---

## EF-SCAN-005 — Limitation des contrôles

Le moteur MVP ne doit pas :
- exploiter de vulnérabilité ;
- tenter des identifiants ;
- contourner une authentification ;
- effectuer un scan de ports ;
- crawler agressivement ;
- lancer un test intrusif ;
- analyser un domaine non vérifié.

---

## EF-SCAN-006 — Exécution asynchrone

Les analyses longues doivent être exécutées en arrière-plan.

L'interface doit afficher :
- en attente ;
- en cours ;
- terminé ;
- échec ;
- annulé.

---

## EF-SCAN-007 — Échec partiel

L'échec d'un contrôle individuel ne doit pas supprimer les résultats obtenus par les autres contrôles.

Le rapport doit signaler les contrôles non terminés.

---

# 9. Moteur de scoring

## EF-SCORE-001 — Calcul du score

Le système doit calculer :
- un score par question ;
- un score par domaine ;
- un score global.

Le score global est compris entre 0 et 100.

---

## EF-SCORE-002 — Pondération des domaines

Les pondérations sont :

| Domaine | Poids |
|---|---:|
| Gouvernance et actifs | 10 % |
| Identités et accès | 20 % |
| Postes et mises à jour | 15 % |
| Sauvegardes et continuité | 20 % |
| Données et services cloud | 15 % |
| Sécurité email et exposition web | 10 % |
| Sensibilisation et incidents | 10 % |

Total : **100 %**.

---

## EF-SCORE-003 — Questions non applicables

Les questions non applicables sont exclues du calcul du dénominateur concerné.

Le système doit empêcher qu'une utilisation abusive de « Non applicable » augmente artificiellement le score.

---

## EF-SCORE-004 — Score provisoire

Un score calculé à partir d'un diagnostic incomplet doit être marqué « provisoire ».

---

## EF-SCORE-005 — Niveaux de maturité

Le système doit afficher :

| Score | Niveau |
|---|---|
| 0–29 | Critique |
| 30–49 | Fragile |
| 50–69 | Intermédiaire |
| 70–84 | Bon |
| 85–100 | Avancé |

---

## EF-SCORE-006 — Risque critique

La présence d'un risque critique doit produire un avertissement visible.

Le système ne doit pas modifier silencieusement le score pour masquer ce risque.

---

## EF-SCORE-007 — Version du scoring

Chaque score doit être associé à la version du modèle utilisé.

Une modification future du scoring ne doit pas modifier silencieusement les scores historiques.

---

# 10. Gestion des risques

## EF-RISK-001 — Création d'un risque

Le système doit pouvoir créer un risque à partir :
- d'une réponse ;
- d'un résultat technique ;
- de plusieurs signaux corrélés ;
- d'une information déclarative.

---

## EF-RISK-002 — Informations d'un risque

Un risque doit contenir au minimum :
- titre ;
- description ;
- source ;
- gravité ;
- impact ;
- probabilité ;
- priorité ;
- date de détection ;
- statut ;
- recommandation associée.

---

## EF-RISK-003 — Statuts

Les statuts du MVP sont :
- ouvert ;
- en traitement ;
- corrigé ;
- à revérifier ;
- accepté avec mesure compensatoire.

---

## EF-RISK-004 — Risque critique

Un risque critique doit être mis en évidence dans le tableau de bord et les rapports.

---

## EF-RISK-005 — Acceptation du risque

L'acceptation doit :
- nécessiter une action explicite ;
- être journalisée ;
- pouvoir comporter une justification ;
- pouvoir comporter une mesure compensatoire ;
- pouvoir comporter une date de réévaluation.

---

# 11. Recommandations

## EF-REC-001 — Génération

Une recommandation doit pouvoir être générée à partir d'un écart identifié.

---

## EF-REC-002 — Contenu

Une recommandation doit présenter :
- problème ;
- gravité ;
- impact ;
- action à réaliser ;
- difficulté ;
- effort ou temps estimé si disponible ;
- priorité ;
- méthode de vérification.

---

## EF-REC-003 — Priorisation

Le système doit permettre de classer les recommandations selon :
1. impact élevé / effort faible ;
2. impact élevé / effort moyen ;
3. amélioration importante mais non urgente ;
4. optimisation avancée.

Les risques critiques restent prioritaires.

---

## EF-REC-004 — Documentation

Lorsque cela est possible, une recommandation doit proposer des ressources documentaires fiables.

---

# 12. Plan d'action

## EF-ACT-001 — Création

Une recommandation doit pouvoir être transformée en action.

---

## EF-ACT-002 — Données

Une action doit pouvoir contenir :
- titre ;
- description ;
- responsable ;
- échéance ;
- priorité ;
- difficulté ;
- effort ;
- statut ;
- risque associé ;
- recommandation associée.

---

## EF-ACT-003 — Statuts

Les statuts sont :
- À faire ;
- En cours ;
- En attente ;
- Corrigé ;
- À revérifier.

---

## EF-ACT-004 — Affectation

Une action peut être affectée à un membre de l'organisation.

---

## EF-ACT-005 — Vérification d'une correction

Lorsqu'une action est déclarée corrigée, le système doit pouvoir demander une nouvelle vérification.

Une correction déclarée ne doit pas être considérée automatiquement comme techniquement confirmée.

---

# 13. Historique

## EF-HIST-001 — Historisation des diagnostics

Chaque diagnostic doit être conservé avec :
- date ;
- domaine ;
- scores ;
- résultats techniques ;
- risques ;
- version du scoring ;
- niveau de confiance.

---

## EF-HIST-002 — Comparaison

Le tableau de bord doit permettre de comparer deux états de l'organisation.

Au minimum :
- score précédent ;
- score actuel ;
- variation ;
- évolution par domaine ;
- risques corrigés ;
- nouveaux risques.

---

## EF-HIST-003 — Réapparition

Si un risque corrigé réapparaît lors d'une nouvelle analyse, le système doit :
- le signaler ;
- conserver l'historique ;
- rouvrir le risque ou créer un nouveau résultat lié selon le modèle retenu.

---

# 14. Tableau de bord

## EF-DASH-001 — Vue dirigeant

Le tableau de bord doit présenter de manière compréhensible :
- score global ;
- niveau de maturité ;
- trois risques prioritaires ;
- évolution ;
- état du plan d'action.

---

## EF-DASH-002 — Vue sécurité

Le responsable sécurité doit pouvoir consulter :
- détails des domaines ;
- risques ;
- recommandations ;
- résultats techniques ;
- actions ;
- historique des analyses.

---

## EF-DASH-003 — Vue collaborateur

Le collaborateur doit voir principalement :
- ses actions ;
- ses formations ;
- ses quiz ;
- les informations nécessaires à leur réalisation.

---

# 15. Rapports

## EF-REPORT-001 — Rapport technique

Le système doit générer un rapport technique contenant les résultats détaillés du diagnostic.

---

## EF-REPORT-002 — Rapport exécutif

Le système doit générer un rapport orienté dirigeant contenant :
- score ;
- niveau de maturité ;
- trois risques prioritaires ;
- évolution ;
- plan d'action ;
- effort estimé lorsque disponible.

---

## EF-REPORT-003 — Limites

Le rapport doit préciser que le diagnostic :
- n'est pas une certification ;
- n'est pas un audit réglementaire ;
- n'est pas un pentest ;
- ne garantit pas l'absence d'attaque.

---

# 16. Sensibilisation

## EF-TRAIN-001 — Module

Le système doit permettre de publier des modules courts de sensibilisation.

Un module peut contenir :
- contenu pédagogique ;
- quiz ;
- score ;
- date de réalisation.

---

## EF-TRAIN-002 — Suivi

Le système doit permettre de suivre la réalisation des modules selon les droits de l'organisation.

---

## EF-TRAIN-003 — Simulation de phishing

La simulation de phishing est hors MVP.

Lorsqu'elle sera implémentée :
- autorisation explicite obligatoire ;
- objectif pédagogique ;
- collecte minimale ;
- politique claire.

---

# 17. Notifications

## EF-NOTIF-001 — Événements

Le système doit pouvoir générer une notification lors de :
- nouveau risque important ;
- échéance proche ;
- analyse terminée ;
- variation significative du score ;
- réapparition d'un risque ;
- expiration prochaine d'un certificat.

---

## EF-NOTIF-002 — Priorité

Les notifications doivent être distinguées par niveau de priorité.

---

# 18. Journal d'audit

## EF-AUDIT-001 — Journalisation

Le système doit enregistrer les opérations sensibles.

Chaque événement doit pouvoir contenir :
- utilisateur ;
- organisation ;
- date/heure ;
- action ;
- objet concerné ;
- résultat.

---

## EF-AUDIT-002 — Consultation

Les administrateurs doivent pouvoir consulter les journaux de leur organisation selon leurs permissions.

Les utilisateurs ordinaires ne doivent pas pouvoir modifier ou supprimer les journaux.

---

# 19. Sécurité des données

## EF-SEC-001 — Isolation

Le système doit garantir l'isolation logique des données entre organisations.

---

## EF-SEC-002 — Contrôle serveur

Toute opération sensible doit être autorisée côté serveur.

---

## EF-SEC-003 — Secrets

L'application ne doit pas demander ni stocker :
- mots de passe de systèmes tiers ;
- clés privées ;
- secrets inutiles ;
- identifiants permettant d'effectuer des actions non nécessaires au diagnostic.

---

## EF-SEC-004 — Minimisation

Les données collectées doivent être limitées au nécessaire.

---

# 20. Critères d'acceptation du MVP

Le MVP sera considéré comme fonctionnel lorsque les scénarios suivants sont réalisables.

### CA-001 — Création
Un utilisateur crée une organisation et devient administrateur.

### CA-002 — MFA
L'administrateur configure le MFA et peut accéder aux fonctions sensibles.

### CA-003 — Domaine
L'administrateur ajoute un domaine et le vérifie.

### CA-004 — Questionnaire
L'organisation complète le questionnaire de maturité.

### CA-005 — Diagnostic technique
Un utilisateur autorisé lance une analyse du domaine vérifié.

### CA-006 — Résultats
Les résultats DNS/TLS/HTTP prévus sont enregistrés et affichés.

### CA-007 — Scoring
Le système calcule le score global et les scores par domaine.

### CA-008 — Risques
Les écarts importants produisent des risques compréhensibles.

### CA-009 — Recommandations
Les risques disposent de recommandations prioritaires.

### CA-010 — Actions
Une recommandation peut être transformée en action et affectée à un membre.

### CA-011 — Vérification
Une nouvelle analyse permet de vérifier une correction lorsque le contrôle est automatisable.

### CA-012 — Historique
Deux diagnostics successifs peuvent être comparés.

### CA-013 — Rapport
Un rapport PDF peut être généré.

### CA-014 — Isolation
Un utilisateur d'une organisation ne peut jamais consulter les données d'une autre organisation.

### CA-015 — Audit
Les opérations sensibles sont journalisées.

### CA-016 — Limites
Le moteur n'exécute aucune action intrusive non prévue dans le périmètre MVP.

---

# 21. Hors périmètre MVP

Les fonctionnalités suivantes ne doivent pas être nécessaires à la validation du MVP :

- plusieurs domaines par organisation ;
- intégrations Google Workspace ;
- intégrations Microsoft 365 ;
- intégrations OVH/AWS/Vercel/Supabase ;
- analyse des comptes inactifs de services tiers ;
- contrôle automatisé des sauvegardes ;
- simulation de phishing ;
- espace consultant/auditeur avancé ;
- corrections automatiques ;
- pentest ;
- scan intrusif ;
- exploitation de vulnérabilités ;
- automatisation complète de la remédiation.

---

# 22. Décisions encore nécessaires

Les exigences fonctionnelles permettent maintenant de passer à la conception, mais plusieurs paramètres doivent encore être figés :

1. modèle exact de calcul d'une réponse ;
2. pondération interne des questions ;
3. calcul précis de la gravité ;
4. calcul de la probabilité ;
5. calcul de la priorité ;
6. durée de conservation ;
7. durée de validité d'une vérification de domaine ;
8. politique exacte de notification ;
9. format détaillé des preuves ;
10. modèle détaillé des permissions ;
11. stratégie exacte de traitement des risques récurrents ;
12. règles détaillées de génération des recommandations.

Ces points doivent être décidés avant leur implémentation.

---

# 23. Chaîne fonctionnelle de référence

Le fonctionnement global de CyberShield Local est désormais défini comme suit :

```text
Organisation
     ↓
Configuration
     ↓
Vérification du domaine
     ↓
Questionnaire de maturité
     ↓
Diagnostic technique passif
     ↓
Consolidation des observations
     ↓
Évaluation des risques
     ↓
Calcul du score
     ↓
Priorisation
     ↓
Recommandations
     ↓
Plan d'action
     ↓
Correction
     ↓
Nouvelle vérification
     ↓
Historique et évolution
```

Cette chaîne constitue la base fonctionnelle avant la conception du modèle de données et de l'architecture.
