# Cahier des charges — CyberShield Local

> **Version :** 1.0  
> **Date :** 20 août 2026  
> **Statut :** Document de cadrage fonctionnel et non fonctionnel avant conception technique  
> **Produit :** CyberShield Local

---

# 1. Objet du cahier des charges

Le présent cahier des charges consolide les éléments de vision, de périmètre fonctionnel, de parcours utilisateurs, de fonctionnement du diagnostic, de diagnostic technique, de gestion des risques, de scoring, de règles métier, d'exigences fonctionnelles, d'exigences non fonctionnelles, de limites du produit et d'inspirations fournis pour le projet CyberShield Local.

Il constitue la base de référence pour passer du cadrage du produit à sa conception fonctionnelle puis technique.

Le document ne définit pas encore une architecture technique détaillée. Les choix d'implémentation devront être arrêtés lors de la phase de conception technique en respectant les contraintes et exigences définies ici.

---

# 2. Présentation du projet

## 2.1 Vision

CyberShield Local est une plateforme SaaS destinée principalement aux petites organisations afin de leur permettre de comprendre, améliorer et suivre leur cybersécurité sans disposer nécessairement d'un expert informatique en interne.

La plateforme transforme un diagnostic technique et organisationnel en :

- un score de sécurité compréhensible ;
- des risques classés par priorité ;
- des recommandations adaptées ;
- un plan d'action suivi dans le temps ;
- des ressources de sensibilisation pour les employés.

L'ambition est de rendre la cybersécurité **simple, accessible et actionnable** pour les TPE, PME, associations et indépendants.

## 2.2 Problématique

Les petites organisations utilisent de plus en plus de services numériques mais ne savent pas toujours :

- si leur domaine est correctement configuré ;
- si leurs comptes sont suffisamment protégés ;
- comment gérer et tester leurs sauvegardes ;
- quoi faire après un phishing ou un compte compromis ;
- quelles actions traiter en priorité ;
- vers quel prestataire ou quelle ressource se tourner.

Le problème ciblé est donc à la fois technique, organisationnel et pédagogique : il faut aider l'organisation à **comprendre sa situation, prioriser les risques et suivre les corrections**.

## 2.3 Proposition de valeur

> **CyberShield Local aide les petites organisations à identifier leurs risques numériques, à corriger leurs faiblesses prioritaires et à suivre leur progression, sans expertise avancée en cybersécurité.**

La proposition de valeur repose notamment sur :

- une interface adaptée aux non-techniciens ;
- un diagnostic organisationnel et technique combiné ;
- des recommandations expliquées en langage simple ;
- un plan d'action avec responsables et échéances ;
- des rapports adaptés aux dirigeants et aux équipes techniques ;
- des contenus en français et une approche adaptée aux petites structures ;
- un suivi dans le temps plutôt qu'un diagnostic ponctuel.

---

# 3. Public cible et utilisateurs

## 3.1 Public cible principal

CyberShield Local cible en priorité :

- petites entreprises ;
- associations ;
- cabinets de recrutement ;
- campings et structures touristiques ;
- freelances et agences numériques ;
- établissements de formation.

La cible initiale recommandée dans les éléments de cadrage est constituée des petites entreprises touristiques et des cabinets de recrutement, qui peuvent traiter des données clients, candidats ou salariés tout en disposant de moyens cyber limités.

## 3.2 Profils utilisateurs

### Dirigeant

Objectif : comprendre rapidement la situation de l'organisation et les priorités.

Accès principal :

- tableau de bord ;
- score ;
- niveau de maturité ;
- niveau de confiance ;
- risques prioritaires ;
- évolution ;
- rapports exécutifs.

### Responsable informatique / sécurité

Objectif : réaliser les diagnostics, comprendre les résultats et piloter les corrections.

Accès principal :

- questionnaire ;
- domaine et périmètre technique ;
- diagnostics ;
- résultats techniques ;
- risques ;
- recommandations ;
- actions ;
- vérifications ;
- rapports techniques ;
- historique.

### Collaborateur / employé

Objectif : participer aux actions de sensibilisation et accéder aux contenus qui lui sont destinés.

Accès principal :

- modules de sensibilisation ;
- quiz ;
- ressources adaptées à son rôle.

### Prestataire / consultant

Le parcours consultant/auditeur est prévu comme évolution ultérieure. Lorsqu'il sera introduit, son accès devra être limité aux données explicitement autorisées par l'organisation.

---

# 4. Objectifs du produit

## 4.1 Objectif général

Permettre à une organisation d'évaluer son niveau de cybersécurité en quelques minutes et de recevoir un plan d'amélioration adapté à ses moyens, à son secteur et à son niveau technique.

## 4.2 Objectifs spécifiques

CyberShield Local doit permettre de :

1. identifier les principales faiblesses techniques et organisationnelles ;
2. fournir des recommandations simples, contextualisées et prioritaires ;
3. suivre les corrections réalisées ;
4. sensibiliser les employés aux risques courants ;
5. générer des rapports compréhensibles par les dirigeants ;
6. orienter vers des ressources ou experts adaptés ;
7. permettre une réévaluation régulière de la posture de sécurité ;
8. conserver un historique permettant de mesurer la progression.

---

# 5. Périmètre fonctionnel

Le produit est organisé autour des modules suivants :

