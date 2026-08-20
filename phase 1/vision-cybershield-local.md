# Vision du projet — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 1. Vision du projet

CyberShield Local est une plateforme SaaS qui permet aux petites organisations de comprendre, améliorer et suivre leur cybersécurité sans disposer d’un expert informatique en interne.

La plateforme transforme un diagnostic technique complexe en :

- un score de sécurité compréhensible ;
- des risques classés par priorité ;
- des recommandations adaptées ;
- un plan d’action suivi dans le temps ;
- des ressources de sensibilisation pour les employés.

L’ambition est de rendre la cybersécurité **simple, accessible et actionnable** pour les TPE, PME, associations et indépendants.

## 2. Contexte et problématique

Les petites organisations utilisent de plus en plus des outils numériques, mais elles ne savent pas toujours :

- si leur domaine est correctement configuré ;
- si leurs comptes sont suffisamment protégés ;
- comment gérer et tester leurs sauvegardes ;
- quoi faire après un phishing ou un compte compromis ;
- quelles actions traiter en priorité ;
- vers quel prestataire ou quelle ressource se tourner.

Le problème n’est donc pas seulement l’absence d’outils. Il concerne également le manque de compréhension, de priorisation et de suivi.

CyberShield Local vise à réduire cet écart en proposant une première évaluation guidée et un parcours concret d’amélioration. La plateforme ne remplace ni un audit professionnel ni un service de réponse à incident.

## 3. Objectif de CyberShield Local

### 3.1 Objectif général

Permettre à une organisation d’évaluer son niveau de cybersécurité en quelques minutes et de recevoir un plan d’amélioration adapté à ses moyens, à son secteur et à son niveau technique.

### 3.2 Objectifs spécifiques

- Identifier les principales faiblesses techniques et organisationnelles.
- Fournir des recommandations simples, contextualisées et prioritaires.
- Suivre les corrections réalisées par l’organisation.
- Sensibiliser les employés aux risques courants.
- Générer des rapports compréhensibles par les dirigeants.
- Orienter les utilisateurs vers des ressources ou experts adaptés.
- Permettre une réévaluation régulière de la posture de sécurité.

## 4. Public cible

### 4.1 Public principal

CyberShield Local cible en priorité les :

- petites entreprises ;
- associations ;
- cabinets de recrutement ;
- campings et structures touristiques ;
- freelances et agences numériques ;
- établissements de formation.

### 4.2 Cible initiale recommandée

La première cible recommandée est constituée des petites entreprises touristiques et des cabinets de recrutement. Ces organisations traitent des données clients, candidats ou salariés, mais disposent souvent de moyens limités et de peu de compétences cyber en interne.

### 4.3 Utilisateurs de la plateforme

- **Dirigeant :** consulte le score et les risques prioritaires.
- **Responsable informatique ou sécurité :** lance les diagnostics et suit les corrections.
- **Employé :** suit les formations et répond aux quiz.
- **Prestataire ou consultant :** accompagne l’organisation avec un accès contrôlé.

## 5. Proposition de valeur

> **CyberShield Local aide les petites organisations à identifier leurs risques numériques, à corriger leurs faiblesses prioritaires et à suivre leur progression, sans expertise avancée en cybersécurité.**

La valeur ajoutée repose sur :

- une interface adaptée aux non-techniciens ;
- un diagnostic technique et organisationnel combiné ;
- des recommandations expliquées en langage simple ;
- un plan d’action avec responsables et échéances ;
- des rapports adaptés aux dirigeants et aux équipes techniques ;
- des contenus en français et une approche locale ;
- un prix adapté aux petites structures ;
- un suivi continu plutôt qu’un diagnostic ponctuel.

## 6. Cas d’utilisation

### Cas 1 — Diagnostic initial

Un dirigeant crée son organisation, répond à un questionnaire et ajoute son domaine. CyberShield Local analyse notamment HTTPS, TLS, SPF, DKIM, DMARC et certains en-têtes de sécurité, puis génère un score global.

### Cas 2 — Correction des risques

La plateforme détecte l’absence de MFA, de sauvegardes testées ou de DMARC. Elle propose les actions à réaliser, les affecte à un responsable et permet de suivre leur état : à faire, en cours, corrigé ou à revérifier.

### Cas 3 — Suivi périodique

Une analyse automatique est réalisée chaque semaine ou chaque mois. L’organisation reçoit une alerte lorsqu’une nouvelle faiblesse apparaît, lorsqu’un certificat expire bientôt ou lorsqu’un risque précédemment corrigé réapparaît.

### Cas 4 — Sensibilisation des employés

Les employés suivent de courtes formations sur le phishing, les mots de passe, le MFA, les sauvegardes et la réaction face à un incident.

### Cas 5 — Préparation à un incident

L’organisation consulte une checklist adaptée lorsqu’un compte est compromis, qu’un ordinateur est perdu ou qu’une attaque par ransomware est suspectée.

## 7. Fonctionnement général

Le parcours utilisateur se déroule en cinq étapes :

