# 8. Règles métier — CyberShield Local

> **Version :** 1.0  
> **Date :** 14 août 2026  
> **Statut :** Document de référence pour la conception fonctionnelle

## 1. Objectif du document

Ce document transforme les principes définis dans les documents de vision, périmètre fonctionnel, parcours utilisateurs, fonctionnement du diagnostic, diagnostic technique, gestion des risques, scoring et MVP en règles de fonctionnement explicites.

Une règle métier décrit une condition, une action du système et le résultat attendu.

Format utilisé :

> **SI** condition → **ALORS** comportement attendu → **SINON** comportement alternatif ou blocage.

Les règles ci-dessous constituent la référence fonctionnelle à utiliser avant la conception de la base de données, des API et de l'interface.

---

# 2. Principes généraux

### RM-001 — Isolation des organisations

Chaque organisation constitue un espace de données indépendant.

**Règle :**
- toute donnée métier liée à une organisation doit être rattachée à un `organization_id` ;
- un utilisateur ne doit accéder qu'aux organisations auxquelles il est autorisé ;
- aucune requête utilisateur ne doit permettre de consulter les données d'une autre organisation.

### RM-002 — Traçabilité

Toute opération sensible doit être journalisée.

Sont notamment concernées :
- création ou modification d'une organisation ;
- ajout, vérification ou suppression d'un domaine ;
- lancement ou arrêt d'un diagnostic ;
- modification d'une réponse importante ;
- création, modification ou réouverture d'un risque ;
- modification d'une action ;
- changement de rôle ;
- génération d'un rapport ;
- modification des paramètres de sécurité.

### RM-003 — Séparation entre score et confiance

Le score de sécurité et le niveau de confiance du diagnostic sont deux informations différentes.

Un score élevé ne doit pas être présenté comme fiable si les données sont incomplètes ou largement déclaratives.

---

# 3. Organisation et compte

## 3.1 Création de l'organisation

### RM-004 — Création

Un utilisateur peut créer une organisation en renseignant au minimum :
- nom ;
- secteur d'activité ;
- nombre d'employés ;
- pays ;
- langue ;
- niveau technique ;
- domaine principal lorsque disponible.

Après création, l'utilisateur devient propriétaire/administrateur initial de l'organisation.

### RM-005 — Organisation active

Une organisation doit avoir un statut permettant de distinguer au minimum :
- active ;
- suspendue ;
- supprimée/archivée.

Une organisation suspendue ne doit plus permettre le lancement de nouveaux diagnostics.

---

# 4. Utilisateurs et rôles

## 4.1 Rôles MVP

Le MVP utilise trois profils fonctionnels :

1. **Propriétaire / Administrateur**
2. **Responsable sécurité ou informatique**
3. **Collaborateur**

Les fonctions d'auditeur/consultant dédié sont prévues pour une évolution ultérieure.

### RM-006 — Propriétaire / Administrateur

Le propriétaire/administrateur peut :
- configurer l'organisation ;
- gérer les membres ;
- gérer les domaines ;
- consulter les résultats ;
- lancer les diagnostics ;
- gérer les risques et actions ;
- consulter les journaux ;
- générer les rapports.

### RM-007 — Responsable sécurité ou informatique

Le responsable sécurité/informatique peut :
- consulter les résultats ;
- lancer les diagnostics ;
- suivre les risques ;
- créer ou modifier les actions autorisées ;
- affecter des actions ;
- consulter l'historique ;
- générer les rapports.

Il ne peut pas modifier les paramètres réservés à l'administration de l'organisation.

### RM-008 — Collaborateur

Le collaborateur peut :
- consulter les actions qui lui sont attribuées ;
- mettre à jour le statut de ses actions selon les droits accordés ;
- accéder aux contenus de sensibilisation ;
- réaliser les quiz.

Il ne peut pas :
- modifier le périmètre du diagnostic ;
- consulter les données sensibles d'administration ;
- modifier le modèle de scoring ;
- supprimer l'organisation.

### RM-009 — Principe du moindre privilège

Chaque fonctionnalité doit vérifier le rôle de l'utilisateur côté serveur.

Le masquage d'une fonctionnalité dans l'interface ne constitue pas une mesure d'autorisation suffisante.

---

# 5. Authentification et sécurité des comptes

### RM-010 — MFA administrateur

Le MFA est obligatoire pour les comptes administrateurs dès le MVP.

