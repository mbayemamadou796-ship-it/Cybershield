# 7. Scoring — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 7.1 Objectif du scoring

Le scoring de CyberShield Local transforme les réponses au questionnaire et les résultats du diagnostic technique en une mesure lisible de la posture de cybersécurité.

Le score doit permettre de :

- comprendre rapidement la situation de l’organisation ;
- comparer les domaines de sécurité ;
- prioriser les actions ;
- suivre l’évolution dans le temps ;
- mesurer l’effet des corrections.

Le score n’est ni une certification, ni une garantie d’absence d’attaque, ni un remplacement d’un audit professionnel. Il doit toujours être accompagné de son périmètre, de sa date et de son niveau de confiance.

## 7.2 Principes de conception

Le système de scoring doit être :

- **explicable** : l’utilisateur comprend comment le résultat est obtenu ;
- **proportionné** : un problème critique pèse davantage qu’une amélioration secondaire ;
- **contextuel** : le secteur, les actifs et les données sont pris en compte ;
- **stable** : une petite variation ne doit pas provoquer une évolution excessive ;
- **comparable** : les scores successifs utilisent une version connue du modèle ;
- **actionnable** : chaque baisse doit pouvoir être reliée à une action ;
- **prudent** : l’incertitude ne doit pas être masquée par un score artificiellement élevé.

## 7.3 Domaines évalués

Le modèle initial comprend sept domaines.

| Domaine | Description | Poids |
|---|---|---:|
| Gouvernance et actifs | Responsabilités, inventaire et criticité des actifs | 10 % |
| Identités et accès | Comptes, MFA, privilèges et départs des utilisateurs | 20 % |
| Postes et mises à jour | Mises à jour, protection et chiffrement des équipements | 15 % |
| Sauvegardes et continuité | Sauvegardes, séparation et tests de restauration | 20 % |
| Données et services cloud | Permissions, secrets, stockage et fournisseurs cloud | 15 % |
| Sécurité email et exposition web | SPF, DKIM, DMARC, TLS, HTTPS et contrôles web | 10 % |
| Sensibilisation et incidents | Formation, signalement et réponse aux incidents | 10 % |

La somme des poids doit toujours être égale à 100 %.

## 7.4 Critères d’évaluation

### 7.4.1 Critères communs

Chaque domaine est évalué selon plusieurs critères :

- existence de la mesure ;
- couverture de la mesure sur le périmètre ;
- régularité de son application ;
- preuve ou niveau de confiance ;
- capacité à détecter un écart ;
- capacité à corriger l’écart ;
- capacité à vérifier l’efficacité de la correction.

### 7.4.2 Exemple : sauvegardes

Le domaine « Sauvegardes et continuité » peut être évalué avec les critères suivants :

| Critère | Poids interne |
|---|---:|
| Sauvegardes régulières | 25 % |
| Copie séparée ou hors ligne | 20 % |
| Protection des sauvegardes | 15 % |
| Test de restauration | 25 % |
| Procédure de continuité | 15 % |

Le poids interne des critères est normalisé afin que la somme soit égale à 100 % pour le domaine.

### 7.4.3 Exemple : identités et accès

| Critère | Poids interne |
|---|---:|
| MFA des administrateurs | 30 % |
| MFA des utilisateurs | 15 % |
| Comptes individuels | 15 % |
| Gestion des départs | 15 % |
| Moindre privilège | 15 % |
| Revue des accès | 10 % |

Les critères les plus importants, comme le MFA administrateur, doivent avoir un poids supérieur aux améliorations secondaires.

## 7.5 Valeur des réponses

Chaque réponse est convertie en valeur normalisée comprise entre 0 et 1.

| Réponse | Valeur par défaut | Signification |
|---|---:|---|
| Oui | 1,00 | Mesure appliquée sur le périmètre déclaré |
| Partiellement | 0,50 | Mesure appliquée sur une partie du périmètre |
| Non | 0,00 | Mesure absente |
| Je ne sais pas | 0,00 à 0,25 | Visibilité insuffisante |
| Non applicable | Exclue | Question retirée du calcul |

