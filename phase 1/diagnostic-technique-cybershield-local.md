# 5. Diagnostic technique — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 5.1 Objectif

Le diagnostic technique de CyberShield Local vérifie certaines configurations visibles publiquement sur les domaines autorisés par l’organisation.

Il s’agit d’un diagnostic **passif, limité et non intrusif**. Il ne réalise pas de pentest, n’exploite aucune vulnérabilité et ne doit pas perturber le système analysé.

Le diagnostic technique complète le questionnaire de maturité :

- le questionnaire évalue les pratiques internes ;
- les contrôles techniques vérifient certains éléments observables depuis Internet ;
- la corrélation des deux sources améliore la pertinence des risques et recommandations.

## 5.2 Principes d’autorisation

Avant toute analyse, l’organisation doit démontrer qu’elle contrôle le domaine ou qu’elle possède une autorisation explicite.

### Méthodes possibles de vérification

- ajout d’un enregistrement TXT dans le DNS ;
- dépôt d’un fichier de vérification sur le site ;
- vérification par email sur une adresse administrative du domaine ;
- validation par un administrateur déjà associé à l’organisation.

### Règles obligatoires

- aucun domaine non vérifié ne peut être analysé ;
- l’utilisateur doit accepter le périmètre et les conditions du diagnostic ;
- chaque analyse est associée à une organisation et à un utilisateur ;
- les contrôles sont limités aux domaines explicitement autorisés ;
- l’utilisateur peut retirer son domaine à tout moment ;
- toutes les analyses et modifications de périmètre sont journalisées.

## 5.3 Classification des contrôles

| Catégorie | Description | Niveau de risque |
|---|---|---|
| Contrôle DNS | Lecture d’enregistrements publics | Faible |
| Contrôle email | Vérification SPF, DKIM et DMARC | Faible |
| Contrôle TLS/HTTPS | Connexion et lecture de configuration publique | Faible à modéré |
| Informations publiques | Métadonnées visibles sans authentification | Faible à modéré |
| Scan de ports | Non inclus dans le MVP | Élevé si mal maîtrisé |
| Détection de vulnérabilités | Non incluse dans le MVP | Élevé |
| Exploitation | Strictement interdite | Critique |

## 5.4 Contrôle DNS général

### Objectif

Vérifier que le domaine possède une configuration DNS cohérente et identifier certains signaux de risque.

### Vérifications autorisées

- résolution du domaine principal ;
- enregistrements A et AAAA ;
- enregistrements CNAME ;
- enregistrements MX ;
- enregistrements NS ;
- enregistrement SOA ;
- enregistrements TXT ;
- durée de vie TTL ;
- cohérence élémentaire des réponses DNS ;
- détection de configurations manifestement incohérentes.

### Informations à conserver

- type d’enregistrement ;
- valeur normalisée ;
- fournisseur ou serveur DNS visible ;
- date et heure du contrôle ;
- résultat du contrôle ;
- message d’erreur éventuel.

Les valeurs contenant des secrets potentiels ne doivent pas être conservées inutilement. Les enregistrements TXT doivent être traités avec prudence, car ils peuvent contenir des informations internes.

### Résultats possibles

- conforme ;
- non conforme ;
- inconnu ;
- non applicable ;
- erreur temporaire ;
- analyse incomplète.

## 5.5 Contrôle SPF

### Objectif

Vérifier si le domaine définit les serveurs autorisés à envoyer des emails pour son compte.

### Vérifications autorisées

- présence d’un enregistrement SPF ;
- unicité de l’enregistrement SPF ;
- présence d’un mécanisme final ;
- utilisation d’une politique permissive ;
- syntaxe élémentaire ;
- nombre et structure des inclusions ;
- présence éventuelle d’éléments obsolètes ou incohérents ;
- risque de dépassement des limites de résolution DNS.

### Exemple de résultats

- SPF absent ;
- plusieurs enregistrements SPF ;
- SPF présent mais permissif ;
- SPF syntaxiquement incorrect ;
- SPF présent et cohérent ;
- résultat impossible à confirmer.

### Limites

La présence d’un SPF ne prouve pas que tous les systèmes d’envoi sont correctement configurés. Le résultat doit être présenté comme un contrôle de configuration publique, pas comme une garantie contre l’usurpation d’identité.