Un administrateur ne peut pas accéder aux fonctions sensibles tant que le MFA obligatoire n'est pas configuré.

### RM-011 — Session

Une session doit être associée à un utilisateur et à une organisation autorisée.

La révocation d'une session doit empêcher son utilisation ultérieure.

### RM-012 — Invitation

Une invitation doit :
- être associée à une organisation ;
- définir le rôle proposé ;
- posséder une durée de validité ;
- ne permettre qu'une utilisation conforme à son destinataire.

---

# 6. Gestion des domaines

### RM-013 — Domaine principal du MVP

Le MVP autorise un domaine principal par organisation.

La gestion de plusieurs domaines est prévue pour une version ultérieure.

### RM-014 — Vérification obligatoire

Un domaine doit être vérifié avant tout diagnostic technique.

Les méthodes prévues sont :
- enregistrement DNS TXT ;
- fichier de vérification ;
- email administratif ;
- validation par un administrateur déjà associé lorsque cette méthode est disponible.

### RM-015 — Domaine non vérifié

**SI** le domaine n'est pas vérifié  
**ALORS** l'utilisateur peut consulter son état et terminer la vérification, mais ne peut pas lancer de diagnostic technique.

### RM-016 — Retrait du domaine

Le propriétaire/administrateur peut retirer un domaine.

Après retrait :
- aucun nouveau diagnostic ne peut être lancé ;
- les anciens résultats restent historisés selon la politique de conservation ;
- le retrait est journalisé.

### RM-017 — Autorisation explicite

Un diagnostic technique ne peut porter que sur un domaine explicitement autorisé par l'organisation.

---

# 7. Questionnaire de maturité

## 7.1 Réponses

### RM-018 — Valeurs possibles

Chaque question peut recevoir :
- Oui ;
- Non ;
- Partiellement ;
- Je ne sais pas ;
- Non applicable.

### RM-019 — Je ne sais pas

**SI** l'utilisateur répond « Je ne sais pas »  
**ALORS** :
- la réponse ne doit pas être considérée comme conforme ;
- elle réduit ou n'augmente pas le score selon le critère ;
- elle peut générer une action de vérification ;
- elle contribue à l'indicateur de visibilité/incertitude.

### RM-020 — Non applicable

**SI** une question est réellement non applicable  
**ALORS** elle est exclue du calcul du score du domaine concerné.

La réponse « Non applicable » ne doit pas être utilisée uniquement pour améliorer artificiellement le score.

### RM-021 — Justification du non-applicable

Pour les questions critiques ou à forte pondération, une justification peut être demandée avant d'accepter « Non applicable ».

### RM-022 — Réponse partielle

« Partiellement » doit être traitée comme une conformité intermédiaire et peut générer une recommandation d'amélioration.

---

# 8. Preuves et confiance

### RM-023 — Preuve

Une réponse peut être accompagnée d'une preuve lorsque la question le nécessite.

Exemples :
- politique interne ;
- capture de configuration ;
- date du dernier test ;
- procédure documentée ;
- résultat d'un contrôle technique.

### RM-024 — Niveau de confiance

Une réponse peut être classée :
- confiance élevée ;
- confiance moyenne ;
- confiance faible.

Une confirmation technique peut augmenter la confiance dans une réponse déclarative.

### RM-025 — Contradiction entre déclaration et contrôle

**SI** l'utilisateur répond « Oui » à une question mais qu'un contrôle technique autorisé produit un résultat incompatible  
**ALORS** la réponse est marquée comme « à vérifier ».

Le système ne doit pas supprimer automatiquement la réponse utilisateur.

---

# 9. Diagnostic technique

## 9.1 Principes

### RM-026 — Diagnostic passif

Le diagnostic technique MVP doit rester :
- passif ;
- limité ;
- non intrusif ;
- autorisé.

### RM-027 — Contrôles MVP

Le MVP peut contrôler notamment :
- DNS ;
- SPF ;
- DKIM lorsqu'un sélecteur est connu ou fourni ;
- DMARC ;
- TLS ;
- HTTPS ;
- HSTS ;
- certains en-têtes HTTP ;
- DNSSEC.

### RM-028 — Actions interdites

Le MVP ne doit pas :
- exploiter une vulnérabilité ;
- tester des identifiants ;
- contourner une authentification ;
- envoyer des formulaires ;
- crawler agressivement un site ;
- effectuer un scan de ports ;
- lancer une détection intrusive de vulnérabilités ;
- analyser un domaine non vérifié.

