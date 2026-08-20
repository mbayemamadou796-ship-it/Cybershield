# 4. Fonctionnement du diagnostic — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 4.1 Objectif du diagnostic

Le diagnostic CyberShield Local combine deux sources d’information :

1. un questionnaire de maturité rempli par l’organisation ;
2. un diagnostic technique passif réalisé sur les domaines autorisés.

Le questionnaire évalue les pratiques internes qui ne sont pas visibles depuis Internet. Le diagnostic technique vérifie certaines configurations publiques. La combinaison des deux permet d’obtenir une vision plus complète, sans prétendre remplacer un audit de sécurité professionnel.

Le résultat du diagnostic doit répondre à quatre questions :

- Quels sont les principaux risques de l’organisation ?
- Quelle est leur priorité ?
- Quelles actions faut-il réaliser en premier ?
- Comment vérifier que la situation s’améliore ?

## 4.2 Structure générale du diagnostic

Le processus complet est le suivant :

```text
Définition de l’organisation et du périmètre
                    ↓
Questionnaire de maturité
                    ↓
Évaluation des réponses
                    ↓
Identification des risques
                    ↓
Diagnostic technique passif
                    ↓
Corrélation des résultats
                    ↓
Pondération des risques
                    ↓
Calcul du score
                    ↓
Génération des recommandations
                    ↓
Plan d’action et suivi
```

## 4.3 Domaines évalués

Le questionnaire est organisé en domaines afin d’éviter une liste désordonnée de questions.

| Domaine | Objectif | Pondération indicative |
|---|---|---:|
| Gouvernance et responsabilités | Savoir qui pilote la sécurité et les actifs | 10 % |
| Identités et accès | Réduire les compromissions de comptes | 20 % |
| Postes et mises à jour | Limiter les vulnérabilités courantes | 15 % |
| Sauvegardes et restauration | Garantir la continuité après un incident | 20 % |
| Données et services cloud | Protéger les informations sensibles | 15 % |
| Sensibilisation | Réduire les erreurs humaines | 10 % |
| Gestion des incidents | Réagir rapidement et conserver les preuves | 10 % |

Ces pondérations sont initiales et devront être validées auprès de plusieurs organisations cibles.

## 4.4 Questions à poser

### 4.4.1 Principes de rédaction

Chaque question doit être :

- compréhensible par une personne non spécialiste ;
- liée à une mesure de sécurité concrète ;
- formulée sans ambiguïté ;
- indépendante des autres questions ;
- associée à une preuve ou une méthode de vérification lorsque cela est possible ;
- suffisamment courte pour être répondue rapidement.

Il faut éviter les questions trop générales comme :

> « Votre organisation est-elle correctement sécurisée ? »

Il faut préférer une question vérifiable comme :

> « L’authentification multifacteur est-elle activée pour les comptes administrateurs ? »

### 4.4.2 Réponses possibles

Chaque question utilise une liste de réponses contrôlées :

- **Oui** : la mesure est appliquée et connue ;
- **Partiellement** : la mesure est appliquée seulement à une partie du périmètre ;
- **Non** : la mesure n’est pas appliquée ;
- **Inconnu** : l’organisation ne sait pas répondre ;
- **Non applicable** : la question ne concerne pas l’organisation.

La réponse « Inconnu » ne doit jamais être considérée automatiquement comme conforme. Elle indique un manque de visibilité et doit souvent générer une action de vérification.

### 4.4.3 Questions de gouvernance

- Un responsable de la cybersécurité est-il désigné ?
- Les actifs numériques importants sont-ils recensés ?
- Les données sensibles sont-elles identifiées ?
- Les responsabilités en cas d’incident sont-elles définies ?
- Les fournisseurs critiques sont-ils connus et évalués ?

### 4.4.4 Questions sur les identités et les accès

- L’authentification multifacteur est-elle activée pour les comptes administrateurs ?
- L’authentification multifacteur est-elle activée pour les comptes des employés ?
- Chaque utilisateur possède-t-il un compte individuel ?
- Les comptes des anciens employés sont-ils désactivés rapidement ?
- Les droits sont-ils limités selon les responsabilités ?
- Les comptes administrateurs sont-ils séparés des comptes ordinaires ?
- Les sessions et accès sont-ils régulièrement vérifiés ?
- Un gestionnaire de mots de passe est-il utilisé ?

### 4.4.5 Questions sur les postes et les mises à jour

- Les systèmes d’exploitation sont-ils régulièrement mis à jour ?
- Les applications importantes sont-elles mises à jour ?
- Les postes sont-ils protégés par une solution de sécurité ?
- Les employés peuvent-ils installer librement des logiciels ?
- Les ordinateurs portables sont-ils chiffrés ?
- Les équipements perdus ou volés peuvent-ils être bloqués ?