## 5.6 Contrôle DKIM

### Objectif

Vérifier la présence d’une signature DKIM lorsqu’un sélecteur connu ou fourni par l’organisation est disponible.

### Vérifications autorisées

- lecture d’un enregistrement DKIM pour un sélecteur autorisé ;
- validation de la syntaxe de la clé publique ;
- identification d’un enregistrement manifestement invalide ;
- contrôle de la présence d’une clé publique ;
- comparaison avec les sélecteurs déclarés par l’organisation.

### Limites importantes

DKIM utilise des sélecteurs qui ne sont pas toujours publiquement connus. CyberShield Local ne doit donc pas prétendre détecter tous les sélecteurs existants.

Le résultat peut être :

- DKIM confirmé pour le sélecteur fourni ;
- DKIM non confirmé ;
- sélecteur inconnu ;
- configuration invalide ;
- contrôle non concluant.

L’absence de résultat ne doit pas automatiquement être interprétée comme l’absence de DKIM.

## 5.7 Contrôle DMARC

### Objectif

Vérifier la politique publiée par le domaine pour limiter l’usurpation des emails.

### Vérifications autorisées

- présence de l’enregistrement DMARC ;
- validité syntaxique élémentaire ;
- politique `none`, `quarantine` ou `reject` ;
- pourcentage d’application ;
- adresses de rapports déclarées ;
- cohérence des paramètres essentiels ;
- présence d’une configuration trop permissive ou incomplète.

### Résultats possibles

- DMARC absent ;
- DMARC en observation ;
- DMARC partiellement protecteur ;
- DMARC protecteur ;
- DMARC invalide ;
- DMARC non interprétable.

### Recommandations possibles

- commencer par une politique d’observation ;
- vérifier les sources légitimes d’envoi ;
- analyser progressivement les rapports ;
- renforcer la politique après validation ;
- éviter de publier une politique stricte sans avoir identifié les expéditeurs légitimes.

## 5.8 Contrôle TLS

### Objectif

Vérifier les éléments publics du certificat et de la connexion TLS du domaine.

### Vérifications autorisées

- présence d’un certificat ;
- validité temporelle ;
- expiration prochaine ;
- correspondance entre le nom demandé et le certificat ;
- chaîne de certification ;
- autorité de certification ;
- protocoles acceptés ;
- suites cryptographiques visibles ;
- prise en charge de versions anciennes ;
- cohérence du certificat présenté.

### Données à enregistrer

- domaine contrôlé ;
- date d’expiration ;
- émetteur ;
- empreinte non secrète ;
- résultat de validation ;
- date de l’analyse.

Les clés privées ne doivent jamais être demandées, collectées ou stockées.

### Alertes possibles

- certificat expiré ;
- certificat bientôt expiré ;
- nom de domaine non couvert ;
- chaîne incomplète ;
- protocole ancien accepté ;
- connexion non sécurisée ou non vérifiable.

## 5.9 Contrôle HTTPS

### Objectif

Vérifier que le site web utilise correctement HTTPS et ne redirige pas les visiteurs vers une connexion non sécurisée.

### Vérifications autorisées

- accessibilité de l’URL HTTPS ;
- redirection de HTTP vers HTTPS ;
- présence d’une réponse sécurisée ;
- cohérence entre l’URL finale et le domaine ;
- codes de réponse HTTP ;
- méthode `GET` simple sur la page d’accueil ;
- absence de boucle de redirection ;
- présence de contenu mixte lorsque cela est détectable sans exécuter de navigateur complexe.

### Limites

Le contrôle ne doit pas crawler l’intégralité du site dans le MVP. Il doit se limiter à la page d’accueil et à quelques redirections nécessaires.

CyberShield Local ne doit pas :

- envoyer de formulaires ;
- tester des comptes ;
- télécharger des fichiers volumineux ;
- effectuer des requêtes agressives ;
- modifier le contenu du site.

## 5.10 Contrôle HSTS

### Objectif

Vérifier si le site demande aux navigateurs de privilégier HTTPS pour les connexions futures.

### Vérifications autorisées