### RM-029 — Page web contrôlée

Le contrôle HTTPS MVP est limité à la page d'accueil et aux redirections nécessaires.

### RM-030 — DKIM inconnu

L'absence de résultat DKIM ne doit pas être automatiquement interprétée comme « DKIM absent ».

Le résultat doit pouvoir être :
- confirmé ;
- non confirmé ;
- sélecteur inconnu ;
- invalide ;
- non concluant.

### RM-031 — Résultat technique inconnu

Une erreur temporaire, une absence de visibilité ou un contrôle impossible ne doit pas être automatiquement transformé en non-conformité.

Le résultat doit pouvoir être :
- conforme ;
- non conforme ;
- inconnu ;
- non applicable ;
- erreur temporaire ;
- analyse incomplète.

---

# 10. Exécution d'un diagnostic

### RM-032 — Conditions de lancement

Un diagnostic peut être lancé uniquement si :
- l'organisation est active ;
- l'utilisateur dispose du rôle requis ;
- le domaine est vérifié ;
- le périmètre est accepté ;
- aucun diagnostic incompatible n'est déjà en cours.

### RM-033 — Création d'une analyse

Lorsqu'un diagnostic est lancé, le système crée un enregistrement d'analyse contenant au minimum :
- organisation ;
- utilisateur initiateur ;
- domaine ;
- date/heure ;
- version du modèle ;
- statut initial.

### RM-034 — États d'une analyse

Une analyse peut avoir les états :
- en attente ;
- en cours ;
- terminée ;
- échouée ;
- annulée.

### RM-035 — Échec partiel

L'échec d'un contrôle individuel ne doit pas nécessairement faire échouer toute l'analyse.

Le système doit conserver les contrôles réussis et identifier clairement les contrôles non terminés.

### RM-036 — Nouvelle analyse

Une nouvelle analyse crée un nouveau résultat historisé.

Elle ne doit pas écraser les résultats précédents.

---

# 11. Gestion des risques

### RM-037 — Création d'un risque

Un risque peut être créé à partir :
- d'une réponse problématique ;
- d'un résultat technique ;
- d'une combinaison de plusieurs signaux ;
- d'une information explicitement déclarée par l'organisation.

### RM-038 — Structure minimale d'un risque

Chaque risque doit contenir :
- titre ;
- description ;
- source ;
- gravité ;
- probabilité ;
- impact ;
- exposition lorsque pertinente ;
- priorité ;
- organisation ;
- date de détection ;
- statut ;
- recommandations associées.

### RM-039 — Statuts d'un risque

Le MVP peut utiliser :
- ouvert ;
- en traitement ;
- corrigé ;
- à revérifier ;
- accepté avec mesure compensatoire.

### RM-040 — Risque critique

Un risque critique doit être clairement signalé dans le tableau de bord.

Un score global élevé ne doit pas masquer la présence d'un risque critique non traité.

### RM-041 — Acceptation du risque

L'acceptation d'un risque doit être une action explicite et journalisée.

Elle doit pouvoir être accompagnée :
- d'une justification ;
- d'une mesure compensatoire ;
- d'une date de réévaluation.

---

# 12. Recommandations

### RM-042 — Génération

Une recommandation est générée lorsqu'un écart de sécurité suffisamment significatif est identifié.

### RM-043 — Contenu

Chaque recommandation doit expliquer :
- le problème ;
- pourquoi il est important ;
- l'impact potentiel ;
- l'action recommandée ;
- la difficulté ;
- le temps estimé lorsque disponible ;
- le niveau de priorité ;
- la méthode de vérification.

### RM-044 — Priorisation

Les recommandations doivent être classées selon :
1. impact élevé / effort faible ;
2. impact élevé / effort moyen ;
3. amélioration importante mais non urgente ;
4. optimisation avancée.

Les risques critiques restent prioritaires indépendamment de l'effort estimé.

### RM-045 — Pas de correction automatique

Le MVP ne doit pas modifier automatiquement la configuration d'un système tiers.

CyberShield propose une action ; l'organisation ou son prestataire réalise la modification.

---

# 13. Plan d'action

### RM-046 — Création d'une action

Une recommandation peut donner naissance à une action de correction.