La valeur de « Je ne sais pas » peut varier selon la criticité :

- 0,00 pour les accès, les sauvegardes et les secrets ;
- 0,25 pour une mesure moins critique nécessitant une vérification ;
- jamais 1,00.

## 7.6 Gestion de « Je ne sais pas »

### 7.6.1 Signification

« Je ne sais pas » ne signifie pas que la mesure est absente. Cela signifie que l’organisation ne possède pas une visibilité suffisante pour confirmer son existence ou son efficacité.

Cette réponse doit donc produire deux effets :

1. réduire ou ne pas augmenter le score ;
2. créer une action de vérification.

### 7.6.2 Impact sur le score

La formule recommandée pour le MVP est de traiter « Je ne sais pas » comme une valeur nulle pour les critères critiques.

Pour les critères moins critiques, une valeur faible peut être utilisée, mais elle doit être affichée dans le niveau de confiance.

Exemple :

```text
Question : Les sauvegardes sont-elles testées ?
Réponse : Je ne sais pas
Score de la question : 0
Action générée : vérifier la date du dernier test de restauration
Confiance : faible
```

### 7.6.3 Indicateur de visibilité

En complément du score de sécurité, la plateforme peut calculer un indicateur de visibilité :

```text
Visibilité = Réponses connues / Réponses applicables × 100
```

Une organisation peut ainsi avoir :

```text
Score de sécurité : 64/100
Visibilité : 72 %
Confiance : moyenne
```

Cela évite de présenter un score comme fiable alors qu’une grande partie des réponses est inconnue.

## 7.7 Gestion de « Non applicable »

### 7.7.1 Principe

Une question « Non applicable » ne doit pas pénaliser l’organisation. Elle est retirée du calcul du domaine concerné.

### 7.7.2 Conditions

La réponse doit être autorisée uniquement si :

- la question ne concerne réellement pas l’organisation ;
- une justification peut être fournie pour les critères sensibles ;
- le responsable sécurité ou l’administrateur peut la valider ;
- elle est conservée dans l’historique.

### 7.7.3 Exemple

Une association qui ne possède aucun site public peut déclarer certains contrôles web non applicables. En revanche, si elle utilise un service de messagerie professionnel, les questions liées à la sécurité email restent applicables.

### 7.7.4 Formule avec questions non applicables

```text
Score du domaine =
Somme(valeur × poids des questions applicables)
/
Somme(poids des questions applicables)
× 100
```

Un domaine avec trop peu de questions applicables doit être marqué « partiellement évalué » plutôt que présenté comme entièrement conforme.

## 7.8 Score par question

Pour chaque question applicable :

```text
Score question = Valeur de réponse × Poids de la question
```

Exemple :

```text
Valeur de réponse : 0,50
Poids de la question : 20
Score obtenu : 0,50 × 20 = 10 points
```

Les poids des questions sont exprimés relativement au domaine ou normalisés avant le calcul.

## 7.9 Score par domaine

Le score d’un domaine est calculé à partir des questions applicables.

```text
Score domaine =
Σ(valeur de réponse × poids de la question)
/
Σ(poids des questions applicables)
× 100
```

### Exemple

| Question | Valeur | Poids |
|---|---:|---:|
| MFA administrateur | 0 | 30 |
| Comptes individuels | 1 | 20 |
| Gestion des départs | 0,5 | 20 |
| Revue des accès | 1 | 30 |

```text
Score = (0×30 + 1×20 + 0,5×20 + 1×30) / 100 × 100
Score = 60/100
```

Le tableau de bord doit afficher les critères qui ont le plus contribué à la baisse du score.

## 7.10 Score technique

Le diagnostic technique est intégré dans les domaines concernés, notamment :

- sécurité email ;
- exposition web ;
- TLS et HTTPS ;
- DNS et DNSSEC.

