# 6. Gestion des risques — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 6.1 Objectif

La gestion des risques constitue le cœur différenciant de CyberShield Local. L’application ne doit pas se limiter à détecter une configuration incorrecte. Elle doit transformer cette observation en décision et en amélioration vérifiable.

La chaîne fonctionnelle est la suivante :

```text
Observation
    ↓
Risque
    ↓
Gravité
    ↓
Impact
    ↓
Recommandation
    ↓
Action
    ↓
Vérification
    ↓
Risque résiduel et mise à jour du score
```

Cette logique reprend les principes généraux d’une gestion des risques : identifier, évaluer, traiter, suivre et communiquer. [web:61][web:63]

## 6.2 Observation

### Définition

Une observation est un fait collecté par CyberShield Local. Elle ne constitue pas automatiquement un risque.

Une observation peut provenir :

- d’une réponse au questionnaire ;
- d’un contrôle DNS ;
- d’un contrôle SPF, DKIM ou DMARC ;
- d’une vérification TLS ou HTTPS ;
- d’une vérification HSTS ou DNSSEC ;
- d’une information fournie par un responsable ;
- d’une analyse précédente ;
- d’un signalement manuel.

### Exemple

```text
Observation : aucun enregistrement DMARC n’a été détecté pour exemple.org.
Source : diagnostic DNS passif.
Date : 13 août 2026.
Confiance : élevée.
```

L’observation doit toujours conserver sa source, sa date, son périmètre et son niveau de confiance.

### Structure d’une observation

| Champ | Description |
|---|---|
| Identifiant | Identifiant unique de l’observation |
| Source | Questionnaire, DNS, TLS, utilisateur, etc. |
| Actif concerné | Domaine, service, compte ou processus |
| Valeur observée | Résultat brut ou normalisé |
| Date | Date et heure de collecte |
| Confiance | Faible, moyenne ou élevée |
| Statut | Nouvelle, confirmée, contestée ou obsolète |
| Preuve | Information technique minimale nécessaire |

## 6.3 Transformation de l’observation en risque

### Définition du risque

Un risque décrit un scénario potentiellement dommageable pour l’organisation. Il relie une observation à une menace, un actif et une conséquence.

```text
Observation → Faiblesse → Scénario de menace → Conséquence → Risque
```

### Exemple DMARC

- Observation : DMARC absent.
- Faiblesse : le domaine ne publie pas de politique DMARC.
- Menace : un attaquant peut tenter d’usurper le domaine dans des emails.
- Conséquence : phishing, fraude ou atteinte à la réputation.
- Risque : usurpation du domaine et compromission possible de destinataires.

Une même observation peut produire plusieurs risques selon le contexte. L’absence de MFA sur un compte administrateur n’a pas le même niveau d’impact selon que le compte contrôle un site vitrine ou une plateforme contenant des données sensibles.

### Règle importante

CyberShield Local doit distinguer :

- **observation** : ce qui est constaté ;
- **risque** : ce qui pourrait arriver ;
- **incident** : ce qui s’est effectivement produit.

La plateforme ne doit jamais présenter une observation comme la preuve d’un incident ou d’une compromission.

## 6.4 Gravité

### Définition

La gravité mesure l’importance intrinsèque de la faiblesse ou du scénario de risque.

| Niveau | Description |
|---|---|
| Faible | Faiblesse limitée, conséquences réduites |
| Modérée | Risque réel mais périmètre ou conséquences limités |
| Élevée | Conséquences significatives pour l’activité ou les données |
| Critique | Compromission majeure, interruption forte ou perte importante de contrôle |

### Exemples

| Observation | Gravité initiale indicative |
|---|---:|
| En-tête HTTP d’amélioration absent | Faible à modérée |
| HSTS absent sur un site sensible | Modérée |
| DMARC absent | Élevée |
| MFA absent pour un compte administrateur | Critique |
| Sauvegarde non testée pour une activité essentielle | Critique |
| Procédure d’incident inexistante | Élevée |

La gravité initiale provient de la bibliothèque de risques. Elle peut être ajustée selon le contexte de l’organisation.

## 6.5 Impact

### Définition

L’impact mesure les conséquences possibles si le scénario se réalise.

CyberShield Local doit analyser au minimum :

- confidentialité des données ;
- intégrité des données ;
- disponibilité des services ;
- réputation ;
- conséquences financières ;
- obligations contractuelles ou réglementaires ;
- sécurité des personnes lorsque le contexte le justifie.

### Échelle proposée