1. gestion des organisations ;
2. gestion des utilisateurs et rôles ;
3. authentification et MFA ;
4. gestion du domaine ;
5. questionnaire de maturité ;
6. preuves et niveau de confiance ;
7. diagnostic technique passif ;
8. moteur de scoring ;
9. gestion des risques ;
10. recommandations ;
11. plan d'action ;
12. vérification des corrections ;
13. historique ;
14. tableau de bord ;
15. rapports ;
16. sensibilisation ;
17. notifications ;
18. journal d'audit.

---

# 6. Parcours utilisateur de référence

Le parcours principal est :

```text
Créer l'organisation
        ↓
Inviter les utilisateurs
        ↓
Ajouter et vérifier le domaine
        ↓
Répondre au questionnaire
        ↓
Lancer le diagnostic technique
        ↓
Corréler les résultats
        ↓
Calculer score + confiance
        ↓
Identifier et prioriser les risques
        ↓
Générer les recommandations
        ↓
Créer le plan d'action
        ↓
Corriger
        ↓
Vérifier
        ↓
Mettre à jour le risque et le score
        ↓
Comparer avec l'historique
```

Le parcours doit rester compréhensible pour un utilisateur non spécialiste.

---

# 7. Gestion de l'organisation

## 7.1 Création

L'utilisateur peut créer une organisation et devient le propriétaire / administrateur initial.

L'organisation doit disposer au minimum des informations nécessaires à son identification et à son fonctionnement dans la plateforme.

## 7.2 État

Une organisation peut notamment être active ou suspendue.

Une organisation suspendue ne doit plus permettre le lancement de nouveaux diagnostics.

## 7.3 Isolation

Chaque organisation constitue un périmètre logique indépendant.

Les données suivantes doivent notamment être isolées :

- utilisateurs ;
- questionnaires ;
- réponses ;
- preuves ;
- domaines ;
- diagnostics ;
- résultats techniques ;
- scores ;
- risques ;
- recommandations ;
- actions ;
- rapports ;
- journaux.

---

# 8. Utilisateurs, rôles et permissions

Le MVP utilise trois profils fonctionnels principaux :

| Rôle | Finalité |
|---|---|
| Propriétaire / Administrateur | Administration de l'organisation et pilotage global |
| Responsable sécurité / informatique | Diagnostic, risques, actions et suivi technique |
| Collaborateur | Sensibilisation et contenus destinés aux employés |

Le rôle d'auditeur/consultant dédié est prévu pour une évolution ultérieure.

## 8.1 Principes

- moindre privilège ;
- contrôle des permissions côté serveur ;
- impossibilité pour un utilisateur de modifier son propre rôle pour obtenir davantage de privilèges ;
- impossibilité de modifier le rôle d'un autre utilisateur sans permission ;
- révocation de l'accès après désactivation d'un compte.

## 8.2 Invitation

Un administrateur peut inviter un utilisateur et lui attribuer un rôle autorisé.

## 8.3 Désactivation

Un administrateur autorisé peut désactiver un membre. La désactivation doit entraîner la révocation de son accès selon la politique de session retenue.

---

# 9. Authentification et MFA

Le produit doit proposer une authentification sécurisée.

Le MFA est obligatoire pour les administrateurs dès le MVP.

Les sessions doivent :

- avoir une durée contrôlée ;
- pouvoir être révoquées ;
- être invalidées après certaines opérations sensibles selon la politique retenue.

Les mécanismes d'authentification doivent être protégés contre :

- brute force ;
- credential stuffing ;
- abus de réinitialisation ;
- énumération des comptes.

---

# 10. Gestion du domaine

## 10.1 Domaine principal

Le MVP prévoit un domaine principal associé à l'organisation.

## 10.2 Vérification

Le domaine doit être vérifié avant l'exécution des contrôles techniques.

La vérification constitue un mécanisme de contrôle du périmètre technique. Elle ne doit pas être présentée comme une preuve juridique universelle de propriété.

## 10.3 Autorisation

L'utilisateur reste responsable de disposer de l'autorisation légitime d'analyser la ressource soumise.

## 10.4 État du domaine

Le système doit conserver l'état du domaine et empêcher les diagnostics lorsque les conditions nécessaires ne sont pas satisfaites.

---

# 11. Questionnaire de maturité

## 11.1 Objectif

Le questionnaire recueille les informations organisationnelles et les pratiques internes qui ne peuvent pas être déduites d'un contrôle technique externe.

## 11.2 Domaines

Le modèle de scoring initial comprend sept domaines :

| Domaine | Poids |
|---|---:|
| Gouvernance et actifs | 10 % |
| Identités et accès | 20 % |
| Postes et mises à jour | 15 % |
| Sauvegardes et continuité | 20 % |
| Données et services cloud | 15 % |
| Sécurité email et exposition web | 10 % |
| Sensibilisation et incidents | 10 % |

La somme des poids doit rester égale à 100 %.

## 11.3 Types de réponse

Les réponses prévues sont notamment :

- Oui ;
- Partiellement ;
- Non ;
- Je ne sais pas ;
- Non applicable.

## 11.4 Réponse « Je ne sais pas »

« Je ne sais pas » signifie que l'organisation ne dispose pas d'une visibilité suffisante.

Cette réponse ne doit pas être interprétée automatiquement comme une absence de mesure. Elle doit toutefois réduire ou ne pas augmenter le score et peut générer une action de vérification.

Pour les critères critiques, la valeur recommandée pour le MVP est nulle.

## 11.5 Réponse « Non applicable »

