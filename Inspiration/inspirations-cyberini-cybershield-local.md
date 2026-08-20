# Inspirations Cyberini pour CyberShield Local

> **Version :** 1.0  
> **Date :** 20 août 2026

## 1. Objectif du document

Ce document identifie les mécanismes, expériences utilisateur et choix de contenu dont CyberShield Local peut s’inspirer à partir de Cyberini.

L’objectif n’est pas de reproduire les contenus, les simulateurs, le design, les textes ou la marque de Cyberini. CyberShield Local doit construire sa propre identité, ses propres parcours et ses propres ressources.

L’idée centrale est la suivante :

> **Cyberini rend la cybersécurité concrète par l’apprentissage interactif. CyberShield Local doit utiliser cet apprentissage pour aider une organisation à réduire les risques identifiés dans son propre diagnostic.**

Cyberini propose notamment des quiz, tests, simulateurs et outils gratuits sur les arnaques, la vie privée, les mots de passe, l’IA et d’autres sujets liés à la cybersécurité. [web:127]

## 2. Positionnement comparé

| Cyberini | CyberShield Local |
|---|---|
| Plateforme d’apprentissage et de sensibilisation | Plateforme de diagnostic, gestion des risques et pilotage cyber |
| Contenus destinés à comprendre les risques cyber | Contenus associés à des risques réellement détectés dans une organisation |
| Quiz, simulateurs et ressources pédagogiques | Questionnaire, diagnostic technique, risques, actions, vérification et apprentissage ciblé |
| Parcours pouvant être explorés librement | Parcours guidé selon le rôle et les priorités de l’organisation |
| Sensibilisation générale | Sensibilisation contextualisée et mesurable |

CyberShield Local doit donc traiter la sensibilisation comme un levier de réduction du risque, et non comme un simple catalogue de cours.

## 3. Inspirations principales

### 3.1 Apprendre par l’interaction

Cyberini privilégie les quiz, tests, simulateurs et outils interactifs. Cette approche est plus concrète qu’un long document ou une formation uniquement théorique. [web:127]

#### À reprendre

- scénarios courts ;
- choix concrets à faire ;
- feedback immédiat ;
- explication de la bonne réponse ;
- mise en évidence des indices importants ;
- résultat final simple ;
- possibilité de recommencer.

#### Adaptation CyberShield Local

Les exercices doivent être associés à une faiblesse précise détectée dans l’organisation.

```text
Risque détecté
      ↓
Module de sensibilisation ciblé
      ↓
Quiz ou simulation
      ↓
Action concrète
      ↓
Vérification
      ↓
Réduction possible du risque résiduel
```

### 3.2 Micro-modules courts

Les contenus de sensibilisation doivent être courts, accessibles et immédiatement utiles.

#### Format recommandé

- durée : 3 à 7 minutes ;
- un seul objectif pédagogique ;
- une situation réaliste ;
- trois à cinq interactions ;
- un mini-quiz ;
- une action finale à appliquer.

#### Exemple

```text
Module : Identifier un email de phishing
Durée : 5 minutes
Objectif : repérer les signaux de fraude dans un email professionnel
Exercice : analyser trois emails
Quiz : trois questions
Action : signaler un email suspect selon la procédure interne
```

### 3.3 Feedback immédiat et non culpabilisant

Les utilisateurs doivent comprendre leur erreur sans être humiliés ni inquiétés inutilement.

#### À appliquer

- expliquer pourquoi une réponse est risquée ;
- afficher l’indice qui devait attirer l’attention ;
- proposer le bon réflexe ;
- éviter les formulations culpabilisantes ;
- valoriser les progrès et la complétion.

#### Exemple de message

```text
Attention : le lien affiché ressemble à Microsoft, mais le domaine réel est différent.
Bon réflexe : ne cliquez pas, signalez le message à votre équipe informatique.
```

### 3.4 Accessibilité sans jargon

Cyberini présente des sujets techniques de manière compréhensible pour un public large. CyberShield Local doit appliquer le même principe aux dirigeants, employés et petites organisations.

#### À appliquer

- vocabulaire simple ;
- phrases courtes ;
- exemples de situations réelles ;
- définition des termes techniques ;
- détails techniques accessibles uniquement si nécessaire ;
- recommandations adaptées au rôle de l’utilisateur.

#### Exemple

Au lieu d’afficher uniquement :

```text
DMARC absent
```

Afficher :

```text
Votre domaine ne publie pas de règle claire pour empêcher l’usurpation de vos emails.
Un fraudeur pourrait imiter votre adresse pour tromper vos clients ou partenaires.
```

## 4. Simulateurs à adapter

Cyberini aborde notamment le phishing, les mots de passe, la vie privée, l’IA, certaines failles web et les conséquences d’une fuite de comptes. [web:127]

CyberShield Local peut s’inspirer de cette variété, mais doit privilégier les simulations défensives utiles aux petites organisations.