Une action doit pouvoir contenir :
- titre ;
- description ;
- responsable ;
- échéance ;
- difficulté ;
- effort estimé ;
- priorité ;
- statut ;
- recommandation liée ;
- risque lié.

### RM-047 — Statuts

Le plan d'action utilise :
- À faire ;
- En cours ;
- En attente ;
- Corrigé ;
- À revérifier.

### RM-048 — Attribution

Une action peut être affectée à un membre autorisé de l'organisation.

L'utilisateur affecté reçoit uniquement les informations nécessaires à l'exécution de l'action.

### RM-049 — Correction déclarée

Lorsqu'une action est marquée « Corrigé », cela ne signifie pas automatiquement que la correction est techniquement confirmée.

Le système peut passer l'action à « À revérifier » lorsqu'un nouveau contrôle est nécessaire.

### RM-050 — Vérification

**SI** une nouvelle analyse confirme la correction  
**ALORS** le risque peut être clôturé selon les règles de gestion du risque.

**SINON** le risque reste ouvert ou est rouvert.

---

# 14. Scoring

## 14.1 Score par question

### RM-051

Chaque réponse applicable est convertie en valeur normalisée selon le modèle de scoring versionné.

Les valeurs exactes du modèle sont définies dans le document de scoring.

### RM-052 — Question non applicable

Une question « Non applicable » est exclue du dénominateur du calcul.

### RM-053 — Score provisoire

Un diagnostic incomplet doit produire un score marqué comme provisoire.

---

## 14.2 Score par domaine

Les sept domaines officiels sont :

1. Gouvernance et actifs — 10 %
2. Identités et accès — 20 %
3. Postes et mises à jour — 15 %
4. Sauvegardes et continuité — 20 %
5. Données et services cloud — 15 %
6. Sécurité email et exposition web — 10 %
7. Sensibilisation et incidents — 10 %

La somme des pondérations doit toujours être égale à 100 %.

### RM-054

Un domaine insuffisamment renseigné doit être marqué comme partiellement évalué.

---

## 14.3 Score global

Le score global est calculé à partir des scores des domaines et de leurs pondérations.

Le score final est compris entre 0 et 100.

### RM-055 — Garde-fou

La présence d'un risque critique ne modifie pas silencieusement le score.

Elle déclenche un avertissement visible indiquant que le score doit être interprété avec prudence.

---

# 15. Niveau de maturité

Le score est interprété selon les niveaux définis dans le modèle de scoring :

| Score | Niveau |
|---|---|
| 0–29 | Critique |
| 30–49 | Fragile |
| 50–69 | Intermédiaire |
| 70–84 | Bon |
| 85–100 | Avancé |

Ces seuils doivent être versionnés avec le modèle de scoring.

---

# 16. Historique et évolution

### RM-056 — Historisation

Chaque diagnostic conserve :
- score global ;
- scores par domaine ;
- risques ;
- résultats techniques ;
- date ;
- version du modèle ;
- niveau de confiance.

### RM-057 — Comparaison

Le tableau de bord peut comparer :
- score précédent ;
- score actuel ;
- évolution par domaine ;
- risques corrigés ;
- nouveaux risques.

### RM-058 — Réapparition d'un risque

**SI** un risque précédemment corrigé est détecté à nouveau  
**ALORS** le risque est rouvert ou un nouveau résultat est associé à l'historique selon la stratégie de traçabilité retenue.

L'utilisateur doit être informé de la réapparition.

---

# 17. Rapports

### RM-059 — Rapport technique

Le rapport technique présente notamment :
- résultats DNS ;
- SPF ;
- DKIM ;
- DMARC ;
- TLS ;
- HTTPS ;
- en-têtes ;
- DNSSEC ;
- limites du diagnostic ;
- recommandations techniques.

### RM-060 — Rapport exécutif

Le rapport dirigeant présente :
- score global ;
- niveau de maturité ;
- trois risques prioritaires ;
- évolution ;
- plan d'action ;
- effort estimé ;
- avertissements importants.

### RM-061 — Limitation

Un rapport ne doit jamais présenter le diagnostic comme :
- une certification ;
- un audit réglementaire ;
- une garantie d'absence d'attaque ;
- un pentest.

---

# 18. Sensibilisation

### RM-062

Un module de sensibilisation peut contenir :
- contenu pédagogique ;
- quiz ;
- score ;
- date de réalisation.