Une question non applicable est exclue du calcul lorsque sa justification est légitime.

Elle ne doit pas pénaliser l'organisation mais ne doit pas non plus être utilisée artificiellement pour améliorer le score.

## 11.6 Reprise et finalisation

L'utilisateur doit pouvoir reprendre un questionnaire commencé et le finaliser explicitement.

Un questionnaire incomplet entraîne un score provisoire.

---

# 12. Preuves et niveau de confiance

## 12.1 Principe

Le score de sécurité et le niveau de confiance sont deux informations différentes.

Un score élevé ne doit pas être présenté comme fortement fiable lorsque les informations sont incomplètes ou largement déclaratives.

## 12.2 Preuves

Une réponse peut être associée à une preuve limitée lorsque cela est prévu par le produit.

## 12.3 Contradiction déclaration / contrôle

Lorsque le questionnaire indique qu'une mesure existe alors que le diagnostic technique révèle un résultat contradictoire, le système doit conserver les deux informations et signaler la contradiction.

Le système ne doit pas supprimer silencieusement la déclaration utilisateur.

## 12.4 Visibilité

Un indicateur complémentaire peut représenter la visibilité :

```text
Visibilité = Réponses connues / Réponses applicables × 100
```

---

# 13. Diagnostic technique

## 13.1 Objectif

Le diagnostic technique complète le questionnaire par des contrôles automatisés, passifs et non intrusifs sur le périmètre autorisé.

## 13.2 Contrôles MVP

Le MVP prévoit notamment :

- DNS général ;
- SPF ;
- DKIM lorsque le contrôle est possible ;
- DMARC ;
- TLS ;
- HTTPS ;
- HSTS ;
- en-têtes de sécurité HTTP ;
- DNSSEC ;
- certaines informations publiques du domaine ;
- certains sous-domaines et services visibles selon l'approche définie dans le périmètre technique.

## 13.3 Contrôles interdits dans le MVP

Le moteur ne doit pas réaliser :

- exploitation de vulnérabilités ;
- brute force ;
- contournement d'authentification ;
- exécution de code sur la cible ;
- scan agressif ;
- scan massif de ports ;
- fuzzing agressif ;
- crawling intensif ;
- collecte de clés privées ;
- actions intrusives non prévues.

## 13.4 Exécution

Les diagnostics doivent être exécutés de manière asynchrone afin de ne pas bloquer l'interface principale.

Chaque analyse doit être représentée par une tâche et disposer d'états permettant de distinguer notamment :

- en attente ;
- en cours ;
- terminée ;
- échec ;
- échec partiel ;
- éventuellement annulée selon la conception finale.

## 13.5 Échec partiel

L'échec d'un contrôle individuel ne doit pas supprimer les résultats obtenus par les autres contrôles.

Le rapport doit indiquer les contrôles non terminés et l'analyse doit refléter son caractère incomplet.

## 13.6 Fréquence

Les documents de vision envisagent un suivi périodique pouvant être hebdomadaire ou mensuel. La fréquence exacte du MVP doit être arrêtée lors de la conception fonctionnelle finale et de la conception technique.

---

# 14. Modèle de résultat technique

Chaque résultat technique doit permettre de conserver au minimum :

- organisation ;
- domaine ;
- contrôle exécuté ;
- date et heure ;
- état ;
- résultat ;
- détail utile à l'interprétation ;
- version du moteur ;
- version du référentiel si applicable ;
- niveau de confiance lorsque nécessaire.

Les résultats doivent rester traçables et reproductibles dans la mesure prévue par le produit.

---

# 15. Scoring

## 15.1 Principes

Le scoring doit être :

- explicable ;
- proportionné ;
- contextuel ;
- stable ;
- comparable ;
- actionnable ;
- prudent.

Il ne constitue ni une certification ni une garantie d'absence d'attaque.

## 15.2 Valeur des réponses

Le modèle proposé est :

| Réponse | Valeur indicative |
|---|---:|
| Oui | 1,00 |
| Partiellement | 0,50 |
| Non | 0,00 |
| Je ne sais pas | 0,00 à 0,25 selon criticité |
| Non applicable | Exclue |

## 15.3 Score par domaine

```text
Score domaine =
Σ(valeur de réponse × poids de la question)
/
Σ(poids des questions applicables)
× 100
```

## 15.4 Score global

```text
Score global = Σ(score domaine × poids du domaine)
```

Le résultat est exprimé sur 100.

## 15.5 Niveaux de maturité

| Score | Niveau | Description |
|---|---|---|
| 0–29 | Critique | Mesures fondamentales absentes ou risques majeurs |
| 30–49 | Fragile | Protections incomplètes et actions urgentes nécessaires |
| 50–69 | Intermédiaire | Mesures présentes mais irrégulières ou incomplètes |
| 70–84 | Bon | Posture satisfaisante avec des améliorations à poursuivre |
| 85–100 | Avancé | Démarche structurée, suivie et régulièrement vérifiée |

## 15.6 Garde-fous

Le système doit notamment signaler :

- risque critique non traité ;
- questionnaire incomplet ;
- domaine technique non vérifié ;
- résultat technique ancien ;
- diagnostic incomplet.

Un garde-fou ne doit pas modifier silencieusement le score.

## 15.7 Versionnement

Chaque score doit conserver la version du modèle de scoring utilisée afin de permettre la comparaison et la reproductibilité.

---

# 16. Gestion des risques

## 16.1 Chaîne de traitement