| Niveau | Impact possible |
|---|---|
| 1 — Très faible | Gêne limitée, correction simple |
| 2 — Faible | Interruption courte ou faible perte d’information |
| 3 — Modéré | Perturbation de l’activité ou données internes exposées |
| 4 — Fort | Arrêt important, données personnelles ou financières concernées |
| 5 — Très fort | Arrêt majeur, perte de données critiques ou conséquences graves |

### Questions de contextualisation

Pour améliorer l’évaluation, l’application peut demander :

- L’actif est-il essentiel à l’activité ?
- Contient-il des données personnelles ou financières ?
- Est-il accessible depuis Internet ?
- Combien de personnes dépendent-elles de ce service ?
- Existe-t-il une solution de secours ?
- L’organisation doit-elle respecter des exigences contractuelles particulières ?

## 6.6 Probabilité et exposition

### Probabilité

La probabilité estime la possibilité que le scénario se produise. Elle dépend notamment de :

- l’exposition de l’actif ;
- la facilité d’exploitation de la faiblesse ;
- l’attractivité de la cible ;
- la fréquence des menaces ;
- la présence de mesures compensatoires ;
- l’historique d’incidents ou de tentatives.

### Échelle proposée

| Niveau | Description |
|---|---|
| 1 — Rare | Conditions difficiles et protections importantes |
| 2 — Peu probable | Scénario possible mais peu favorisé |
| 3 — Possible | Scénario réaliste dans certaines conditions |
| 4 — Probable | Exposition ou faiblesse favorable à la menace |
| 5 — Très probable | Faiblesse facilement exploitable ou souvent ciblée |

La probabilité doit rester prudente. L’application ne doit pas inventer une fréquence d’attaque précise lorsqu’elle ne possède pas de données fiables.

## 6.7 Calcul de la criticité

### Modèle initial

Un modèle simple peut être utilisé pour le MVP :

```text
Criticité = Impact × Probabilité × Facteur d’exposition
```

Avec :

- Impact : valeur de 1 à 5 ;
- Probabilité : valeur de 1 à 5 ;
- Facteur d’exposition : de 1 à 2 selon l’exposition publique et la criticité de l’actif.

### Exemple

```text
Impact = 5
Probabilité = 4
Exposition = 2
Criticité = 5 × 4 × 2 = 40
```

Le résultat est ensuite converti en priorité :

| Score | Priorité |
|---:|---|
| 1–8 | Faible |
| 9–16 | Modérée |
| 17–30 | Élevée |
| 31–50 | Critique |

Ce modèle est volontairement simple et explicable. Il pourra évoluer après des tests sur des cas réels.

### Garde-fous

Certaines situations doivent générer un avertissement prioritaire même si la moyenne du score est faible :

- MFA absent sur les comptes administrateurs ;
- sauvegarde critique non testée ;
- secrets exposés ;
- domaine email sans protection minimale dans un contexte sensible ;
- accès d’un ancien employé toujours actif ;
- service essentiel directement exposé sans mesure compensatoire.

## 6.8 Risque inhérent et risque résiduel

### Risque inhérent

Le risque inhérent représente le niveau de risque avant la mise en œuvre d’une mesure corrective.

### Risque résiduel

Le risque résiduel représente le niveau qui reste après la correction ou l’ajout d’une mesure compensatoire.

```text
Risque inhérent
      ↓ Mesure de sécurité
Risque résiduel
```

### Exemple

- Avant MFA : risque critique de compromission du compte administrateur.
- Après MFA correctement activé : risque réduit, mais non nul.
- Risque résiduel : élevé ou modéré selon les autres protections, comme la gestion des sessions et des comptes de récupération.

CyberShield Local doit éviter de passer automatiquement un risque à « corrigé » dès qu’une tâche est marquée terminée. Une vérification est nécessaire.

## 6.9 Recommandations

### Objectif

La recommandation explique comment réduire le risque. Elle doit être directement reliée à l’observation et au contexte.

### Contenu

Chaque recommandation contient :

- le risque traité ;
- l’objectif de sécurité ;
- les étapes de correction ;
- le responsable suggéré ;
- la difficulté ;
- l’effort estimé ;
- les dépendances ;
- les précautions ;
- le critère de réussite ;
- le contrôle permettant la vérification.

### Exemple

**Observation :** DMARC absent.  
**Risque :** usurpation du domaine dans des campagnes de phishing.  
**Gravité :** élevée.  
**Impact :** fraude, atteinte à la réputation et compromission de clients.  
**Recommandation :** recenser les expéditeurs légitimes, publier une politique d’observation, analyser les retours puis renforcer progressivement la politique.  
**Vérification :** contrôler l’enregistrement DMARC et son niveau de protection.