Chaque contrôle technique est converti en résultat normalisé :

| Résultat technique | Valeur indicative |
|---|---:|
| Conforme | 1,00 |
| Partiellement conforme | 0,50 |
| Non conforme | 0,00 |
| Non vérifiable | 0,00 à 0,25 |
| Non applicable | Exclu |

Un contrôle non vérifiable ne doit pas être présenté comme une non-conformité certaine. Il doit réduire la confiance ou générer une action de vérification.

## 7.11 Score global

Le score global est calculé à partir des scores des domaines.

```text
Score global = Σ(score domaine × poids du domaine)
```

Avec les pondérations proposées :

```text
Score global =
Gouvernance × 10 %
+ Accès × 20 %
+ Postes × 15 %
+ Sauvegardes × 20 %
+ Données/cloud × 15 %
+ Email/web × 10 %
+ Sensibilisation/incidents × 10 %
```

Le résultat est arrondi à l’entier le plus proche, tout en conservant la valeur détaillée pour les comparaisons internes.

## 7.12 Garde-fous du score global

Une moyenne peut masquer un problème critique. CyberShield Local doit donc appliquer des garde-fous.

### Garde-fous recommandés

- risque critique non traité : avertissement visible sur le score ;
- absence de MFA administrateur : niveau global limité ou avertissement critique ;
- sauvegardes non testées pour un actif essentiel : avertissement prioritaire ;
- trop de réponses « Je ne sais pas » : confiance réduite ;
- questionnaire incomplet : score provisoire ;
- domaine technique non vérifié : score technique non calculé ;
- résultat technique ancien : score marqué comme obsolète.

Le garde-fou ne doit pas modifier silencieusement le score. Il doit afficher clairement la raison de l’avertissement.

## 7.13 Niveaux de maturité

| Score | Niveau | Description |
|---:|---|---|
| 0–29 | Critique | Mesures fondamentales absentes ou risques majeurs |
| 30–49 | Fragile | Protections incomplètes et actions urgentes nécessaires |
| 50–69 | Intermédiaire | Mesures présentes mais irrégulières ou incomplètes |
| 70–84 | Bon | Posture satisfaisante avec des améliorations à poursuivre |
| 85–100 | Avancé | Démarche structurée, suivie et régulièrement vérifiée |

### Interprétation

Le niveau de maturité décrit la qualité globale de la démarche, pas seulement le nombre de contrôles techniques conformes.

Une organisation peut avoir un site bien configuré mais une mauvaise gestion des comptes ou des sauvegardes. Elle ne doit donc pas obtenir un niveau avancé uniquement grâce à son domaine public.

## 7.14 Niveau de confiance

Le niveau de confiance est distinct du score.

| Niveau | Conditions indicatives |
|---|---|
| Élevé | Questionnaire complet et plusieurs éléments confirmés techniquement ou par des preuves |
| Moyen | Questionnaire suffisamment renseigné et contrôles partiels |
| Faible | Nombreuses réponses inconnues ou absence de preuves |
| Provisoire | Diagnostic incomplet, interrompu ou première évaluation en cours |

### Facteurs de confiance

- taux de réponses connues ;
- proportion de réponses accompagnées d’une preuve ;
- âge des résultats techniques ;
- taux de contrôles réussis ;
- cohérence entre déclarations et observations techniques ;
- nombre de risques en attente de confirmation.

## 7.15 Évolution du score dans le temps

### 7.15.1 Historique obligatoire

Chaque score doit conserver :

- la valeur ;
- la date et l’heure ;
- la version du modèle de scoring ;
- le périmètre évalué ;
- les réponses utilisées ;
- les résultats techniques utilisés ;
- les risques actifs ;
- le niveau de confiance.

### 7.15.2 Comparaison entre deux diagnostics

Le tableau de bord doit afficher :