CyberShield Local doit transformer les observations en risques exploitables :

```text
Observation
    ↓
Risque
    ↓
Gravité + Impact + Probabilité / Exposition
    ↓
Criticité
    ↓
Recommandation
    ↓
Action
    ↓
Vérification
    ↓
Risque résiduel / clôture
```

## 16.2 Observation

Une observation représente un fait issu :

- du questionnaire ;
- du diagnostic technique ;
- d'une corrélation de plusieurs signaux.

## 16.3 Risque

Un risque doit notamment contenir :

- titre ;
- description ;
- source ;
- actifs ou périmètre concernés ;
- gravité ;
- impact ;
- probabilité / exposition ;
- criticité ;
- recommandation associée ;
- statut ;
- date ;
- niveau de confiance lorsque pertinent.

## 16.4 Gravité, impact et probabilité

La criticité initiale s'appuie sur les éléments définis dans le modèle de gestion des risques fourni :

- gravité du problème ;
- impact potentiel ;
- probabilité ou niveau d'exposition.

Le modèle détaillé doit rester explicable et faire l'objet d'un paramétrage cohérent avec le scoring.

## 16.5 Risque inhérent et résiduel

Le système doit distinguer, lorsque le modèle de risque le prévoit :

- risque inhérent avant traitement ;
- risque résiduel après traitement.

## 16.6 Statuts

Les statuts doivent permettre de suivre le cycle de vie du risque, notamment :

- ouvert ;
- en traitement ;
- en attente de vérification ;
- traité / validé ;
- accepté ;
- éventuellement transféré selon le modèle retenu.

## 16.7 Risque critique

Un risque critique doit être clairement visible dans le tableau de bord et ne doit pas être masqué par un score global élevé.

## 16.8 Déduplication et corrélation

Plusieurs observations concernant une même faiblesse doivent pouvoir être regroupées afin d'éviter la création de risques redondants.

---

# 17. Recommandations

Chaque risque important doit être associé à une recommandation contenant, lorsque disponible :

- explication simple ;
- raison du risque ;
- étapes de correction ;
- difficulté ;
- effort estimé ;
- responsable suggéré ;
- méthode de vérification ;
- ressource documentaire fiable.

Les recommandations doivent être contextualisées et priorisées.

CyberShield ne doit pas présenter une recommandation comme une garantie absolue de suppression du risque.

---

# 18. Plan d'action

## 18.1 Fonctionnalités

Le MVP doit permettre de :

- transformer une recommandation en action ;
- affecter l'action à un utilisateur ;
- définir une priorité ;
- définir une échéance ;
- suivre son statut ;
- ajouter un commentaire ;
- ajouter une preuve limitée ;
- demander une vérification.

## 18.2 Statuts

Les statuts fonctionnels prévus sont notamment :

- À faire ;
- En cours ;
- Terminé ;
- À vérifier.

La distinction entre **Terminé** et **Validé** est indispensable : une tâche déclarée terminée ne doit pas automatiquement clôturer le risque.

## 18.3 Vérification

Pour les contrôles automatisables, une nouvelle analyse peut servir à vérifier la correction.

Pour les mesures internes, une vérification manuelle peut être nécessaire.

Une correction échouée doit pouvoir entraîner la réouverture du risque.

---

# 19. Historique et suivi dans le temps

Chaque diagnostic doit être conservé avec notamment :

- date ;
- périmètre ;
- résultats ;
- score ;
- niveau de maturité ;
- niveau de confiance ;
- version du moteur ;
- version du référentiel / scoring.

Le système doit permettre de comparer deux diagnostics successifs et d'identifier notamment :

- évolution du score ;
- évolution par domaine ;
- risques corrigés ;
- nouveaux risques ;
- risques réapparus ;
- actions en retard.

Une ancienne version ne doit pas être écrasée silencieusement par un nouveau calcul.

---

# 20. Tableau de bord

## 20.1 Vue dirigeant

Le tableau de bord doit privilégier :

- score global ;
- niveau de maturité ;
- niveau de confiance ;
- risques critiques et élevés ;
- actions prioritaires ;
- évolution ;
- rapport exécutif.

## 20.2 Vue sécurité / informatique

Elle doit privilégier :

- détails des contrôles ;
- domaines ;
- résultats techniques ;
- risques ;
- actions ;
- vérifications ;
- historique.

## 20.3 Vue collaborateur

Elle doit privilégier :

- formations ;
- quiz ;
- ressources ;
- progression personnelle lorsque cette fonctionnalité est retenue.

---

# 21. Rapports

## 21.1 Rapport exécutif

Le MVP doit générer un rapport exécutif, notamment au format PDF, comprenant :

- score ;
- niveau de maturité ;
- niveau de confiance ;
- risques prioritaires ;
- recommandations ;
- plan d'action ;
- date du diagnostic ;
- périmètre ;
- limites du résultat.

## 21.2 Rapport technique

Le produit doit également pouvoir restituer les résultats détaillés du diagnostic technique. Le niveau de détail avancé peut être approfondi dans les versions suivantes.

## 21.3 Limites

Tout rapport doit rappeler que le diagnostic ne constitue pas une certification, un pentest complet ni une garantie d'absence de vulnérabilité.

---

# 22. Sensibilisation

## 22.1 Objectif

La sensibilisation complète le diagnostic en transformant certains risques identifiés en contenus d'apprentissage accessibles.

## 22.2 Principes

Les contenus doivent être :