### 4.1 Simulateur de phishing

#### Scénario

Un employé reçoit plusieurs messages :

- une facture d’un fournisseur ;
- une demande urgente prétendument envoyée par le dirigeant ;
- une invitation Microsoft 365 ;
- un lien de réinitialisation de mot de passe ;
- un message légitime.

#### Interactions

L’utilisateur choisit :

```text
[Signaler comme suspect]
[Ouvrir]
[Supprimer]
[Je ne sais pas]
```

#### Résultat attendu

- identifier les signaux d’arnaque ;
- connaître la procédure de signalement ;
- renforcer le module de sensibilisation si le risque de phishing est élevé.

### 4.2 Simulateur de mots de passe et MFA

#### Scénario

Un mot de passe réutilisé est compromis dans une fuite externe. Un attaquant tente ensuite d’accéder à la messagerie professionnelle et aux outils internes.

#### Notions à faire comprendre

- risques de réutilisation des mots de passe ;
- intérêt d’un gestionnaire de mots de passe ;
- rôle du MFA ;
- importance de sécuriser les méthodes de récupération ;
- distinction entre compte standard et compte administrateur.

#### Déclencheur recommandé

Ce module est recommandé lorsque :

- le MFA est absent ou partiel ;
- les mots de passe ne sont pas gérés par un outil ;
- les comptes administrateurs ne sont pas séparés ;
- le questionnaire révèle une gestion insuffisante des accès.

### 4.3 Simulateur d’utilisation sûre de l’IA

#### Scénario

Un employé veut utiliser un assistant IA pour résumer des CV, une liste de clients, un contrat ou un document interne.

#### Objectif

Faire distinguer :

- données publiques ;
- données internes ;
- données personnelles ;
- données sensibles ;
- données à ne pas transmettre dans un outil non autorisé.

#### Déclencheur recommandé

Le module est recommandé lorsqu’il n’existe pas de politique d’usage de l’IA ou que l’organisation traite des CV, des données clients ou des documents sensibles.

### 4.4 Simulateur de sauvegarde et ransomware

#### Scénario

Un ordinateur ne peut plus ouvrir ses fichiers et affiche une demande de rançon.

#### Objectif

Faire appliquer la bonne séquence :

```text
Isoler l’équipement
      ↓
Ne pas supprimer les preuves
      ↓
Alerter le responsable
      ↓
Vérifier les sauvegardes
      ↓
Suivre la procédure d’incident
```

#### Déclencheur recommandé

Le module est recommandé lorsque :

- les sauvegardes ne sont pas testées ;
- aucune procédure d’incident n’existe ;
- les employés ne savent pas à qui signaler un incident.

### 4.5 Simulateur de partage de fichiers

#### Scénario

Un utilisateur doit envoyer un document contenant des informations sensibles à un partenaire.

#### Choix possibles

- lien public sans expiration ;
- pièce jointe non chiffrée ;
- espace sécurisé avec accès nominatif ;
- stockage personnel non autorisé ;
- envoi via un canal validé.

#### Objectif

Faire comprendre les notions de moindre privilège, de partage limité dans le temps et de contrôle des accès.

## 5. Ressources contextualisées

Cyberini organise une partie de son offre autour de guides, ressources, MOOC et outils gratuits. [web:128]

CyberShield Local peut créer un espace appelé :

> **Ressources recommandées pour votre organisation**

Cet espace ne doit pas être un simple blog généraliste. Les contenus doivent être proposés selon les risques ouverts, le rôle de l’utilisateur et les outils utilisés par l’organisation.

### Exemple de personnalisation

```text
Risque détecté : MFA absent pour les administrateurs

À comprendre
- Pourquoi le MFA protège vos comptes

À faire
- Activer le MFA pour tous les comptes administrateurs
- Vérifier les méthodes de récupération

À consulter
- Guide correspondant à votre fournisseur de messagerie

À former
- Module de 5 minutes : protéger son compte professionnel
```

### Formats recommandés

- fiches pratiques de deux minutes ;
- checklists ;
- mini-vidéos ;
- quiz ;
- modèles de procédures ;
- modèles de charte informatique ;
- guides par outil ;
- ressources institutionnelles externes vérifiées.

## 6. Générateurs de documents

Cyberini propose notamment un générateur de charte informatique personnalisée. [web:128]

Cette idée peut inspirer une fonctionnalité V2 ou V3 de CyberShield Local.

### Documents potentiellement générables

| Problème détecté | Document proposé |
|---|---|
| Absence de règles internes | Charte informatique personnalisable |
| Aucune procédure d’incident | Plan de réponse à incident simplifié |
| Sauvegardes mal documentées | Politique de sauvegarde |
| Comptes mal gérés | Procédure d’arrivée et de départ des utilisateurs |
| Utilisation d’IA non encadrée | Politique d’utilisation responsable de l’IA |
| Données personnelles | Checklist de protection des données et RGPD |

### Règle importante

