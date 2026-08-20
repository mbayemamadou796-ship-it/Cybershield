# 8. MVP — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 8.1 Objectif du MVP

Le MVP de CyberShield Local doit permettre de vérifier une hypothèse simple :

> Les petites organisations ont-elles besoin d’un outil qui combine diagnostic cyber, priorisation des risques et suivi concret des corrections ?

Le MVP ne doit pas chercher à couvrir toute la cybersécurité. Il doit fournir une première expérience complète, fiable et démontrable :

```text
Créer une organisation
        ↓
Répondre au questionnaire
        ↓
Analyser un domaine autorisé
        ↓
Obtenir un score
        ↓
Comprendre les risques
        ↓
Recevoir des recommandations
        ↓
Créer et suivre des actions
        ↓
Vérifier les corrections
```

## 8.2 Principes de priorisation

Une fonctionnalité est indispensable dans le MVP si elle permet de :

- produire une évaluation utile ;
- expliquer le résultat ;
- proposer une action ;
- suivre la correction ;
- garantir la sécurité minimale de la plateforme ;
- tester la valeur du produit auprès de vraies organisations.

Une fonctionnalité doit être reportée si elle :

- augmente fortement la complexité technique ;
- nécessite des intégrations nombreuses ;
- traite des données sensibles supplémentaires ;
- n’est pas nécessaire pour valider le besoin ;
- risque de transformer le projet en outil de pentest ou de supervision.

## 8.3 Version 1 — MVP indispensable

### 8.3.1 Gestion des organisations

La V1 doit permettre :

- de créer une organisation ;
- de modifier ses informations principales ;
- d’ajouter un domaine ;
- de vérifier le contrôle du domaine ;
- de désactiver une organisation ;
- d’isoler les données entre organisations.

### 8.3.2 Utilisateurs et rôles

La V1 doit inclure trois rôles minimum :

- propriétaire ou administrateur ;
- responsable sécurité ou informatique ;
- collaborateur.

Fonctionnalités indispensables :

- inscription et connexion ;
- invitation d’un membre ;
- attribution d’un rôle ;
- révocation d’un accès ;
- contrôle des permissions ;
- journalisation des actions sensibles.

L’authentification multifacteur doit être prévue au minimum pour les comptes administrateurs, même si son déploiement peut être finalisé au début de la V1.

### 8.3.3 Questionnaire de maturité

Le MVP doit proposer :

- 25 à 30 questions ;
- six ou sept domaines ;
- les réponses Oui, Partiellement, Non, Je ne sais pas et Non applicable ;
- la sauvegarde de la progression ;
- la possibilité de reprendre le questionnaire ;
- une explication courte pour chaque question ;
- la soumission et le versionnement du diagnostic.

Les domaines minimum sont :

- gouvernance et actifs ;
- identités et accès ;
- postes et mises à jour ;
- sauvegardes et continuité ;
- données et services cloud ;
- sécurité email et exposition web ;
- sensibilisation et incidents.

### 8.3.4 Diagnostic technique passif

Le MVP doit limiter l’analyse à des contrôles publics, autorisés et non intrusifs :

- résolution DNS ;
- SPF ;
- DMARC ;
- DKIM avec sélecteur connu ou fourni ;
- validité du certificat TLS ;
- expiration du certificat ;
- redirection HTTP vers HTTPS ;
- présence de HSTS ;
- quelques en-têtes HTTP de sécurité ;
- contrôle DNSSEC simple.

Le MVP ne doit pas effectuer de pentest, d’exploitation, de bruteforce, de scan agressif de ports ou de collecte de contenu privé.

### 8.3.5 Moteur de scoring

Le MVP doit calculer :

- un score par question ;
- un score par domaine ;
- un score global sur 100 ;
- un niveau de maturité ;
- un niveau de confiance ;
- des avertissements pour les risques critiques.

Le modèle doit inclure :