- courts ;
- accessibles ;
- contextualisés ;
- adaptés au rôle ;
- non culpabilisants ;
- immédiatement utiles.

## 22.3 Thématiques envisagées

Les inspirations fournies proposent notamment :

- phishing ;
- mots de passe et MFA ;
- utilisation sûre de l'IA ;
- sauvegarde et ransomware ;
- partage de fichiers ;
- réaction face aux incidents.

## 22.4 Périmètre MVP

La sensibilisation du MVP doit rester limitée et cohérente avec la proposition de valeur centrale. La simulation de phishing est explicitement hors MVP dans les exigences fonctionnelles et les limites du produit.

---

# 23. Notifications

Les notifications peuvent être déclenchées notamment lors de :

- variation significative du score ;
- nouveau risque important ;
- action en retard ;
- diagnostic terminé ;
- besoin de vérification ;
- réapparition d'un risque ;
- évolution importante d'un contrôle technique.

Les notifications doivent être adaptées au profil et à la priorité.

Les canaux et règles précises de notification restent à définir lors de la conception.

---

# 24. Journal d'audit

Les opérations sensibles doivent être journalisées, notamment :

- connexions importantes ;
- invitations ;
- changements de rôle ;
- lancement ou arrêt d'un diagnostic ;
- modification des réponses ;
- création, modification et clôture de risques ;
- changement d'actions ;
- exports ;
- génération de rapports ;
- modifications de paramètres sensibles.

Un événement d'audit doit conserver au minimum :

- utilisateur ;
- organisation ;
- action ;
- objet concerné ;
- date / heure ;
- résultat.

Les journaux ne doivent pas contenir de secrets.

---

# 25. Exigences non fonctionnelles

## 25.1 Sécurité

CyberShield doit appliquer la sécurité par conception :

- moindre privilège ;
- défense en profondeur ;
- validation côté serveur ;
- séparation des responsabilités ;
- zéro confiance implicite envers le frontend.

## 25.2 Isolation multi-tenant

Une organisation ne doit jamais pouvoir accéder aux données d'une autre organisation.

Les contrôles doivent être réalisés côté serveur.

Si Supabase/PostgreSQL est retenu, la RLS peut contribuer à l'isolation mais ne doit pas être considérée comme l'unique mécanisme de sécurité.

Des tests d'isolation doivent couvrir au minimum :

- lecture ;
- modification ;
- suppression ;
- export ;
- rapports ;
- résultats de scans ;
- journaux.

## 25.3 Authentification et autorisation

Le système doit prévoir :

- authentification robuste ;
- MFA administrateur ;
- sessions contrôlées et révocables ;
- RBAC côté serveur ;
- protection contre les abus ;
- absence d'escalade de privilèges.

## 25.4 Secrets

Aucun secret ne doit être stocké :

- dans le code ;
- dans Git ;
- dans le frontend ;
- dans les logs.

Les clés privées de certificats ou systèmes tiers ne doivent pas être demandées ni stockées dans le cadre du diagnostic passif MVP.

## 25.5 API

Toutes les entrées doivent être validées côté serveur.

Les endpoints sensibles doivent bénéficier d'un rate limiting adapté, notamment :

- authentification ;
- invitations ;
- lancement de diagnostics ;
- génération de rapports ;
- exports ;
- administration.

Les erreurs ne doivent pas exposer de stack traces, secrets, requêtes internes ou données d'une autre organisation.

## 25.6 Moteur de diagnostic

Les workers de diagnostic doivent être isolés autant que possible de l'application principale.

Le système doit intégrer une protection SSRF et empêcher qu'un contrôle de domaine soit détourné pour accéder arbitrairement à des ressources internes.

Chaque analyse doit disposer de limites de :

- durée ;
- nombre de requêtes ;
- taille des réponses ;
- redirections ;
- mémoire ;
- CPU ;
- concurrence.

## 25.7 Données et confidentialité

Le système doit respecter :

- minimisation des données ;
- chiffrement des communications en transit ;
- protection des données au repos adaptée ;
- politique de conservation ;
- principes applicables du RGPD ;
- contrôle des droits d'accès.

## 25.8 Disponibilité et résilience

L'indisponibilité du moteur de diagnostic ne doit pas rendre inutilement indisponible l'application principale.

Les diagnostics doivent être asynchrones et les erreurs doivent pouvoir être identifiées et, lorsque pertinent, relancées.

## 25.9 Sauvegarde

Les données essentielles doivent être sauvegardées régulièrement.

Les sauvegardes doivent être protégées et des tests de restauration doivent être réalisés périodiquement.

## 25.10 Développement sécurisé

Le projet doit prévoir progressivement :

- revue de code ;
- surveillance des dépendances ;
- analyse automatisée ;
- détection de secrets ;
- tests ;
- contrôle qualité du pipeline CI/CD.

Les environnements de test ne doivent pas utiliser inutilement les données de production.

## 25.11 Tests

Le produit doit disposer de :

- tests unitaires ;
- tests d'intégration ;
- tests de régression ;
- tests de sécurité.

Les tests de sécurité doivent notamment couvrir :

- contrôle d'accès ;
- isolation multi-tenant ;
- injections ;
- XSS ;
- SSRF ;
- sessions ;
- rate limiting ;
- exposition de données sensibles.

## 25.12 Traçabilité

Chaque résultat technique doit conserver la version du moteur utilisée.

Chaque diagnostic et score doit conserver la version du référentiel et du modèle de scoring.