### 4.4.6 Questions sur les sauvegardes

- Les données importantes sont-elles sauvegardées régulièrement ?
- Les sauvegardes sont-elles séparées du système principal ?
- Une copie hors ligne ou immuable existe-t-elle ?
- Les restaurations sont-elles testées ?
- Les sauvegardes sont-elles protégées par des comptes distincts ?
- Les durées de conservation sont-elles définies ?

### 4.4.7 Questions sur les données et le cloud

- Les services cloud utilisés par l’organisation sont-ils recensés ?
- Les accès aux services cloud sont-ils protégés par MFA ?
- Les données sensibles sont-elles partagées selon des règles définies ?
- Les permissions des espaces de stockage sont-elles contrôlées ?
- Les clés API et secrets sont-ils stockés hors du code source ?
- Les données sont-elles supprimées lorsqu’elles ne sont plus nécessaires ?

### 4.4.8 Questions sur la sensibilisation

- Les employés suivent-ils une formation cyber ?
- Savent-ils reconnaître un message de phishing ?
- Connaissent-ils la procédure de signalement ?
- Les nouveaux employés sont-ils sensibilisés à leur arrivée ?
- Des rappels sont-ils organisés régulièrement ?

### 4.4.9 Questions sur les incidents

- Une procédure de réaction à incident existe-t-elle ?
- Les coordonnées des personnes à contacter sont-elles disponibles ?
- Les journaux utiles sont-ils conservés ?
- Les employés savent-ils quoi faire en cas de compte compromis ?
- Les sauvegardes et la restauration ont-elles été testées après un incident simulé ?
- Les incidents passés font-ils l’objet d’un retour d’expérience ?

## 4.5 Évaluation des réponses

### 4.5.1 Valeur de conformité

Une valeur de conformité peut être attribuée à chaque réponse :

| Réponse | Valeur indicative | Interprétation |
|---|---:|---|
| Oui | 1,00 | Mesure appliquée |
| Partiellement | 0,50 | Mesure incomplète |
| Non | 0,00 | Mesure absente |
| Inconnu | 0,00 à 0,25 | Visibilité insuffisante |
| Non applicable | Exclue | Non prise en compte |

La valeur « Inconnu » peut être fixée à 0 dans les domaines critiques, comme les accès et les sauvegardes. Dans tous les cas, elle doit pouvoir créer un risque de vérification.

### 4.5.2 Preuves associées

Une réponse positive peut être accompagnée d’une preuve facultative ou obligatoire selon la criticité :

- capture de configuration ;
- procédure interne ;
- date du dernier test de restauration ;
- référence du fournisseur ;
- ticket de maintenance ;
- commentaire du responsable.

La plateforme ne doit pas exiger l’envoi de secrets, de mots de passe, de clés API ou de données personnelles inutiles.

### 4.5.3 Confiance dans la réponse

Le système peut associer un niveau de confiance :

- **élevé** : réponse confirmée par un contrôle technique ou une preuve ;
- **moyen** : réponse donnée par un responsable identifié ;
- **faible** : réponse déclarative sans preuve ;
- **inconnu** : absence d’information suffisante.

Le niveau de confiance ne remplace pas la note de conformité. Il indique simplement la qualité de l’information disponible.

## 4.6 Association entre réponses et risques

Chaque question doit être reliée à un ou plusieurs risques prédéfinis dans une bibliothèque de risques.

### Exemple de correspondance

| Question | Réponse problématique | Risque associé | Gravité initiale |
|---|---|---|---|
| MFA activé pour les administrateurs ? | Non | Compromission d’un compte privilégié | Critique |
| Sauvegardes testées ? | Non ou Inconnu | Restauration impossible après incident | Critique |
| Comptes des anciens employés désactivés ? | Non | Accès non autorisé persistant | Élevée |
| Formation phishing réalisée ? | Non | Probabilité accrue d’hameçonnage réussi | Moyenne |
| Procédure d’incident disponible ? | Non | Réaction lente et désorganisée | Élevée |
| Secrets stockés hors du code ? | Non | Exposition de clés ou identifiants | Critique |

### Structure d’un risque

Chaque risque contient :

- un identifiant unique ;
- un titre ;
- une description ;
- une catégorie ;
- les questions déclenchantes ;
- les contrôles techniques associés ;
- la gravité ;
- la probabilité ;
- l’impact ;
- les recommandations ;
- les conditions de clôture.

## 4.7 Pondération des risques

### 4.7.1 Critères

La priorité d’un risque est déterminée par plusieurs critères :

