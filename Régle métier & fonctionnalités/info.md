from pathlib import Path

content = """# Exigences non fonctionnelles et contraintes de sécurité — CyberShield Local

> **Version :** 1.0  
> **Date :** 14 août 2026  
> **Statut :** Spécification de référence avant conception technique

---

## 1. Objectif

Ce document définit les exigences qui ne décrivent pas directement une fonctionnalité métier, mais les propriétés que CyberShield Local doit respecter en matière de sécurité, confidentialité, performance, disponibilité, fiabilité, traçabilité et maintenabilité.

Pour CyberShield Local, ces exigences sont particulièrement importantes : l'application traite des informations de cybersécurité appartenant à des organisations et exécute des contrôles techniques sur des domaines autorisés.

Les exigences sont donc classées en quatre niveaux :

- **Critique** : indispensable au MVP ;
- **Élevée** : indispensable avant mise en production ;
- **Moyenne** : importante pour les versions suivantes ;
- **Faible** : amélioration future.

---

# 2. Principes de sécurité

## ENF-SEC-001 — Sécurité par conception

**Priorité : Critique**

La sécurité doit être intégrée dès la conception et non ajoutée après le développement.

Toute fonctionnalité doit être conçue selon :

- moindre privilège ;
- défense en profondeur ;
- validation côté serveur ;
- minimisation des données ;
- séparation des responsabilités.

## ENF-SEC-002 — Zéro confiance implicite

**Priorité : Critique**

Le système ne doit jamais considérer comme fiable une requête uniquement parce qu'elle provient de l'interface frontend.

Les autorisations doivent être vérifiées côté backend.

## ENF-SEC-003 — Séparation des environnements

**Priorité : Élevée**

Les environnements développement, test et production doivent être séparés.

Les secrets et données de production ne doivent pas être réutilisés dans les environnements de développement.

---

# 3. Isolation multi-tenant

## ENF-TEN-001 — Isolation des organisations

**Priorité : Critique**

Les données de chaque organisation doivent être isolées logiquement.

Toute donnée métier doit être rattachée à une organisation lorsque cela est nécessaire.

## ENF-TEN-002 — Contrôle d'accès

**Priorité : Critique**

Une requête ne doit jamais pouvoir contourner l'isolation en modifiant un identifiant d'organisation dans une URL, un paramètre ou un payload.

Les contrôles doivent être effectués côté serveur.

## ENF-TEN-003 — RLS

**Priorité : Critique si Supabase est utilisé**

Si Supabase/PostgreSQL est utilisé, les Row Level Security Policies doivent contribuer à empêcher l'accès inter-organisations.

La RLS ne doit pas être considérée comme le seul mécanisme de sécurité : elle doit être complétée par les contrôles applicatifs.

## ENF-TEN-004 — Tests d'isolation

**Priorité : Critique**

Des tests automatisés doivent vérifier qu'un utilisateur de l'organisation A ne peut jamais accéder aux données de l'organisation B.

Ces tests doivent couvrir :

- lecture ;
- modification ;
- suppression ;
- export ;
- rapports ;
- résultats de scans ;
- journaux.

---

# 4. Authentification

## ENF-AUTH-001 — Authentification sécurisée

**Priorité : Critique**

L'authentification doit utiliser un mécanisme robuste et ne doit pas stocker les mots de passe en clair.

## ENF-AUTH-002 — MFA administrateur

**Priorité : Critique**

Le MFA est obligatoire pour les administrateurs dès le MVP.

## ENF-AUTH-003 — Gestion des sessions

**Priorité : Critique**

Les sessions doivent :

- avoir une durée contrôlée ;
- pouvoir être révoquées ;
- être invalidées après certaines opérations sensibles selon la politique retenue.

## ENF-AUTH-004 — Protection contre les abus

**Priorité : Élevée**

Les mécanismes d'authentification doivent être protégés contre :

- brute force ;
- credential stuffing ;
- abus de réinitialisation ;
- enumeration des comptes.

Des mécanismes de limitation de fréquence doivent être prévus.

---

# 5. Autorisations et RBAC

## ENF-RBAC-001 — RBAC côté serveur

**Priorité : Critique**

Les rôles doivent être vérifiés côté backend pour chaque opération sensible.

## ENF-RBAC-002 — Principe du moindre privilège

**Priorité : Critique**

Un utilisateur ne reçoit que les permissions nécessaires à son rôle.

## ENF-RBAC-003 — Escalade de privilèges

**Priorité : Critique**

Un utilisateur ne doit pas pouvoir :

- modifier son propre rôle pour obtenir des privilèges supplémentaires ;
- modifier le rôle d'un autre utilisateur sans permission ;
- accéder aux fonctions d'administration via une API non protégée.

## ENF-RBAC-004 — Révocation

**Priorité : Élevée**

La suppression ou désactivation d'un membre doit révoquer son accès aux ressources de l'organisation selon la politique de session.

---

# 6. Gestion des secrets

## ENF-SECRET-001 — Aucun secret dans le code

**Priorité : Critique**

Les secrets ne doivent jamais être stockés :

- dans le code source ;
- dans Git ;
- dans les fichiers frontend ;
- dans les logs.

## ENF-SECRET-002 — Variables d'environnement sécurisées

**Priorité : Critique**

Les secrets doivent être stockés dans un gestionnaire de secrets ou mécanisme sécurisé fourni par l'environnement de déploiement.

## ENF-SECRET-003 — Clés privées

**Priorité : Critique**

CyberShield ne doit jamais demander ou stocker les clés privées des certificats ou systèmes tiers dans le cadre du diagnostic passif MVP.

## ENF-SECRET-004 — Rotation

**Priorité : Élevée**

Les secrets importants doivent pouvoir être renouvelés sans modification du code.

---

# 7. Sécurité des API

## ENF-API-001 — Validation des entrées

**Priorité : Critique**

Toutes les données reçues par l'API doivent être validées côté serveur.

## ENF-API-002 — Protection contre les injections

**Priorité : Critique**

Les requêtes vers les bases de données et services doivent utiliser des mécanismes empêchant les injections.

## ENF-API-003 — Autorisation par ressource

**Priorité : Critique**

Chaque ressource demandée doit être vérifiée par rapport :

- à l'utilisateur ;
- à son organisation ;
- à son rôle ;
- à la ressource demandée.

## ENF-API-004 — Rate limiting

**Priorité : Élevée**

Les endpoints sensibles doivent disposer d'une limitation de fréquence adaptée.

Sont notamment concernés :

- authentification ;
- invitations ;
- lancement de scans ;
- génération de rapports ;
- export ;
- opérations d'administration.

## ENF-API-005 — Erreurs

**Priorité : Critique**

Les messages d'erreur destinés au client ne doivent pas exposer :

- secrets ;
- stack traces ;
- requêtes SQL ;
- informations internes inutiles ;
- données d'une autre organisation.

---

# 8. Sécurité du moteur d'analyse

Cette section est spécifique à CyberShield Local.

## ENF-SCAN-001 — Exécution isolée

**Priorité : Critique**

Les workers réalisant les contrôles techniques doivent être isolés du reste de l'application autant que possible.

## ENF-SCAN-002 — Cible autorisée

**Priorité : Critique**

Un worker ne doit analyser qu'une cible :

1. enregistrée ;
2. vérifiée ;
3. autorisée ;
4. associée à l'organisation qui a lancé l'analyse.

## ENF-SCAN-003 — Validation des cibles

**Priorité : Critique**

Les entrées de type domaine/URL doivent être validées avant leur transmission au worker.

Le système doit empêcher les comportements pouvant transformer un contrôle de domaine en accès arbitraire à des ressources internes.

## ENF-SCAN-004 — SSRF

**Priorité : Critique**

Le moteur d'analyse doit être conçu pour limiter les risques de SSRF.

Les accès vers :

- localhost ;
- réseaux privés ;
- interfaces d'administration ;
- métadonnées cloud ;
- adresses réservées ;

doivent être contrôlés ou interdits selon le type de contrôle.

## ENF-SCAN-005 — Limitation des ressources

**Priorité : Critique**

Chaque analyse doit disposer de limites :

- durée ;
- nombre de requêtes ;
- taille des réponses ;
- redirections ;
- consommation CPU ;
- mémoire ;
- nombre de tâches simultanées.

## ENF-SCAN-006 — Pas d'exploitation

**Priorité : Critique**

Le moteur MVP ne doit pas exploiter les vulnérabilités détectées.

Il doit rester limité aux contrôles passifs définis dans le périmètre.

## ENF-SCAN-007 — Journalisation des scans

**Priorité : Élevée**

Chaque analyse doit permettre de connaître :

- qui l'a lancée ;
- quand ;
- quelle cible ;
- quelle version du moteur ;
- quels contrôles ;
- quel résultat.

## ENF-SCAN-008 — Worker compromis

**Priorité : Élevée**

L'architecture doit limiter l'impact d'un worker compromis sur :

- la base de données ;
- les comptes utilisateurs ;
- les autres workers ;
- l'infrastructure principale.

---

# 9. Protection des données

## ENF-DATA-001 — Minimisation

**Priorité : Critique**

Seules les données nécessaires au fonctionnement du service doivent être collectées.

## ENF-DATA-002 — Chiffrement en transit

**Priorité : Critique**

Les communications externes doivent utiliser TLS.

## ENF-DATA-003 — Chiffrement au repos

**Priorité : Élevée**

Les données sensibles doivent bénéficier du chiffrement au repos fourni par l'infrastructure ou par l'application lorsque nécessaire.

## ENF-DATA-004 — Données personnelles

**Priorité : Critique**

Les données personnelles doivent être traitées selon les principes applicables du RGPD :

- finalité ;
- minimisation ;
- limitation de conservation ;
- sécurité ;
- droits des personnes.

## ENF-DATA-005 — Résultats de sécurité

**Priorité : Critique**

Les résultats d'analyse et informations de risque doivent être considérés comme des données sensibles du point de vue métier et protégés par les contrôles d'accès.

## ENF-DATA-006 — Suppression

**Priorité : Élevée**

Une politique documentée doit définir :

- quelles données sont supprimées ;
- quand ;
- lesquelles doivent être conservées pour la traçabilité ;
- comment les sauvegardes sont traitées.

---

# 10. Journalisation et audit

## ENF-AUDIT-001 — Journal d'audit

**Priorité : Critique**

Les opérations sensibles doivent être journalisées.

## ENF-AUDIT-002 — Intégrité

**Priorité : Élevée**

Les utilisateurs ordinaires ne doivent pas pouvoir modifier ou supprimer les journaux.

## ENF-AUDIT-003 — Informations minimales

**Priorité : Critique**

Un événement doit pouvoir contenir :

- utilisateur ;
- organisation ;
- action ;
- objet ;
- date/heure ;
- résultat.

## ENF-AUDIT-004 — Événements sensibles

**Priorité : Critique**

Doivent notamment être journalisés :

- connexion importante ;
- changement de rôle ;
- ajout/retrait d'un domaine ;
- lancement d'un scan ;
- modification d'une réponse ;
- modification d'un risque ;
- acceptation d'un risque ;
- génération d'un rapport ;
- export ;
- modification de paramètres de sécurité.

## ENF-AUDIT-005 — Absence de secrets

**Priorité : Critique**

Les logs ne doivent jamais contenir :

- mots de passe ;
- tokens ;
- clés privées ;
- secrets ;
- données sensibles non nécessaires.

---

# 11. Sécurité des rapports et exports

## ENF-REPORT-SEC-001 — Autorisation

**Priorité : Critique**

Un rapport ne peut être généré ou téléchargé que par un utilisateur autorisé de l'organisation.

## ENF-REPORT-SEC-002 — Isolation

**Priorité : Critique**

Un rapport ne doit contenir aucune donnée provenant d'une autre organisation.

## ENF-REPORT-SEC-003 — Fichiers temporaires

**Priorité : Élevée**

Les fichiers PDF temporaires doivent être protégés et supprimés selon une durée définie.

## ENF-REPORT-SEC-004 — Liens

**Priorité : Élevée**

Les liens de téléchargement doivent être protégés contre l'accès non autorisé et, lorsque nécessaire, avoir une durée de validité limitée.

---

# 12. Sauvegarde et restauration

## ENF-BACKUP-001 — Sauvegardes

**Priorité : Critique**

Les données essentielles doivent être sauvegardées selon une politique définie.

## ENF-BACKUP-002 — Isolation

**Priorité : Élevée**

Les sauvegardes doivent bénéficier de protections empêchant leur modification ou suppression non autorisée.

## ENF-BACKUP-003 — Test de restauration

**Priorité : Élevée**

Des tests de restauration doivent être réalisés périodiquement.

Une sauvegarde non testée ne doit pas être considérée comme pleinement fiable.

---

# 13. Disponibilité et résilience

## ENF-AVAIL-001 — Dégradation contrôlée

**Priorité : Élevée**

Si le moteur de scan est indisponible, l'application principale doit rester utilisable autant que possible.

## ENF-AVAIL-002 — Tâches asynchrones

**Priorité : Critique**

Les analyses et opérations longues doivent être exécutées via une file de tâches ou mécanisme équivalent.

## ENF-AVAIL-003 — Reprise

**Priorité : Élevée**

Une tâche échouée doit pouvoir être identifiée et, lorsque cela est sûr, relancée.

## ENF-AVAIL-004 — Idempotence

**Priorité : Élevée**

Les opérations pouvant être répétées ne doivent pas créer de doublons incohérents.

---

# 14. Performance

## ENF-PERF-001 — Interface

**Priorité : Élevée**

Les opérations courantes de consultation doivent fournir une réponse suffisamment rapide pour rester utilisables.

Les opérations longues ne doivent pas bloquer l'interface.

## ENF-PERF-002 — Scan

**Priorité : Élevée**

Le lancement d'un scan doit être rapide côté API ; l'exécution réelle est asynchrone.

## ENF-PERF-003 — Concurrence

**Priorité : Élevée**

Le système doit limiter le nombre de scans simultanés afin d'éviter une surcharge.

## ENF-PERF-004 — Pagination

**Priorité : Moyenne**

Les listes volumineuses doivent utiliser pagination ou chargement progressif.

---

# 15. Confidentialité et RGPD

## ENF-GDPR-001 — Finalité

**Priorité : Critique**

Chaque catégorie de données personnelles collectée doit avoir une finalité identifiée.

## ENF-GDPR-002 — Minimisation

**Priorité : Critique**

Aucune donnée personnelle ne doit être collectée uniquement parce qu'elle pourrait être utile ultérieurement.

## ENF-GDPR-003 — Conservation

**Priorité : Élevée**

Une durée ou règle de conservation doit être définie pour chaque catégorie de données.

## ENF-GDPR-004 — Droits

**Priorité : Élevée**

Le produit devra permettre de répondre aux demandes applicables concernant les données personnelles, selon le rôle du responsable de traitement et le cadre juridique retenu.

## ENF-GDPR-005 — Sensibilisation

**Priorité : Élevée**

Les données liées aux formations et quiz des collaborateurs doivent être limitées au nécessaire et leur usage doit être clairement défini.

---

# 16. Sécurité du développement

## ENF-DEV-001 — Revue de code

**Priorité : Élevée**

Les changements de code sensibles doivent être revus avant intégration.

## ENF-DEV-002 — Dépendances

**Priorité : Élevée**

Les dépendances doivent être suivies et mises à jour régulièrement.

## ENF-DEV-003 — Analyse automatisée

**Priorité : Élevée**

Le pipeline doit prévoir, selon les outils retenus :

- analyse des dépendances ;
- SAST ;
- détection de secrets ;
- tests ;
- contrôle de qualité.

## ENF-DEV-004 — Environnement de test

**Priorité : Critique**

Les tests doivent éviter d'utiliser de vraies données de production.

---

# 17. Sécurité de l'infrastructure

## ENF-INFRA-001 — Principe du moindre privilège

**Priorité : Critique**

Chaque service doit disposer uniquement des permissions nécessaires.

## ENF-INFRA-002 — Réseau

**Priorité : Élevée**

Les composants internes doivent être isolés lorsque nécessaire.

## ENF-INFRA-003 — Base de données

**Priorité : Critique**

La base de données ne doit pas être exposée directement à Internet si cela n'est pas nécessaire.

## ENF-INFRA-004 — Secrets d'infrastructure

**Priorité : Critique**

Les credentials de base de données, stockage, emails et services tiers doivent être protégés.

## ENF-INFRA-005 — Mises à jour

**Priorité : Élevée**

Les composants d'infrastructure doivent être maintenus à jour.

---

# 18. Sécurité du frontend

## ENF-FE-001 — Pas de confiance côté client

**Priorité : Critique**

Le frontend ne doit jamais être considéré comme une source fiable pour :

- rôle ;
- organisation ;
- permissions ;
- score ;
- résultat de scan.

## ENF-FE-002 — XSS

**Priorité : Critique**

Les données utilisateur affichées doivent être correctement traitées afin de limiter les risques XSS.

## ENF-FE-003 — Stockage local

**Priorité : Élevée**

Les informations sensibles ne doivent pas être stockées inutilement dans le navigateur.

## ENF-FE-004 — CSP

**Priorité : Élevée**

Une Content Security Policy adaptée doit être envisagée pour l'application web.

---

# 19. Sécurité des communications

## ENF-NET-001 — HTTPS

**Priorité : Critique**

L'application doit être accessible exclusivement via HTTPS en production.

## ENF-NET-002 — TLS

**Priorité : Critique**

Les versions et suites cryptographiques obsolètes doivent être évitées.

## ENF-NET-003 — Cookies

**Priorité : Critique si cookies utilisés**

Les cookies d'authentification doivent utiliser les attributs de sécurité appropriés, notamment :

- Secure ;
- HttpOnly ;
- SameSite adapté.

---

# 20. Sécurité opérationnelle

## ENF-OPS-001 — Monitoring

**Priorité : Élevée**

Les composants critiques doivent être surveillés.

## ENF-OPS-002 — Alertes

**Priorité : Élevée**

Des alertes doivent pouvoir signaler :

- erreurs répétées ;
- échecs de scans ;
- comportement anormal ;
- surcharge ;
- événements de sécurité.

## ENF-OPS-003 — Incident interne

**Priorité : Élevée**

Une procédure interne doit exister pour traiter un incident affectant CyberShield lui-même.

---

# 21. Qualité et tests

## ENF-TEST-001 — Tests unitaires

**Priorité : Critique**

Les composants critiques doivent être couverts par des tests unitaires.

## ENF-TEST-002 — Tests d'intégration

**Priorité : Critique**

Les interactions entre :

- API ;
- base de données ;
- authentification ;
- scoring ;
- moteur de scan ;
- file de tâches ;

doivent être testées.

## ENF-TEST-003 — Tests de sécurité

**Priorité : Critique**

Le produit doit faire l'objet de tests portant notamment sur :

- contrôle d'accès ;
- isolation multi-tenant ;
- injections ;
- XSS ;
- CSRF selon architecture ;
- SSRF ;
- gestion des sessions ;
- rate limiting ;
- exposition des erreurs ;
- permissions.

## ENF-TEST-004 — Tests de régression

**Priorité : Élevée**

Une modification du scoring ou des règles métier doit être couverte par des tests de régression.

---

# 22. Maintenabilité

## ENF-MAINT-001 — Architecture modulaire

**Priorité : Élevée**

Les composants doivent être suffisamment séparés pour permettre l'évolution indépendante :

- questionnaire ;
- scoring ;
- risques ;
- recommandations ;
- scans ;
- rapports ;
- notifications.

## ENF-MAINT-002 — Versionnement

**Priorité : Critique**

Le code et les modèles de diagnostic doivent être versionnés.

## ENF-MAINT-003 — Documentation

**Priorité : Élevée**

Les composants importants doivent disposer d'une documentation permettant leur maintenance.

---

# 23. Traçabilité du diagnostic

## ENF-TRACE-001 — Version du moteur

**Priorité : Critique**

Chaque résultat technique doit pouvoir être associé à une version du moteur ayant effectué le contrôle.

## ENF-TRACE-002 — Version du référentiel

**Priorité : Critique**

Chaque score doit être associé à une version du référentiel et du modèle de scoring.

## ENF-TRACE-003 — Reproductibilité

**Priorité : Élevée**

Les résultats historiques doivent rester interprétables même après évolution des règles.

---

# 24. Critères non fonctionnels minimaux du MVP

Le MVP ne pourra pas être considéré comme prêt à être utilisé par de vraies organisations si les conditions suivantes ne sont pas satisfaites :

- isolation multi-tenant testée ;
- RBAC côté serveur ;
- MFA administrateur ;
- secrets absents du code ;
- HTTPS en production ;
- validation des entrées ;
- rate limiting sur les endpoints sensibles ;
- protection contre SSRF du moteur de scan ;
- workers isolés autant que possible ;
- limites de ressources des scans ;
- journalisation des opérations sensibles ;
- absence de secrets dans les logs ;
- sauvegardes ;
- tests de restauration ;
- tests automatisés critiques ;
- tests de sécurité essentiels ;
- versionnement du scoring et du moteur ;
- politique minimale de conservation des données ;
- mécanisme de révocation des sessions ;
- aucune analyse d'une cible non vérifiée ;
- aucune exploitation ou action intrusive dans le MVP.

---

# 25. Points à décider avant la conception technique

Les éléments suivants doivent être arrêtés avant de figer l'architecture :

1. fournisseur d'authentification ;
2. stratégie exacte de session ;
3. mécanisme MFA ;
4. base de données ;
5. politique RLS si Supabase est retenu ;
6. système de file de tâches ;
7. environnement d'exécution des workers ;
8. mécanisme d'isolation des workers ;
9. stockage des rapports ;
10. fournisseur d'envoi d'emails ;
11. mécanisme de secrets ;
12. politique de sauvegarde ;
13. durée de conservation des données ;
14. stratégie de monitoring ;
15. politique de journalisation ;
16. architecture frontend/backend ;
17. modèle de déploiement ;
18. limites de ressources des scans ;
19. politique de vérification des domaines ;
20. exigences de disponibilité du MVP.

---

# 26. Principe directeur

CyberShield Local doit être conçu selon une règle fondamentale :

> **Le système qui analyse la sécurité des autres organisations ne doit jamais devenir lui-même une nouvelle surface d'attaque importante pour ces organisations.**

La sécurité doit donc être appliquée à trois niveaux :

```text
Utilisateur
    ↓
Application / API
    ↓
Moteur de diagnostic
    ↓
Infrastructure
```