- des poids configurables ;
- la gestion de « Je ne sais pas » ;
- la gestion de « Non applicable » ;
- une version du modèle ;
- l’historique des scores.

### 8.3.6 Gestion des risques

Le MVP doit appliquer la chaîne :

```text
Observation → Risque → Gravité → Impact → Recommandation → Action → Vérification
```

Fonctionnalités indispensables :

- bibliothèque initiale de risques ;
- création automatique d’un risque à partir d’une réponse ou d’un contrôle ;
- niveau de gravité ;
- probabilité et impact simplifiés ;
- priorité ;
- statut du risque ;
- détection des doublons ;
- possibilité de signaler un faux positif ;
- risque résiduel après correction.

### 8.3.7 Recommandations

Chaque risque important doit être associé à une recommandation contenant :

- une explication simple ;
- la raison du risque ;
- les étapes de correction ;
- la difficulté ;
- l’effort estimé ;
- le responsable suggéré ;
- la méthode de vérification.

### 8.3.8 Plan d’action

Le MVP doit permettre :

- de transformer une recommandation en action ;
- d’affecter l’action à un utilisateur ;
- de définir une priorité et une échéance ;
- de suivre les statuts À faire, En cours, Terminé et À vérifier ;
- d’ajouter un commentaire ;
- d’ajouter une preuve limitée ;
- de demander une vérification.

La distinction entre « Terminé » et « Validé » est indispensable. Une tâche déclarée terminée ne doit pas automatiquement clôturer le risque.

### 8.3.9 Vérification des corrections

La V1 doit proposer :

- une vérification automatique pour les contrôles DNS, TLS et HTTPS ;
- une vérification manuelle pour les mesures internes ;
- la réouverture d’un risque lorsque la correction échoue ;
- la mise à jour du score après validation ;
- l’enregistrement de l’ancienne et de la nouvelle valeur.

### 8.3.10 Rapports

Le MVP doit générer :

- un rapport exécutif PDF ;
- un résumé du score ;
- les risques prioritaires ;
- les recommandations ;
- le plan d’action ;
- la date et le périmètre du diagnostic ;
- les limites du résultat.

Un rapport technique détaillé peut être ajouté en V2, mais le MVP doit déjà fournir suffisamment de détails pour justifier les résultats.

### 8.3.11 Historique et audit

Le MVP doit journaliser :

- connexions importantes ;
- invitations et changements de rôle ;
- lancement d’un diagnostic ;
- modification des réponses ;
- création et clôture des risques ;
- changement des actions ;
- exports de rapports ;
- modifications des paramètres sensibles.

### 8.3.12 Tableau de bord

Le tableau de bord V1 doit afficher :

- score global ;
- score par domaine ;
- niveau de maturité ;
- niveau de confiance ;
- risques critiques et élevés ;
- actions en retard ;
- évolution depuis le dernier diagnostic ;
- bouton de lancement d’une nouvelle analyse.

## 8.4 Fonctionnalités volontairement exclues de la V1

Les fonctionnalités suivantes doivent rester hors du MVP :

- pentest automatisé ;
- exploitation de vulnérabilités ;
- scan agressif de ports ;
- surveillance des postes ;
- EDR ou antivirus ;
- réponse automatique aux incidents ;
- intégration complète Microsoft 365 ou Google Workspace ;
- simulations de phishing ;
- intégration avec de nombreux fournisseurs cloud ;
- intelligence artificielle générative non contrôlée ;
- gestion avancée de conformité ;
- marketplace de consultants ;
- application mobile native.

Ces exclusions permettent de réduire les risques juridiques, techniques et de sécurité tout en conservant la proposition de valeur centrale.

## 8.5 Version 2 — Approfondissement

La V2 doit améliorer l’expérience et automatiser le suivi sans changer le cœur du produit.

### Fonctionnalités prévues