## 25.13 Maintenabilité

Les modules questionnaire, scoring, risques, recommandations, diagnostics et rapports doivent être suffisamment découplés et documentés.

---

# 26. Contraintes de sécurité spécifiques au diagnostic

CyberShield doit respecter une frontière stricte entre **diagnostic défensif** et **activité intrusive**.

Le moteur ne doit analyser que des ressources autorisées et vérifiées dans le périmètre du produit.

Il ne doit pas :

- exploiter une vulnérabilité ;
- rechercher arbitrairement des systèmes internes ;
- contourner une authentification ;
- collecter des identifiants non nécessaires ;
- effectuer une action de remédiation automatique ;
- transformer une fonctionnalité de diagnostic en mécanisme d'accès interne.

---

# 27. Limites du produit

## 27.1 Positionnement

CyberShield Local est un outil de diagnostic et de pilotage de la cybersécurité adapté aux TPE/PME.

Il ne constitue pas :

```text
CyberShield ≠ Pentest
CyberShield ≠ SOC
CyberShield ≠ EDR
CyberShield ≠ Antivirus
CyberShield ≠ Certification
CyberShield ≠ Audit réglementaire complet
```

## 27.2 Limites du diagnostic de maturité

Une partie des résultats repose sur des déclarations de l'organisation. Une réponse déclarative ne constitue donc pas automatiquement une preuve de conformité.

## 27.3 Limites du diagnostic technique

CyberShield peut identifier certains signaux de mauvaise configuration ou d'exposition mais ne garantit pas la découverte de toutes les vulnérabilités.

Il ne garantit notamment pas l'absence de :

- CVE ;
- compromission ;
- malware ;
- backdoor ;
- vulnérabilité logique ;
- vulnérabilité métier ;
- compte compromis.

## 27.4 Systèmes internes

Le MVP ne réalise pas automatiquement un audit complet des :

- postes ;
- serveurs ;
- Active Directory ;
- équipements réseau ;
- pare-feu ;
- VPN ;
- Wi-Fi ;
- applications internes ;
- systèmes industriels ;
- terminaux mobiles.

## 27.5 Cloud

Les intégrations avancées avec Microsoft 365, Google Workspace, AWS, Azure, OVHcloud et autres SaaS ne font pas partie du périmètre initial.

## 27.6 Automatisation

Le MVP ne modifie pas automatiquement l'infrastructure du client.

Sont notamment exclus :

- modification DNS ;
- modification de firewall ;
- création ou suppression de comptes ;
- modification de politiques cloud ;
- installation de logiciels ;
- correction automatique de vulnérabilités.

## 27.7 Score

Le score n'est ni une certification, ni une preuve de conformité réglementaire, ni une garantie de sécurité.

Un score élevé ne doit jamais masquer un risque critique.

## 27.8 Rapports

Un rapport représente l'état de l'organisation au moment du diagnostic. Il peut devenir obsolète lorsque l'environnement change.

---

# 28. Périmètre MVP

## 28.1 Fonctionnalités indispensables

Le MVP doit couvrir :

1. gestion de l'organisation ;
2. utilisateurs et rôles ;
3. authentification et MFA administrateur ;
4. ajout et vérification du domaine ;
5. questionnaire de maturité ;
6. réponses « Je ne sais pas » et « Non applicable » ;
7. preuves et niveau de confiance ;
8. diagnostic technique passif ;
9. moteur de scoring ;
10. gestion des risques ;
11. recommandations ;
12. plan d'action ;
13. vérification des corrections ;
14. historique ;
15. tableau de bord ;
16. rapport exécutif ;
17. rapport technique suffisamment détaillé ;
18. journal d'audit ;
19. sensibilisation limitée ;
20. notifications essentielles.

## 28.2 Fonctionnalités explicitement hors MVP

Les éléments suivants sont exclus de la validation du MVP :

- pentest automatisé ;
- exploitation de vulnérabilités ;
- scan agressif ;
- scan massif de ports ;
- brute force ;
- surveillance des postes ;
- EDR ;
- antivirus ;
- réponse automatique aux incidents ;
- intégrations cloud avancées ;
- intégration complète Microsoft 365 ou Google Workspace ;
- simulations de phishing ;
- contrôle automatisé complet des sauvegardes ;
- espace consultant/auditeur avancé ;
- marketplace de consultants ;
- application mobile native ;
- automatisation complète de la remédiation ;
- conformité réglementaire avancée ;
- IA générative non contrôlée.

---

# 29. Évolutions envisagées

## 29.1 Version 2

La V2 doit principalement approfondir l'expérience et le suivi sans changer le cœur du produit.

Les éléments fournis envisagent notamment :

- approfondissement de la sensibilisation ;
- intégrations supplémentaires ;
- suivi technique plus riche ;
- espace consultant mieux défini ;
- automatisation accrue du suivi.

## 29.2 Version 3

La V3 peut explorer des fonctionnalités plus avancées, sous réserve d'une analyse préalable des risques, de la faisabilité et du positionnement.

Les fonctions intrusives ou fortement automatisées doivent être étudiées avec prudence et ne doivent pas être ajoutées simplement parce qu'elles sont techniquement réalisables.

---

# 30. Critères d'acceptation du MVP

Le MVP sera considéré comme fonctionnel lorsque les scénarios suivants seront réalisables.

## CA-001 — Création

Un utilisateur peut créer une organisation et devenir son administrateur initial.