- **gravité** : importance de la faiblesse ;
- **probabilité** : chance que le risque se réalise ;
- **impact** : conséquences pour l’organisation ;
- **exposition** : actif accessible depuis Internet ou non ;
- **criticité de l’actif** : importance de l’actif pour l’activité ;
- **effort de correction** : temps et ressources nécessaires.

### 4.7.2 Calcul indicatif

Une formule initiale peut être définie ainsi :

```text
Risque brut = Gravité × Probabilité × Impact × Exposition
```

Chaque critère peut être évalué sur une échelle de 1 à 5. Le résultat est ensuite converti en niveau :

| Score indicatif | Niveau |
|---:|---|
| 1–20 | Faible |
| 21–45 | Modéré |
| 46–75 | Élevé |
| 76–625 | Critique |

Cette formule est un modèle de départ. Elle devra être testée avec des cas réels afin d’éviter des résultats contre-intuitifs.

### 4.7.3 Ajustements

Le niveau peut être augmenté lorsque :

- l’actif est directement exposé sur Internet ;
- des données personnelles ou financières sont concernées ;
- un compte administrateur est impliqué ;
- une sauvegarde n’a jamais été testée ;
- plusieurs réponses indiquent le même problème ;
- une faiblesse technique confirme une réponse déclarative.

Le niveau peut être diminué uniquement lorsque l’organisation fournit une mesure compensatoire documentée et validée.

## 4.8 Calcul du score de maturité

### 4.8.1 Score par question

Pour chaque question, le score obtenu est calculé ainsi :

```text
Score question = Valeur de conformité × Poids de la question
```

Les questions « non applicables » sont retirées du dénominateur afin de ne pas pénaliser artificiellement l’organisation.

### 4.8.2 Score par domaine

```text
Score domaine =
Somme des scores des questions du domaine /
Somme des poids des questions applicables
× 100
```

### 4.8.3 Score global

```text
Score global =
Somme des scores de domaine × poids des domaines
```

Le score est limité à une valeur comprise entre 0 et 100.

### 4.8.4 Garde-fous

Un score moyen ne doit pas masquer un risque critique. Il est donc recommandé d’ajouter des garde-fous :

- présence d’un risque critique : niveau global limité à « Fragile » ou avertissement visible ;
- absence de sauvegarde testée : avertissement prioritaire ;
- absence de MFA sur les comptes administrateurs : avertissement critique ;
- réponses « Inconnu » nombreuses : niveau de confiance réduit ;
- diagnostic incomplet : score affiché comme provisoire.

Le score doit toujours être accompagné de ses limites et de sa date de calcul.

## 4.9 Génération des recommandations

### 4.9.1 Principe

Une recommandation est générée lorsqu’une réponse, un résultat technique ou une combinaison de signaux indique un écart de sécurité.

```text
Signal détecté
      ↓
Risque identifié
      ↓
Priorité calculée
      ↓
Recommandation associée
      ↓
Tâche proposée dans le plan d’action
```

### 4.9.2 Contenu d’une recommandation

Chaque recommandation doit préciser :

- le problème détecté ;
- la raison de son importance ;
- les étapes de correction ;
- le responsable suggéré ;
- la difficulté ;
- le temps estimé ;
- les dépendances éventuelles ;
- la méthode de vérification ;
- les ressources utiles.

### 4.9.3 Priorisation des recommandations

Les recommandations sont classées selon :

1. impact élevé et effort faible ;
2. risques critiques nécessitant une action immédiate ;
3. risques élevés nécessitant une planification rapide ;
4. améliorations importantes mais non urgentes ;
5. optimisations avancées.

### 4.9.4 Exemple

**Signal :** MFA absent sur les comptes administrateurs.  
**Risque :** compromission d’un compte privilégié.  
**Priorité :** critique.  
**Recommandation :** activer le MFA pour tous les comptes administrateurs, vérifier les méthodes de récupération et conserver un compte de secours protégé.  
**Vérification :** confirmer la politique MFA et vérifier les comptes concernés.

Les recommandations doivent rester prescriptives mais prudentes. L’application ne doit pas modifier automatiquement une configuration critique sans validation humaine.

## 4.10 Complémentarité entre questionnaire et diagnostic technique

### 4.10.1 Ce que révèle le questionnaire

Le questionnaire permet d’évaluer :

- les procédures internes ;
- les responsabilités ;
- les pratiques de sauvegarde ;
- la sensibilisation ;
- la gestion des fournisseurs ;
- la réaction aux incidents ;
- les pratiques cloud non visibles publiquement.

### 4.10.2 Ce que révèle le diagnostic technique

Le diagnostic technique passif permet de vérifier certains éléments observables depuis l’extérieur :