- MFA obligatoire pour les administrateurs ;
- gestion avancée des utilisateurs et permissions ;
- rôles personnalisés ;
- analyses planifiées hebdomadaires ou mensuelles ;
- notifications configurables ;
- comparaison avancée entre diagnostics ;
- rapports exécutifs et techniques séparés ;
- export CSV des risques et actions ;
- tableau Kanban complet ;
- commentaires et preuves mieux structurés ;
- modules de sensibilisation ;
- quiz et suivi de complétion ;
- accès auditeur temporaire ;
- gestion de plusieurs domaines et sous-domaines ;
- vérification plus complète de DKIM ;
- contrôles de configuration supplémentaires avec autorisation ;
- bibliothèque de recommandations versionnée.

### Intégrations possibles

- Google Workspace ;
- Microsoft 365 ;
- OVH ;
- Vercel ;
- Supabase ;
- GitHub ;
- fournisseurs DNS ;
- services de notification.

Chaque intégration doit être ajoutée uniquement lorsqu’elle répond à un besoin validé par les utilisateurs.

## 8.6 Version 3 — Développement à long terme

La V3 pourra faire de CyberShield Local une plateforme plus complète de pilotage cyber.

### Fonctionnalités possibles

- profils de scoring par secteur ;
- parcours adaptés aux campings, associations, cabinets de recrutement et écoles ;
- cartographie des actifs ;
- gestion avancée des fournisseurs ;
- registre des données sensibles ;
- gestion des mesures compensatoires ;
- gestion de la conformité avec des référentiels pertinents ;
- espace consultants et clients ;
- partage sécurisé avec un auditeur ;
- recommandations adaptées au budget ;
- estimation du risque résiduel ;
- intégration avec des outils de ticketing ;
- API publique ;
- application mobile ou interface progressive ;
- contenus multilingues ;
- intégration de ressources locales et de prestataires qualifiés.

### Fonctions à étudier avec prudence

- simulation de phishing ;
- découverte élargie de sous-domaines ;
- scan de ports avec autorisation explicite ;
- corrélation avec des sources de renseignement sur les menaces ;
- analyse de configurations cloud ;
- recommandations générées par IA.

Ces fonctions nécessitent une gouvernance renforcée, des contrôles d’autorisation et une analyse approfondie des risques.

## 8.7 Synthèse V1/V2/V3

| Domaine | V1 — MVP | V2 — Approfondissement | V3 — Long terme |
|---|---|---|---|
| Organisations | Création, domaine, isolation | Plusieurs domaines, paramètres avancés | Multi-entités et partenaires |
| Utilisateurs | Rôles de base, invitations | Rôles personnalisés, MFA obligatoire | Gestion avancée des équipes |
| Questionnaire | 25–30 questions | Parcours adaptatifs | Profils sectoriels |
| Diagnostic | DNS, SPF, DMARC, TLS, HTTPS, HSTS, DNSSEC simple | Analyses planifiées et contrôles étendus | Cloud, actifs et sources externes |
| Scoring | Score global, domaines, maturité | Comparaisons et tendances avancées | Modèles par secteur |
| Risques | Bibliothèque initiale et priorisation | Mesures compensatoires | Modélisation avancée du risque |
| Recommandations | Modèles prédéfinis | Bibliothèque versionnée | Personnalisation par budget et secteur |
| Actions | Affectation, échéance, vérification | Kanban et intégrations ticketing | Orchestration avancée |
| Sensibilisation | Hors périmètre ou contenu minimal | Modules et quiz | Parcours complets et multilingues |
| Rapports | Rapport exécutif PDF | Rapports techniques, CSV | Portail de partage avancé |
| Auditeurs | Hors périmètre ou accès limité | Accès temporaire | Espace consultant complet |
| Notifications | Emails essentiels | Préférences et alertes planifiées | Automatisation avancée |
| Audit | Journal minimal | Recherche et export contrôlé | Conservation et gouvernance avancées |