- présence de l’en-tête `Strict-Transport-Security` ;
- durée `max-age` ;
- présence éventuelle de `includeSubDomains` ;
- présence éventuelle de `preload` ;
- cohérence de la valeur déclarée.

### Interprétation

L’absence de HSTS peut constituer une amélioration recommandée, mais elle ne doit pas automatiquement être classée comme une vulnérabilité critique.

L’application doit avertir l’utilisateur qu’une configuration trop stricte ou incorrecte peut rendre certains sous-domaines inaccessibles. Toute modification doit être validée avant déploiement.

## 5.11 En-têtes de sécurité HTTP

### Objectif

Détecter certains en-têtes pouvant renforcer la protection du site web.

### Contrôles possibles

- `Content-Security-Policy` ;
- `X-Content-Type-Options` ;
- `Referrer-Policy` ;
- `Permissions-Policy` ;
- `X-Frame-Options` ou équivalent dans la CSP ;
- `Strict-Transport-Security`.

### Résultats

Pour chaque en-tête :

- présent et cohérent ;
- présent mais améliorable ;
- absent ;
- non interprétable ;
- non applicable.

Ces contrôles doivent générer des recommandations prudentes. La plateforme ne doit pas proposer une politique CSP copiée automatiquement sans tenir compte des ressources réellement utilisées par le site.

## 5.12 Contrôle DNSSEC

### Objectif

Détecter si le domaine utilise DNSSEC et si la chaîne de validation semble cohérente.

### Vérifications autorisées

- présence d’un enregistrement DS ;
- présence de signatures RRSIG ;
- présence de clés DNSKEY ;
- cohérence élémentaire de la chaîne ;
- résultat de validation disponible via un résolveur compatible.

### Résultats possibles

- DNSSEC activé et validé ;
- DNSSEC absent ;
- DNSSEC activé mais incohérent ;
- DNSSEC non vérifiable ;
- erreur temporaire de résolution.

L’absence de DNSSEC doit généralement être classée comme une amélioration ou un risque faible à modéré selon le contexte, et non comme une faille critique automatique.

## 5.13 Informations publiques du domaine

### Informations pouvant être collectées

CyberShield Local peut collecter de manière limitée :

- nom du domaine ;
- sous-domaines fournis ou détectés par une méthode autorisée ;
- fournisseurs DNS visibles ;
- fournisseurs de messagerie indiqués par les enregistrements MX ;
- autorité de certification ;
- dates d’émission et d’expiration du certificat ;
- technologies déclarées par des en-têtes publics ;
- informations d’enregistrement disponibles légalement et publiquement, lorsque leur collecte est nécessaire.

### Informations à ne pas collecter dans le MVP

- données personnelles non nécessaires ;
- contenu des boîtes email ;
- mots de passe ;
- clés privées ;
- clés API ;
- fichiers internes ;
- données derrière authentification ;
- contenu complet du site ;
- informations issues de bases de données privées ou non autorisées.

La collecte doit respecter les principes de minimisation, de finalité et de durée de conservation définis par la politique de confidentialité.

## 5.14 Sous-domaines et services visibles

### Approche MVP

Le MVP doit privilégier :

- les sous-domaines renseignés par l’utilisateur ;
- les sous-domaines confirmés par DNS ;
- les actifs importés par l’administrateur ;
- les domaines explicitement validés.

Une découverte automatique plus large pourrait être ajoutée ultérieurement, mais elle doit être encadrée afin d’éviter d’analyser des actifs qui ne sont pas contrôlés par l’organisation.

### Contrôles autorisés

Sur un sous-domaine autorisé :

- résolution DNS ;
- HTTPS ;
- certificat TLS ;
- en-têtes HTTP ;
- redirection ;
- statut de disponibilité.

## 5.15 Contrôles interdits dans le MVP

CyberShield Local ne doit pas réaliser :

- exploitation de vulnérabilités ;
- injection SQL ;
- tests XSS actifs ;
- bruteforce ;
- tests de mots de passe ;
- contournement d’authentification ;
- scan agressif de ports ;
- fuzzing ;
- téléchargement massif ;
- exécution de code distant ;
- test de déni de service ;
- collecte de contenu privé ;
- analyse d’un domaine non vérifié.

Ces fonctionnalités relèvent d’un audit autorisé ou d’un outil spécialisé et sortent du périmètre du diagnostic passif.