Chaque document généré doit :

- être présenté comme un modèle à adapter ;
- être revu par un responsable ;
- préciser ses limites ;
- ne pas être présenté comme un conseil juridique définitif ;
- être versionné et rattaché à l’organisation.

## 7. Segmentation par rôle

Cyberini présente des ressources autour des métiers de la cybersécurité, du code et de l’IA. [web:130]

CyberShield Local peut s’inspirer de cette logique de segmentation, mais l’adapter aux rôles internes d’une petite organisation.

| Rôle | Informations prioritaires |
|---|---|
| Dirigeant | Score, risques prioritaires, effort estimé, rapport et décisions |
| Responsable informatique | Contrôles techniques, domaines, tâches et vérifications |
| Responsable sécurité | Risques, échéances, risque résiduel, indicateurs et rapports |
| Employé | Micro-modules, quiz, règles internes et signalement |
| Consultant | Résultats autorisés, commentaires, plan d’action et rapports |

Cette segmentation évite de montrer des détails DNSSEC à un employé ou un quiz de phishing à la place d’une configuration DMARC pour un administrateur informatique.

## 8. Gamification mesurée

Cyberini montre l’intérêt d’une expérience plus engageante que la lecture passive. CyberShield Local peut reprendre ce principe avec modération.

### Mécaniques adaptées

- barre de progression ;
- score de quiz ;
- badge de complétion ;
- rappel de formation ;
- objectif d’équipe ;
- taux de complétion global anonymisé ;
- mise en valeur des améliorations de score après correction.

### À éviter

- classement public des employés ;
- gamification punitive ;
- score individuel exposé au dirigeant sans politique claire ;
- pression excessive ;
- promesse qu’un badge garantit la sécurité.

La sensibilisation doit être pédagogique, non punitive.

## 9. Ce qu’il ne faut pas reproduire

CyberShield Local ne doit pas devenir une plateforme générale de formation cyber ou un laboratoire de pentest.

Ne pas intégrer dans le MVP :

- un catalogue massif de cours ;
- un MOOC long ;
- des simulateurs de failles offensives ;
- des laboratoires XSS ou SQL injection pour les employés ;
- des exercices de terminal ;
- des tests de mots de passe réels ;
- des simulations de phishing sans règles claires ;
- la collecte de mots de passe, secrets ou données clients ;
- des contenus copiés depuis Cyberini.

Les simulations de failles web ou les environnements de pratique peuvent être utiles pour former des développeurs et pentesters, mais ils ne correspondent pas au besoin principal de CyberShield Local : le pilotage cyber d’une petite organisation.

## 10. Intégration au périmètre produit

### MVP

La sensibilisation peut rester volontairement légère :

- liens vers des ressources institutionnelles ;
- une fiche explicative pour chaque risque ;
- une checklist associée aux actions prioritaires ;
- un premier quiz phishing ou MFA facultatif.

### Version 2

- catalogue de micro-modules ;
- quiz par risque ;
- suivi de complétion ;
- recommandations de formation par rôle ;
- rappels ;
- tableau de bord simplifié de sensibilisation.

### Version 3

- simulateurs interactifs plus complets ;
- générateur de documents ;
- parcours sectoriels ;
- contenus multilingues ;
- personnalisation selon les outils de l’organisation ;
- intégration à la gestion du risque résiduel.

## 11. Valeur ajoutée finale

La valeur ajoutée de CyberShield Local par rapport à une plateforme de sensibilisation généraliste est la personnalisation fondée sur le diagnostic.

```text
Questionnaire + diagnostic technique
              ↓
Risques prioritaires contextualisés
              ↓
Recommandations
              ↓
Actions techniques et organisationnelles
              ↓
Micro-formations adaptées au rôle et au risque
              ↓
Quiz et preuve de complétion
              ↓
Vérification de la correction
              ↓
Mise à jour du risque résiduel et du score
```

> **CyberShield Local ne se contente pas d’apprendre aux utilisateurs à être plus vigilants. Il leur indique quoi apprendre, pourquoi, puis vérifie que l’organisation a réellement réduit son risque.**

## 12. Inspirations à analyser avant conception

Avant de concevoir la partie sensibilisation de CyberShield Local, analyser chez Cyberini :

- la structure des simulateurs ;
- la durée des exercices ;
- le ton employé ;
- le feedback après une mauvaise réponse ;
- la navigation entre ressources ;
- le niveau de détail technique ;
- la présentation des ressources gratuites ;
- la structure des contenus par sujet et par métier.

Ressources analysées :

- [Simulateurs Cybersécurité Interactifs — Cyberini](https://cyberini.com/simulateurs-cybersecurite-interactifs/)
- [Guides et Ressources — Cyberini](https://cyberini.com/ressources/)
- [Blog Cyberini](https://cyberini.com/blog/)
- [Métiers de la cybersécurité, du code et de l’IA — Cyberini](https://cyberini.com/metiers/)