### RM-063 — Données des collaborateurs

La sensibilisation doit limiter la collecte de données personnelles au nécessaire.

Les résultats pédagogiques ne doivent pas être utilisés comme outil de sanction dans le cadre du produit sans politique explicite de l'organisation.

### RM-064 — Simulation de phishing

Toute simulation de phishing doit :
- être explicitement autorisée par l'organisation ;
- respecter une politique définie à l'avance ;
- limiter la collecte ;
- avoir un objectif pédagogique.

Elle n'est pas incluse dans le périmètre technique du MVP.

---

# 19. Notifications

### RM-065

Une notification peut être générée lorsqu'un événement important survient :
- nouveau risque important ;
- échéance proche ;
- analyse terminée ;
- score modifié de manière significative ;
- risque réapparu ;
- certificat bientôt expiré.

### RM-066 — Priorité

Les notifications critiques doivent être distinguées des notifications informatives afin d'éviter une surcharge d'alertes.

---

# 20. Versionnement

### RM-067 — Version du diagnostic

Chaque diagnostic est associé à une version du modèle de scoring et des règles utilisées.

### RM-068 — Reproductibilité

Un ancien diagnostic doit rester interprétable avec les règles qui étaient applicables au moment de son calcul.

Une modification du scoring ne doit pas modifier silencieusement les anciens résultats.

---

# 21. Sécurité et confidentialité

### RM-069 — Données sensibles

CyberShield ne doit collecter que les informations nécessaires au fonctionnement du service.

Les secrets, clés privées, mots de passe et identifiants techniques ne doivent jamais être demandés pour réaliser un diagnostic passif.

### RM-070 — Résultats techniques

Les résultats techniques doivent être accessibles uniquement aux utilisateurs autorisés de l'organisation.

### RM-071 — Journalisation

Les journaux doivent permettre d'identifier :
- qui ;
- a fait quoi ;
- quand ;
- sur quelle organisation ;
- sur quel objet ;
- avec quel résultat.

### RM-072 — Suppression

La suppression d'une organisation doit être une opération contrôlée, authentifiée et journalisée.

La politique exacte de conservation et de suppression des données sera définie dans les exigences non fonctionnelles.

---

# 22. Règles spécifiques au MVP

Le MVP doit respecter les règles suivantes :

- un domaine principal par organisation ;
- MFA obligatoire pour les administrateurs ;
- trois profils fonctionnels ;
- questionnaire de maturité ;
- sept domaines de scoring ;
- diagnostic technique passif ;
- vérification obligatoire du domaine ;
- contrôles DNS/SPF/DKIM/DMARC/TLS/HTTPS/HSTS/en-têtes/DNSSEC ;
- score global et score par domaine ;
- niveau de confiance séparé ;
- risques et recommandations ;
- plan d'action simple ;
- historique des diagnostics ;
- rapport PDF ;
- aucune exploitation ;
- aucun scan intrusif ;
- aucune correction automatique sur les systèmes tiers.

---

# 23. Règles restant à préciser avant la conception technique

Certaines règles sont volontairement laissées comme décisions à prendre dans les prochaines phases :

1. durée exacte de validité d'une vérification de domaine ;
2. durée de validité d'une session ;
3. politique exacte de conservation des résultats ;
4. valeurs numériques définitives des réponses ;
5. poids internes des questions ;
6. méthode exacte de calcul de probabilité, impact et exposition ;
7. seuil exact déclenchant chaque niveau de risque ;
8. conditions permettant de clôturer définitivement un risque ;
9. fréquence automatique des analyses en V2 ;
10. règles détaillées de notification ;
11. politique de suppression et d'anonymisation ;
12. modèle exact des permissions de chaque rôle ;
13. règles de gestion des preuves ;
14. règles de corrélation entre questionnaire et contrôles techniques.

Ces éléments ne doivent pas être inventés implicitement pendant le développement. Ils devront être validés avant leur implémentation.

---

# 24. Principe directeur

Le comportement global de CyberShield Local peut être résumé par la chaîne :

**Déclarer → Vérifier → Évaluer → Identifier → Prioriser → Agir → Recontrôler → Mesurer la progression**

Le produit ne doit pas seulement détecter des écarts. Chaque écart significatif doit pouvoir être relié à un risque compréhensible et, lorsque cela est pertinent, à une action concrète permettant de réduire ce risque.