- score précédent ;
- score actuel ;
- évolution en points ;
- évolution en pourcentage ;
- domaines améliorés ;
- domaines dégradés ;
- risques corrigés ;
- nouveaux risques ;
- actions ayant influencé le changement.

Exemple :

```text
Score précédent : 48/100
Score actuel : 63/100
Évolution : +15 points
Principales améliorations : MFA, DMARC et sauvegardes
Confiance : moyenne → élevée
```

### 7.15.3 Éviter les variations artificielles

Le score ne doit pas changer uniquement parce que :

- une question a été reformulée ;
- le périmètre a été modifié ;
- un contrôle temporairement indisponible a échoué ;
- le modèle de poids a été mis à jour.

Dans ces cas, la plateforme doit utiliser une version du modèle et signaler la rupture de comparabilité.

## 7.16 Versionnement du modèle

Chaque diagnostic est associé à une version :

```text
Scoring v1.0
Scoring v1.1
Scoring v2.0
```

### Modification mineure

Une modification mineure peut concerner :

- une correction de texte ;
- une amélioration d’explication ;
- une règle qui ne change pas le résultat historique.

### Modification majeure

Une modification majeure concerne :

- les poids des domaines ;
- les valeurs des réponses ;
- les seuils de maturité ;
- la définition des risques ;
- les règles de calcul.

Dans ce cas, les anciens scores doivent rester accessibles et un nouveau calcul peut être présenté séparément.

## 7.17 Recalcul du score

Le score est recalculé lorsqu’un événement significatif se produit :

- nouvelle soumission du questionnaire ;
- correction confirmée ;
- nouvelle analyse technique ;
- modification du périmètre ;
- validation ou réouverture d’un risque ;
- changement du modèle de scoring.

Le système doit conserver l’ancien résultat avant de publier le nouveau.

## 7.18 Exemple complet

Une organisation obtient les scores suivants :

| Domaine | Score | Poids | Contribution |
|---|---:|---:|---:|
| Gouvernance et actifs | 60 | 10 % | 6,0 |
| Identités et accès | 40 | 20 % | 8,0 |
| Postes et mises à jour | 70 | 15 % | 10,5 |
| Sauvegardes et continuité | 50 | 20 % | 10,0 |
| Données et cloud | 65 | 15 % | 9,75 |
| Email et exposition web | 80 | 10 % | 8,0 |
| Sensibilisation et incidents | 45 | 10 % | 4,5 |

```text
Score global = 6 + 8 + 10,5 + 10 + 9,75 + 8 + 4,5
Score global = 56,75 ≈ 57/100
```

Niveau : **Intermédiaire**.

Cependant, si le domaine « Identités et accès » contient un risque critique non traité, le tableau de bord doit afficher un avertissement explicite :

> « Score intermédiaire, mais présence d’un risque critique lié aux comptes administrateurs. »

## 7.19 Périmètre MVP

Le MVP doit inclure :

- six ou sept domaines ;
- poids configurables ;
- réponses Oui, Partiellement, Non, Je ne sais pas et Non applicable ;
- score par question ;
- score par domaine ;
- score global ;
- cinq niveaux de maturité ;
- indicateur de confiance ;
- avertissements pour les risques critiques ;
- historique des scores ;
- version du modèle de scoring ;
- comparaison entre deux diagnostics.

Les fonctions avancées, comme des modèles de scoring différents par secteur ou des simulations prédictives, pourront être ajoutées après validation du modèle initial.

## 7.20 Recommandation de gouvernance

Les poids et les seuils ne doivent pas être considérés comme définitifs dès le premier développement. Ils devront être testés sur plusieurs organisations et ajustés en fonction de :

- la compréhension des utilisateurs ;
- la cohérence des résultats ;
- la capacité à prioriser les vrais risques ;
- la différence entre petites structures et organisations plus complexes ;
- l’avis de professionnels de la cybersécurité.

La priorité est de construire un score **compréhensible et utile à la décision**, plutôt qu’un score artificiellement précis.