## 5.16 Architecture technique du diagnostic

```text
API de configuration
        ↓
Vérification du domaine
        ↓
Création d’une tâche d’analyse
        ↓
File de tâches
        ↓
Worker DNS / TLS / HTTP
        ↓
Normalisation des résultats
        ↓
Moteur de règles
        ↓
Risques et recommandations
        ↓
Score et rapport
```

### Services possibles

- `domain-verification-service` ;
- `dns-checker` ;
- `email-security-checker` ;
- `tls-checker` ;
- `http-security-checker` ;
- `result-normalizer` ;
- `risk-engine` ;
- `report-service`.

Chaque worker doit avoir :

- un délai maximal d’exécution ;
- une limite de requêtes ;
- une gestion des erreurs ;
- une journalisation ;
- un résultat reproductible ;
- un identifiant d’analyse.

## 5.17 Modèle de résultat technique

Chaque contrôle peut produire un objet comparable à celui-ci :

```json
{
  "check": "dmarc",
  "domain": "example.org",
  "status": "non_compliant",
  "severity": "high",
  "observedValue": "p=none",
  "evidence": "DNS TXT record detected",
  "checkedAt": "2026-08-13T21:00:00Z",
  "recommendationId": "dmarc-strengthen-policy",
  "confidence": "high"
}
```

Les preuves doivent rester limitées aux informations nécessaires pour expliquer le résultat. Les résultats bruts peuvent être conservés séparément avec un contrôle d’accès plus strict.

## 5.18 Fréquence des analyses

### MVP

- analyse manuelle à la demande ;
- nouvelle analyse après correction ;
- historique des résultats.

### Version ultérieure

- analyse hebdomadaire ou mensuelle ;
- alertes avant expiration d’un certificat ;
- détection d’une modification DMARC ou SPF ;
- comparaison entre deux analyses ;
- notification d’une régression.

La fréquence doit respecter les limites de charge et les conditions des services analysés.

## 5.19 Présentation des résultats

Pour chaque contrôle, l’interface doit afficher :

- le nom du contrôle ;
- le résultat ;
- la gravité ;
- une explication simple ;
- la date du dernier contrôle ;
- le niveau de confiance ;
- la preuve technique résumée ;
- la recommandation associée ;
- le bouton « marquer comme corrigé » ou « revérifier ».

Exemple :

```text
DMARC — Risque élevé
Aucun enregistrement DMARC protecteur n’a été confirmé.
Dernier contrôle : 13 août 2026
Action : vérifier les expéditeurs autorisés puis renforcer progressivement la politique.
```

## 5.20 Périmètre technique du MVP

| Contrôle | Inclus dans le MVP | Priorité |
|---|---:|---:|
| DNS général | Oui | Haute |
| SPF | Oui | Haute |
| DKIM | Partiel, avec sélecteur connu | Moyenne |
| DMARC | Oui | Haute |
| TLS | Oui | Haute |
| HTTPS | Oui | Haute |
| HSTS | Oui | Moyenne |
| En-têtes HTTP | Oui, sélection limitée | Moyenne |
| DNSSEC | Oui, contrôle simple | Faible à moyenne |
| Sous-domaines | Fournis ou confirmés par l’utilisateur | Moyenne |
| Ports | Non | — |
| Pentest | Non | — |
| Exploitation | Non | — |
| Surveillance des postes | Non | — |

## 5.21 Limites à afficher à l’utilisateur

Le diagnostic technique doit afficher clairement que :

- un contrôle public ne représente pas toute l’infrastructure ;
- l’absence d’un résultat ne prouve pas toujours l’absence d’une protection ;
- certaines configurations internes ne sont pas observables ;
- les résultats sont valables à la date de l’analyse ;
- une configuration conforme ne garantit pas l’absence d’attaque ;
- un audit approfondi peut être nécessaire.

## 5.22 Résultat attendu

À la fin du diagnostic technique, CyberShield Local doit produire :

- une liste de contrôles exécutés ;
- les résultats et leur niveau de confiance ;
- les risques associés ;
- les recommandations ;
- les actions prioritaires ;
- la date de l’analyse ;
- un historique permettant de comparer les évolutions.