## CA-002 — MFA

Un administrateur peut activer et utiliser le MFA selon le mécanisme retenu.

## CA-003 — Domaine

Un domaine peut être ajouté et vérifié avant diagnostic.

## CA-004 — Questionnaire

Un utilisateur autorisé peut répondre, enregistrer, reprendre et finaliser un questionnaire.

## CA-005 — Diagnostic technique

Un utilisateur autorisé peut lancer un diagnostic sur une cible vérifiée et obtenir les résultats des contrôles MVP.

## CA-006 — Résultats

Les résultats sont conservés, interprétables et les échecs partiels sont signalés.

## CA-007 — Scoring

Le système calcule un score par question, par domaine et global, avec niveau de maturité et niveau de confiance.

## CA-008 — Risques

Les observations importantes peuvent être transformées en risques priorisés.

## CA-009 — Recommandations

Chaque risque important peut être associé à une recommandation exploitable.

## CA-010 — Actions

Une recommandation peut être transformée en action, affectée et suivie.

## CA-011 — Vérification

Une correction peut être vérifiée automatiquement lorsqu'un contrôle le permet, ou manuellement lorsque nécessaire.

## CA-012 — Historique

Deux diagnostics successifs peuvent être comparés sans écraser l'historique.

## CA-013 — Rapport

Un rapport peut être généré et téléchargé par un utilisateur autorisé.

## CA-014 — Isolation

Un utilisateur de l'organisation A ne peut accéder aux données de l'organisation B.

## CA-015 — Audit

Les opérations sensibles sont journalisées.

## CA-016 — Limites

Le système n'exécute aucune action intrusive non prévue dans le périmètre MVP et présente clairement les limites du diagnostic.

---

# 31. Indicateurs de validation produit

Les indicateurs de validation doivent notamment permettre de mesurer :

- taux de complétion du diagnostic ;
- temps nécessaire pour terminer un premier diagnostic ;
- compréhension du score par les utilisateurs ;
- nombre de risques prioritaires identifiés ;
- taux de transformation des recommandations en actions ;
- taux d'actions vérifiées ;
- évolution moyenne des scores ;
- utilisation des contenus de sensibilisation ;
- satisfaction des premiers utilisateurs.

Les seuils chiffrés devront être définis après les premiers tests terrain.

---

# 32. Architecture fonctionnelle de référence

La séparation fonctionnelle peut être représentée ainsi :

```text
                 ┌───────────────────────┐
                 │      UTILISATEURS      │
                 │ Dirigeant / IT /      │
                 │ Sécurité / Employé    │
                 └───────────┬───────────┘
                             │
                             ▼
                 ┌───────────────────────┐
                 │      APPLICATION      │
                 │  Tableau de bord      │
                 │  Questionnaire        │
                 │  Risques / Actions    │
                 │  Sensibilisation      │
                 │  Rapports             │
                 └───────────┬───────────┘
                             │
                             ▼
                 ┌───────────────────────┐
                 │      SERVICES         │
                 │ Organisation / RBAC  │
                 │ Scoring / Risques    │
                 │ Notifications / Audit│
                 └───────────┬───────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
     ┌──────────────────┐          ┌──────────────────┐
     │ Questionnaire    │          │ Diagnostic       │
     │ organisationnel  │          │ technique passif │
     └────────┬─────────┘          └────────┬─────────┘
              │                             │
              └──────────────┬──────────────┘
                             ▼
                    ┌─────────────────┐
                    │ Corrélation /   │
                    │ Scoring / Risques│
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │ Plan d'action   │
                    │ + Vérification  │
                    └─────────────────┘
```

Cette représentation est fonctionnelle et ne constitue pas encore le schéma d'architecture technique définitif.

---

# 33. Données principales à gérer

Le produit devra au minimum manipuler les concepts suivants :

- organisation ;
- utilisateur ;
- rôle ;
- invitation ;
- domaine ;
- campagne de diagnostic ;
- question ;
- réponse ;
- preuve ;
- niveau de confiance ;
- analyse technique ;
- tâche de diagnostic ;
- contrôle technique ;
- résultat technique ;
- score ;
- version du scoring ;
- risque ;
- recommandation ;
- action ;
- vérification ;
- rapport ;
- notification ;
- module de sensibilisation ;
- progression de sensibilisation ;
- événement d'audit.

Le modèle de données physique sera défini lors de la conception technique.

---

# 34. Principes UX

CyberShield Local doit rester utilisable par des personnes n'ayant pas une expertise avancée en cybersécurité.

Les interfaces doivent donc privilégier :

- langage simple ;
- explication du vocabulaire technique ;
- informations essentielles en premier ;
- progression guidée ;
- feedback immédiat ;
- absence de culpabilisation ;
- séparation entre vue dirigeant et vue technique ;
- contextualisation des recommandations.

Les inspirations issues de plateformes de sensibilisation telles que Cyberini doivent être utilisées pour les principes pédagogiques, sans transformer CyberShield en plateforme de formation généraliste.

---

# 35. Positionnement par rapport aux solutions existantes

CyberShield Local doit compléter les dispositifs existants plutôt que prétendre les remplacer.

La différenciation recherchée est le passage :

```text
Ressources et guides
        ↓
Diagnostic personnalisé
        ↓
Priorisation
        ↓
Plan d'action
        ↓
Vérification
        ↓
Suivi de progression
```