Les recommandations doivent être formulées pour un public non technique, avec un accès à des détails supplémentaires pour le responsable informatique.

## 6.10 Action

### Définition

Une action est une tâche concrète créée à partir d’une recommandation.

### Structure d’une action

- titre ;
- risque associé ;
- recommandation source ;
- responsable ;
- priorité ;
- date de début ;
- échéance ;
- statut ;
- effort estimé ;
- commentaire ;
- preuve attendue ;
- méthode de vérification.

### Statuts

```text
À faire → En cours → Terminé → À vérifier → Validé
                              ↘ Échec ou risque rouvert
```

Les statuts « Terminé » et « Validé » doivent être distincts. Le premier est déclaré par l’utilisateur ; le second est confirmé par une vérification ou par un responsable habilité.

## 6.11 Vérification

### Objectif

La vérification confirme si l’action a réellement réduit ou supprimé le risque.

### Types de vérification

- contrôle technique automatique ;
- nouvelle réponse au questionnaire ;
- preuve documentaire ;
- validation par le responsable sécurité ;
- test de restauration déclaré et documenté ;
- contrôle manuel par un consultant.

### Résultats possibles

- correction confirmée ;
- correction partielle ;
- correction non confirmée ;
- résultat inconclusif ;
- risque rouvert ;
- faux positif confirmé.

### Exemple de vérification DMARC

1. L’organisation publie un enregistrement DMARC.
2. L’administrateur marque l’action comme terminée.
3. CyberShield Local relance le contrôle DNS.
4. Le système vérifie la présence et la cohérence de l’enregistrement.
5. Le risque passe à « corrigé » ou reste ouvert.
6. Le score et le rapport sont recalculés.

## 6.12 États d’un risque

| État | Signification |
|---|---|
| Détecté | Observation associée à un risque potentiel |
| À confirmer | Informations insuffisantes ou résultat à vérifier |
| Confirmé | Risque validé par une ou plusieurs sources |
| Accepté | Organisation consciente du risque et décision documentée |
| En traitement | Action corrective en cours |
| À vérifier | Action déclarée terminée, contrôle attendu |
| Réduit | Mesure appliquée, risque résiduel encore présent |
| Corrigé | Correction confirmée selon le critère défini |
| Rouvert | Le risque est réapparu ou la correction est insuffisante |
| Clôturé | Traitement terminé et décision documentée |
| Faux positif | Risque non confirmé après analyse |

## 6.13 Acceptation et transfert du risque

CyberShield Local doit permettre de documenter plusieurs stratégies de traitement :

- réduire le risque par une mesure de sécurité ;
- éviter le risque en supprimant une pratique ou un service ;
- transférer une partie du risque à un prestataire ou une assurance ;
- accepter le risque avec justification, responsable et date de réévaluation.

L’acceptation ne doit pas supprimer l’historique. Elle doit créer une décision traçable :

- risque accepté ;
- justification ;
- personne ayant approuvé ;
- durée de validité ;
- date de réexamen ;
- mesures compensatoires éventuelles.

## 6.14 Déduplication et regroupement

Une même faiblesse peut être détectée plusieurs fois. L’application doit éviter de créer un risque différent pour chaque analyse.

### Exemple

Le domaine est analysé chaque semaine et DMARC est toujours absent. CyberShield Local doit :

- conserver chaque observation dans l’historique ;
- maintenir un risque unique ;
- mettre à jour sa date de dernière détection ;
- augmenter éventuellement sa priorité si le problème persiste ;
- éviter de créer des doublons dans le plan d’action.

Un risque peut également regrouper plusieurs observations liées :

```text
Risque : gestion insuffisante des accès
    ├── MFA absent sur les administrateurs
    ├── comptes inactifs non supprimés
    └── droits trop larges
```

## 6.15 Corrélation de plusieurs signaux

La qualité de CyberShield Local vient aussi de la combinaison des observations.

### Exemple

- Questionnaire : les sauvegardes sont déclarées régulières.
- Questionnaire : les restaurations sont inconnues.
- Diagnostic technique : aucun signal public ne permet de confirmer une sauvegarde.

Résultat :

- la plateforme ne conclut pas que les sauvegardes sont absentes ;
- elle crée une action de vérification ;
- elle réduit le niveau de confiance ;
- elle recommande un test de restauration documenté.

### Autre exemple

- Questionnaire : la sécurité email est déclarée conforme.
- Diagnostic : SPF présent, mais DMARC absent.