## 8.8 Critères de validation du MVP

Le MVP ne doit pas être considéré comme terminé uniquement parce que les fonctionnalités sont développées. Il doit être testé auprès de plusieurs organisations réelles ou représentatives.

### Critères fonctionnels

- une organisation peut terminer un diagnostic ;
- le domaine est vérifié avant analyse ;
- les contrôles techniques retournent des résultats compréhensibles ;
- chaque risque possède une source ;
- chaque risque important possède une recommandation ;
- une recommandation peut devenir une action ;
- une correction peut être vérifiée ;
- le score est recalculé après correction ;
- le rapport peut être exporté.

### Critères d’expérience utilisateur

- un dirigeant comprend ses priorités sans assistance technique ;
- un responsable informatique trouve rapidement les détails nécessaires ;
- un utilisateur comprend la différence entre risque et action ;
- les messages d’erreur sont compréhensibles ;
- le diagnostic complet peut être réalisé en moins de 15 minutes, hors corrections ;
- les recommandations sont jugées utiles par les testeurs.

### Critères de sécurité

- isolation vérifiée entre organisations ;
- permissions testées pour chaque rôle ;
- secrets absents des logs ;
- domaine non autorisé impossible à analyser ;
- actions sensibles journalisées ;
- accès administrateurs protégés par MFA ou mécanisme équivalent ;
- limitation des requêtes du moteur d’analyse ;
- données personnelles minimisées.

## 8.9 Indicateurs de validation produit

Pour vérifier l’intérêt réel du MVP, suivre notamment :

- nombre d’organisations inscrites ;
- taux de questionnaires terminés ;
- taux de domaines vérifiés ;
- taux de diagnostics terminés ;
- temps moyen avant le premier diagnostic ;
- nombre moyen de risques identifiés ;
- taux de recommandations consultées ;
- taux d’actions créées ;
- taux d’actions validées ;
- nombre de nouvelles analyses ;
- évolution moyenne du score ;
- taux d’utilisateurs qui reviennent après le premier diagnostic ;
- volonté de payer ou de recommander le service.

Un indicateur particulièrement important sera :

```text
Taux de passage du diagnostic à l’action =
Organisations ayant créé au moins une action /
Organisations ayant terminé un diagnostic × 100
```

Un score élevé sans action créée indiquerait que le produit informe, mais n’aide pas suffisamment à agir.

## 8.10 Plan de réalisation recommandé

### Phase 1 — Fondations

- initialisation du projet ;
- authentification ;
- organisations et rôles ;
- base de données multi-tenant ;
- politiques d’accès ;
- journal d’audit minimal.

### Phase 2 — Diagnostic

- questionnaire ;
- bibliothèque de questions ;
- vérification de domaine ;
- contrôles DNS, SPF, DMARC, TLS et HTTPS ;
- stockage des résultats.

### Phase 3 — Intelligence du produit

- moteur de scoring ;
- bibliothèque de risques ;
- recommandations ;
- plan d’action ;
- statut et vérification.

### Phase 4 — Restitution

- tableau de bord ;
- évolution du score ;
- rapport PDF ;
- notifications essentielles.

### Phase 5 — Validation terrain

- test avec des organisations cibles ;
- correction des incompréhensions ;
- ajustement des poids ;
- validation des recommandations ;
- mesure du passage du diagnostic à l’action.

## 8.11 Décision de périmètre recommandée

La V1 doit rester centrée sur une promesse unique :

> **Réaliser un diagnostic simple, comprendre les risques prioritaires et suivre leur correction.**

Tout ce qui ne contribue pas directement à cette promesse doit être reporté, même si la fonctionnalité est intéressante techniquement.

Le cœur du MVP est donc :

```text
Questionnaire
+ Diagnostic technique passif
+ Scoring explicable
+ Gestion des risques
+ Recommandations
+ Plan d’action
+ Vérification
+ Rapport
```