La plateforme peut orienter l'utilisateur vers des ressources institutionnelles, des guides et des experts lorsque le besoin dépasse le périmètre du produit.

---

# 36. Contraintes réglementaires et de gouvernance

Les éléments fournis identifient notamment la nécessité de prendre en compte les principes applicables du RGPD et les exigences de confidentialité des données traitées.

Le produit doit éviter toute présentation pouvant laisser croire que son score constitue automatiquement une certification ou une conformité réglementaire.

La responsabilité de l'autorisation d'analyser une ressource reste du côté de l'organisation utilisatrice.

Les règles précises de conservation, suppression, droits et obligations devront être arrêtées avant la mise en production.

---

# 37. Points restant à décider avant conception technique

Les documents de référence identifient encore plusieurs décisions qui doivent être figées avant ou pendant la conception technique :

1. mécanisme et fournisseur d'authentification ;
2. mécanisme MFA ;
3. stratégie de session ;
4. modèle exact de RBAC ;
5. base de données ;
6. stratégie RLS si Supabase/PostgreSQL est retenu ;
7. architecture du système de tâches ;
8. environnement d'exécution et isolation des workers ;
9. stockage des rapports ;
10. gestionnaire de secrets ;
11. politique exacte de sauvegarde ;
12. monitoring et alertes ;
13. durée de conservation des différentes catégories de données ;
14. fréquence exacte des diagnostics périodiques ;
15. règles précises de notification ;
16. modèle final de calcul de criticité des risques ;
17. seuils exacts du niveau de confiance ;
18. détail final des questions du questionnaire ;
19. mécanisme de vérification du domaine ;
20. périmètre exact de la découverte des sous-domaines ;
21. formats définitifs des rapports ;
22. contenu exact de la sensibilisation MVP ;
23. seuils de validation produit ;
24. architecture de déploiement.

Ces points ne doivent pas être décidés implicitement pendant le développement.

---

# 38. Découpage de réalisation recommandé

## Phase 1 — Fondations

- organisation ;
- utilisateurs ;
- rôles ;
- authentification ;
- MFA ;
- isolation ;
- audit ;
- structure des données.

## Phase 2 — Diagnostic

- domaine ;
- vérification ;
- questionnaire ;
- moteur de diagnostic ;
- tâches asynchrones ;
- résultats techniques.

## Phase 3 — Intelligence du produit

- corrélation ;
- scoring ;
- niveau de confiance ;
- risques ;
- recommandations ;
- plan d'action ;
- vérification.

## Phase 4 — Restitution

- tableau de bord ;
- historique ;
- comparaison ;
- rapports ;
- notifications ;
- sensibilisation initiale.

## Phase 5 — Validation terrain

- tests fonctionnels ;
- tests de sécurité ;
- tests d'isolation ;
- tests utilisateurs ;
- validation des parcours ;
- mesure des indicateurs ;
- corrections avant lancement.

---

# 39. Critères de qualité avant mise en production

Le MVP ne doit pas être considéré comme prêt pour de vraies organisations tant que les éléments critiques suivants ne sont pas validés :

- isolation multi-tenant testée ;
- RBAC côté serveur ;
- MFA administrateur ;
- HTTPS ;
- secrets protégés ;
- validation des entrées ;
- rate limiting ;
- protection SSRF ;
- isolation des workers ;
- limites de ressources des diagnostics ;
- journalisation ;
- sauvegardes ;
- tests de restauration ;
- tests de sécurité essentiels ;
- versionnement du scoring et du moteur ;
- absence d'analyse d'une cible non vérifiée ;
- absence d'exploitation intrusive.

---

# 40. Principe directeur du produit

Le principe directeur de CyberShield Local est :

> **L'outil chargé d'aider une petite organisation à améliorer sa cybersécurité ne doit pas devenir lui-même une nouvelle surface d'attaque majeure.**

La plateforme doit donc appliquer la sécurité à toutes ses couches et maintenir une séparation claire entre :

```text
Diagnostic défensif
        ≠
Exploitation offensive
```

et entre :

```text
Automatisation
        ≠
Expertise humaine
```

CyberShield automatise l'évaluation, la priorisation et le suivi, mais laisse à l'organisation et aux professionnels compétents les décisions et interventions qui dépassent son périmètre.

---

# 41. Résumé exécutif du cahier des charges

CyberShield Local est une plateforme SaaS de diagnostic et de pilotage de la cybersécurité destinée principalement aux TPE et PME.

Le MVP doit permettre à une organisation de :

```text
S'INSCRIRE
   ↓
CONFIGURER SON ORGANISATION
   ↓
VÉRIFIER SON DOMAINE
   ↓
RÉPONDRE AU QUESTIONNAIRE
   ↓
LANCER UN DIAGNOSTIC TECHNIQUE PASSIF
   ↓
OBTENIR UN SCORE + UNE CONFIANCE
   ↓
IDENTIFIER LES RISQUES
   ↓
RECEVOIR DES RECOMMANDATIONS
   ↓
CRÉER ET SUIVRE DES ACTIONS
   ↓
VÉRIFIER LES CORRECTIONS
   ↓
MESURER LA PROGRESSION
```

La valeur principale du produit n'est pas de produire uniquement un scanner ou un score. Elle réside dans la chaîne complète :

> **Comprendre → détecter → prioriser → agir → vérifier → progresser.**

CyberShield Local doit rester simple pour les petites structures, techniquement prudent, explicable, traçable et clairement limité dans ce qu'il prétend garantir.