- configuration DNS ;
- protection du domaine email ;
- certificat TLS ;
- redirection HTTPS ;
- en-têtes de sécurité ;
- exposition publique de certains services ou sous-domaines.

### 4.10.3 Corrélation des résultats

La plateforme doit comparer les deux sources.

| Questionnaire | Technique | Interprétation |
|---|---|---|
| Oui | Conforme | Mesure déclarée et partiellement confirmée |
| Oui | Non conforme | Réponse à vérifier ou périmètre mal défini |
| Non | Non conforme | Risque confirmé par deux sources |
| Non | Conforme | Mesure interne absente malgré une configuration publique correcte |
| Inconnu | Conforme | Contrôle technique positif, mais gouvernance à vérifier |
| Inconnu | Non conforme | Risque nécessitant une vérification prioritaire |

### Exemple 1 : DMARC

Le questionnaire demande si la protection des emails est configurée. Le diagnostic technique vérifie la présence et la politique DMARC dans le DNS.

- Réponse « Oui » et DMARC conforme : confiance renforcée.
- Réponse « Oui » et DMARC absent : la réponse doit être vérifiée.
- Réponse « Non » et DMARC absent : risque confirmé.
- Réponse « Inconnu » et DMARC présent : la configuration existe, mais les responsabilités doivent être clarifiées.

### Exemple 2 : sauvegardes

Le diagnostic technique ne peut pas confirmer qu’une sauvegarde interne est restaurable. Le questionnaire reste donc la source principale, mais une preuve comme la date du dernier test de restauration peut augmenter le niveau de confiance.

### Exemple 3 : MFA

Un contrôle public ne permet généralement pas de confirmer toute la configuration MFA d’une organisation. La réponse du responsable et les preuves internes restent nécessaires. Le diagnostic technique ne doit pas présenter une absence de preuve comme une absence certaine de MFA.

## 4.11 Score de confiance du diagnostic

Le score de maturité et la confiance dans les données doivent être affichés séparément.

### Niveau de confiance

- **Élevé** : données confirmées par plusieurs sources ;
- **Moyen** : questionnaire complété et contrôles partiels ;
- **Faible** : nombreuses réponses inconnues ou diagnostic incomplet ;
- **Provisoire** : analyse interrompue ou organisation nouvellement créée.

Exemple d’affichage :

```text
Score de sécurité : 62/100
Niveau : Intermédiaire
Confiance dans le diagnostic : Moyenne
Dernière mise à jour : 13 août 2026
```

## 4.12 Exemple de résultat complet

Une organisation répond :

- MFA administrateur : Non ;
- sauvegardes régulières : Oui ;
- tests de restauration : Inconnu ;
- formation phishing : Partiellement ;
- procédure incident : Non.

Le diagnostic technique détecte :

- HTTPS : conforme ;
- certificat TLS : valide ;
- SPF : présent ;
- DMARC : absent.

La plateforme génère alors :

1. risque critique : comptes administrateurs insuffisamment protégés ;
2. risque critique ou élevé : capacité de restauration non démontrée ;
3. risque élevé : absence de procédure de réponse à incident ;
4. risque élevé : politique DMARC absente ;
5. risque moyen : sensibilisation incomplète.

Le rapport ne doit pas uniquement afficher un score. Il doit montrer que les risques les plus importants concernent les accès, la continuité d’activité et la capacité de réaction.

## 4.13 Version MVP du diagnostic

La première version doit rester simple et maîtrisable.

### Questionnaire MVP

- 25 à 30 questions ;
- six ou sept domaines ;
- cinq réponses contrôlées ;
- une recommandation associée à chaque écart important ;
- calcul du score par domaine et du score global.

### Diagnostic technique MVP

- HTTPS ;
- certificat TLS ;
- SPF ;
- DMARC ;
- quelques en-têtes HTTP ;
- date de dernière analyse ;
- statut de vérification du domaine.

### Sorties MVP

- score global ;
- scores par domaine ;
- risques prioritaires ;
- recommandations ;
- plan d’action ;
- rapport PDF ;
- historique du score.

## 4.14 Règles de qualité et limites

- Le score doit être explicable.
- Chaque risque doit être relié à une réponse ou à une preuve.
- Les résultats techniques doivent afficher leur date de collecte.
- Les contrôles doivent être limités aux domaines autorisés.
- Les faux positifs doivent pouvoir être signalés.
- Les recommandations doivent être revues régulièrement.
- Les données sensibles doivent être minimisées.
- Le diagnostic doit préciser qu’il ne garantit pas l’absence de vulnérabilité.
- Une analyse incomplète doit être présentée comme provisoire.