Résultat :

- la réponse est mise en attente de vérification ;
- le risque email est créé ou mis à jour ;
- une recommandation de contrôle de la configuration est générée.

## 6.16 Tableau de bord des risques

Le tableau de bord doit permettre de visualiser :

- nombre de risques par niveau ;
- risques nouveaux ;
- risques critiques non traités ;
- actions en retard ;
- risques acceptés ;
- risques corrigés ;
- risques rouverts ;
- évolution du risque résiduel ;
- taux de vérification des corrections.

### Indicateurs recommandés

```text
Taux de correction = Risques corrigés / Risques traitables × 100

Taux de vérification = Actions validées / Actions déclarées terminées × 100

Risque résiduel global = Somme des criticités résiduelles
```

Ces indicateurs doivent être accompagnés d’une période et d’un périmètre afin d’éviter les interprétations trompeuses.

## 6.17 Exemple complet de chaîne

### Observation

Aucun MFA n’est confirmé pour les comptes administrateurs.

### Risque

Un compte privilégié peut être compromis par réutilisation de mot de passe, phishing ou vol de session.

### Gravité

Critique, car le compte peut modifier des services ou accéder à des données sensibles.

### Impact

Interruption de service, modification de données, création de comptes frauduleux ou fuite d’informations.

### Recommandation

Activer le MFA pour tous les comptes administrateurs, vérifier les méthodes de récupération et séparer les comptes administrateurs des comptes ordinaires.

### Action

- responsable : administrateur informatique ;
- priorité : critique ;
- échéance : sous sept jours ;
- preuve attendue : politique MFA et liste des comptes concernés ;
- statut : à faire.

### Vérification

Le responsable indique que la correction est terminée. Un contrôle de configuration ou une validation documentaire confirme que tous les comptes concernés utilisent le MFA.

### Résultat

Le risque critique devient un risque résiduel modéré ou élevé selon les contrôles restants. Le score est recalculé et l’historique conserve l’évolution.

## 6.18 Modèle de données simplifié

```text
observations
- id
- organization_id
- source
- asset_id
- value
- confidence
- observed_at
- status

risks
- id
- organization_id
- title
- category
- severity
- impact
- probability
- exposure
- inherent_score
- residual_score
- status
- detected_at
- reviewed_at

recommendations
- id
- risk_id
- title
- explanation
- steps
- effort
- verification_method

actions
- id
- risk_id
- recommendation_id
- assignee_id
- priority
- status
- due_date
- completed_at
- verified_at

risk_events
- id
- risk_id
- event_type
- actor_id
- previous_value
- new_value
- created_at
```

## 6.19 Règles de sécurité et de gouvernance

- Chaque risque doit être rattaché à une organisation.
- Une observation doit conserver sa source et sa date.
- Une action terminée ne doit pas être automatiquement considérée comme validée.
- Une modification de gravité doit être journalisée.
- L’acceptation d’un risque doit nécessiter un responsable habilité.
- Les preuves doivent être minimisées et protégées.
- Les résultats techniques ne doivent pas être présentés comme des preuves d’exploitation.
- Les utilisateurs doivent pouvoir contester un résultat ou signaler un faux positif.
- Les recommandations doivent être versionnées.

## 6.20 Différenciation par rapport à un simple scanner

Un simple scanner affiche généralement :

```text
DMARC absent
```

CyberShield Local doit afficher :

```text
Observation : DMARC absent
Risque : usurpation du domaine et phishing ciblant vos clients
Gravité : élevée
Impact : réputation, fraude et perte de confiance
Recommandation : identifier les expéditeurs légitimes puis déployer progressivement DMARC
Action : affectée à l’administrateur, échéance définie
Vérification : nouvelle analyse DNS après correction
Résultat : risque réduit, corrigé ou rouvert
```

C’est cette continuité entre la détection, la décision, l’exécution et la vérification qui constitue la valeur ajoutée principale de CyberShield Local.

## 6.21 Périmètre MVP

La première version doit inclure :

- création d’observations à partir du questionnaire et des contrôles techniques ;
- bibliothèque initiale de risques ;
- gravité et priorité ;
- recommandations prédéfinies ;
- création d’actions ;
- affectation et échéance ;
- statuts de traitement ;
- vérification manuelle ou automatique simple ;
- historique des changements ;
- recalcul du score après vérification.

Les fonctions avancées, comme la modélisation complète des scénarios, la gestion de mesures compensatoires complexes ou la corrélation avec des flux externes de renseignement, pourront être ajoutées ultérieurement.