1. **Créer une organisation** et inviter les membres concernés.
2. **Répondre à un questionnaire** sur les pratiques et les protections existantes.
3. **Ajouter un domaine** et lancer des contrôles techniques passifs autorisés.
4. **Recevoir un score**, les risques détectés et un plan d’action priorisé.
5. **Corriger, suivre et recontrôler** les actions dans le temps.

Les contrôles techniques doivent commencer par des vérifications passives et non intrusives. Tout scan actif doit être limité aux infrastructures appartenant à l’organisation ou couvertes par une autorisation explicite.

## 8. Positionnement par rapport aux solutions existantes

CyberShield Local ne cherche pas à remplacer un audit réalisé par un expert, un SOC, une solution EDR ou un dispositif public. Il se positionne comme une **porte d’entrée simple vers une démarche de cybersécurité**.

| Solution | Fonction principale | Limite ou complémentarité | Positionnement de CyberShield Local |
|---|---|---|---|
| MesServicesCyber | Accès aux services et ressources de l’ANSSI et de ses partenaires | L’utilisateur doit identifier lui-même les ressources adaptées à sa situation | Centraliser le diagnostic, les recommandations et le suivi |
| Diagnostic réalisé par un consultant | Audit approfondi et accompagnement personnalisé | Coût et disponibilité parfois élevés | Proposer un premier niveau d’évaluation accessible |
| Scanner technique | Détection de problèmes sur un domaine ou un site | Ne couvre pas toujours les pratiques internes et les employés | Combiner analyse technique, questionnaire et sensibilisation |
| Antivirus ou EDR | Protection et détection sur les postes | Ne mesure pas toute la maturité de l’organisation | Suivre la posture globale de sécurité |
| CyberShield Local | Diagnostic, priorisation, sensibilisation et suivi | Ne remplace pas une expertise avancée | Être un outil simple de pilotage cyber pour les petites structures |

# Inspiration : MesServicesCyber de l’ANSSI

## 9. Présentation de MesServicesCyber

MesServicesCyber est la plateforme de l’ANSSI destinée à faciliter l’accès aux services et ressources proposés par l’ANSSI et ses partenaires. Elle accompagne les entités publiques, privées et associatives dans leur montée en maturité cyber en facilitant la découverte de ressources adaptées à leurs besoins et à leur niveau de maturité. [web:52][web:53]

La plateforme propose notamment :

- des ressources de sensibilisation ;
- des guides de bonnes pratiques ;
- des parcours selon le niveau de maturité ;
- des services de diagnostic ;
- des informations sur l’accompagnement et les prestataires ;
- des ressources pour approfondir la cybersécurité.

MesServicesCyber constitue donc une référence pertinente pour concevoir l’expérience utilisateur, organiser les ressources par niveau et orienter les organisations vers des dispositifs fiables. Son catalogue regroupe des services et ressources adaptés à différents niveaux de maturité. [web:42]

## 10. Ce que CyberShield Local peut en retenir

CyberShield Local peut s’inspirer de MesServicesCyber pour :

- organiser les contenus par niveau de maturité ;
- proposer un parcours progressif ;
- privilégier des recommandations accessibles ;
- orienter l’utilisateur vers des ressources fiables ;
- distinguer les besoins de découverte, d’amélioration et d’approfondissement ;
- ne pas prétendre remplacer les experts ou les dispositifs d’accompagnement.

## 11. Valeur ajoutée de CyberShield Local

CyberShield Local ne doit pas être une copie de MesServicesCyber. La différence principale est le passage d’un **catalogue de ressources** à un **outil de pilotage personnalisé**.

| MesServicesCyber | Valeur ajoutée de CyberShield Local |
|---|---|
| Répertorie et facilite l’accès à des services et ressources | Analyse la situation propre de l’organisation |
| Oriente vers des dispositifs adaptés | Génère un score et des priorités personnalisées |
| Propose des guides et parcours | Transforme les recommandations en tâches suivies |
| S’adresse à un large ensemble d’entités | Peut proposer une expérience spécialisée pour les petites structures francophones |
| Met à disposition des ressources | Vérifie périodiquement l’évolution de certains contrôles |
| Oriente vers des prestataires | Prépare un rapport exploitable avant une intervention experte |

### Différenciation synthétique

> **MesServicesCyber aide les organisations à trouver les bons services et les bonnes ressources. CyberShield Local les aide à comprendre leur situation, à choisir leurs priorités et à suivre concrètement leur amélioration.**

CyberShield Local doit compléter les dispositifs existants, et non les remplacer. Il pourra renvoyer vers MesServicesCyber, les guides de l’ANSSI, les prestataires qualifiés et les dispositifs d’accompagnement lorsque l’utilisateur aura besoin d’une expertise plus approfondie. MesServicesCyber référence notamment des ressources et des prestataires qualifiés ou labellisés. [web:49]

## 12. Formulation finale de la vision

**CyberShield Local est une plateforme SaaS de pilotage de la cybersécurité destinée aux petites organisations. Elle combine diagnostic technique passif, questionnaire de maturité, score de sécurité, recommandations personnalisées, sensibilisation et suivi des actions. Inspirée par l’approche d’orientation et de montée en maturité de MesServicesCyber, elle apporte une valeur ajoutée centrée sur la personnalisation, la priorisation et le suivi opérationnel des corrections.**
