from pathlib import Path
import zipfile

base = Path("/mnt/data")

phase5 = """# Phase 5 — Exigences non fonctionnelles — CyberShield

## 1. Objectif

Les exigences non fonctionnelles définissent les qualités que CyberShield doit respecter indépendamment de ses fonctionnalités métier.

Elles sont particulièrement importantes car CyberShield traite des données de cybersécurité d'entreprises et exécute des contrôles techniques sur des domaines autorisés.

---

## 2. Priorités

- **Critique** : obligatoire pour le MVP.
- **Élevée** : obligatoire avant une mise en production réelle.
- **Moyenne** : à intégrer progressivement.
- **Faible** : amélioration future.

---

# 3. Sécurité

## ENF-SEC-001 — Sécurité par conception

**Priorité : Critique**

La sécurité doit être prise en compte dès la conception de chaque composant.

Principes :

- moindre privilège ;
- défense en profondeur ;
- validation côté serveur ;
- minimisation des données ;
- séparation des responsabilités.

## ENF-SEC-002 — Confiance minimale

**Priorité : Critique**

Le frontend ne doit jamais être considéré comme une source de confiance pour les rôles, permissions, scores ou identifiants d'organisation.

Toutes les décisions de sécurité doivent être prises ou vérifiées côté serveur.

## ENF-SEC-003 — Isolation des environnements

**Priorité : Élevée**

Les environnements développement, test et production doivent être séparés.

---

# 4. Isolation multi-tenant

## ENF-TEN-001 — Isolation des organisations

**Priorité : Critique**

Une organisation ne doit jamais pouvoir accéder aux données d'une autre organisation.

Cette exigence concerne :

- utilisateurs ;
- questionnaires ;
- réponses ;
- preuves ;
- diagnostics ;
- résultats techniques ;
- risques ;
- recommandations ;
- actions ;
- rapports ;
- journaux.

## ENF-TEN-002 — Contrôle serveur

**Priorité : Critique**

L'organisation associée à une requête doit être déterminée et contrôlée côté serveur.

Modifier un `organization_id` dans une requête ne doit jamais permettre un accès inter-tenant.

## ENF-TEN-003 — Tests d'isolation

**Priorité : Critique**

Des tests doivent vérifier les opérations de lecture, modification, suppression et export entre organisations.

---

# 5. Authentification et autorisation

## ENF-AUTH-001 — Authentification sécurisée

**Priorité : Critique**

Les mots de passe ne doivent jamais être stockés en clair.

## ENF-AUTH-002 — MFA

**Priorité : Critique**

Le MFA est obligatoire pour les administrateurs du MVP.

## ENF-AUTH-003 — Sessions

**Priorité : Critique**

Les sessions doivent pouvoir être :

- expirées ;
- révoquées ;
- invalidées après certaines opérations sensibles.

## ENF-AUTH-004 — Protection contre les abus

**Priorité : Élevée**

L'authentification doit être protégée contre le brute force, le credential stuffing et les abus de réinitialisation.

## ENF-RBAC-001 — RBAC côté serveur

**Priorité : Critique**

Les permissions doivent être vérifiées côté serveur pour chaque opération sensible.

## ENF-RBAC-002 — Moindre privilège

**Priorité : Critique**

Chaque rôle ne doit disposer que des permissions nécessaires.

---

# 6. Gestion des secrets

## ENF-SECRET-001 — Aucun secret dans le code

**Priorité : Critique**

Les secrets ne doivent jamais être présents dans Git, le frontend ou les logs.

## ENF-SECRET-002 — Gestion sécurisée

**Priorité : Critique**

Les secrets doivent être stockés dans un mécanisme de gestion des secrets adapté à l'infrastructure.

## ENF-SECRET-003 — Clés privées

**Priorité : Critique**

CyberShield ne doit pas demander ni stocker de clés privées de certificats ou de systèmes tiers dans le cadre du MVP.

---

# 7. Sécurité des API

## ENF-API-001 — Validation des entrées

**Priorité : Critique**

Toutes les données reçues par l'API doivent être validées côté serveur.

## ENF-API-002 — Injection

**Priorité : Critique**

Les accès à la base de données doivent utiliser des mécanismes empêchant les injections.

## ENF-API-003 — Autorisation par ressource

**Priorité : Critique**

Chaque ressource doit être vérifiée par rapport à l'utilisateur, son organisation et son rôle.

## ENF-API-004 — Rate limiting

**Priorité : Élevée**

Les endpoints sensibles doivent disposer d'une limitation de fréquence.

## ENF-API-005 — Gestion des erreurs

**Priorité : Critique**

Les erreurs ne doivent pas exposer de secrets, stack traces ou informations internes inutiles.

---

# 8. Sécurité du moteur de diagnostic

## ENF-SCAN-001 — Isolation des workers

**Priorité : Critique**

Les workers réalisant les diagnostics doivent être isolés autant que possible de l'application principale.

## ENF-SCAN-002 — Cibles autorisées

**Priorité : Critique**

Un worker ne peut analyser qu'une cible :

- enregistrée ;
- vérifiée ;
- autorisée ;
- associée à l'organisation concernée.

## ENF-SCAN-003 — Protection SSRF

**Priorité : Critique**

Le moteur doit empêcher qu'une fonctionnalité de diagnostic de domaine soit détournée pour accéder à des ressources internes.

Les adresses localhost, réseaux privés, interfaces d'administration et services de métadonnées doivent être contrôlés ou interdits selon le contrôle exécuté.

## ENF-SCAN-004 — Limitation des ressources

**Priorité : Critique**

Chaque analyse doit avoir des limites de :

- durée ;
- nombre de requêtes ;
- taille des réponses ;
- redirections ;
- mémoire ;
- CPU ;
- tâches simultanées.

## ENF-SCAN-005 — Absence d'exploitation

**Priorité : Critique**

Le moteur MVP ne doit pas exploiter les vulnérabilités détectées.

## ENF-SCAN-006 — Traçabilité

**Priorité : Élevée**

Chaque diagnostic doit être associé à :

- la cible ;
- l'utilisateur ;
- la date ;
- la version du moteur ;
- les contrôles exécutés ;
- les résultats.

---

# 9. Protection des données

## ENF-DATA-001 — Minimisation

**Priorité : Critique**

Seules les données nécessaires au service doivent être collectées.

## ENF-DATA-002 — Chiffrement en transit

**Priorité : Critique**

Les communications doivent utiliser TLS en production.

## ENF-DATA-003 — Chiffrement au repos

**Priorité : Élevée**

Les données sensibles doivent bénéficier d'un chiffrement au repos adapté à l'infrastructure.

## ENF-DATA-004 — Données personnelles

**Priorité : Critique**

Le traitement des données personnelles doit respecter les principes applicables du RGPD.

## ENF-DATA-005 — Conservation

**Priorité : Élevée**

Une durée de conservation doit être définie pour chaque catégorie de données.

---

# 10. Journalisation

## ENF-AUDIT-001 — Journal d'audit

**Priorité : Critique**

Les opérations sensibles doivent être journalisées.

## ENF-AUDIT-002 — Intégrité

**Priorité : Élevée**

Les utilisateurs ne doivent pas pouvoir modifier ou supprimer les journaux selon leurs permissions ordinaires.

## ENF-AUDIT-003 — Informations minimales

**Priorité : Critique**

Un événement doit contenir au minimum :

- utilisateur ;
- organisation ;
- action ;
- objet ;
- date/heure ;
- résultat.

## ENF-AUDIT-004 — Pas de secrets

**Priorité : Critique**

Les logs ne doivent jamais contenir de mots de passe, tokens, clés privées ou secrets.

---

# 11. Rapports et exports

## ENF-REPORT-001 — Autorisation

**Priorité : Critique**

Un rapport ne peut être consulté ou téléchargé que par un utilisateur autorisé.

## ENF-REPORT-002 — Isolation

**Priorité : Critique**

Un rapport ne doit contenir aucune donnée d'une autre organisation.

## ENF-REPORT-003 — Fichiers temporaires

**Priorité : Élevée**

Les fichiers temporaires doivent être protégés et supprimés selon une politique définie.

---

# 12. Disponibilité et résilience

## ENF-AVAIL-001 — Dégradation contrôlée

**Priorité : Élevée**

L'indisponibilité du moteur de diagnostic ne doit pas rendre inutilement indisponible l'application principale.

## ENF-AVAIL-002 — Exécution asynchrone

**Priorité : Critique**

Les diagnostics doivent être exécutés en arrière-plan.

## ENF-AVAIL-003 — Reprise

**Priorité : Élevée**

Une analyse échouée doit pouvoir être identifiée et, lorsque cela est pertinent, relancée.

## ENF-AVAIL-004 — Idempotence

**Priorité : Élevée**

Les opérations répétables ne doivent pas générer de doublons incohérents.

---

# 13. Performance

## ENF-PERF-001 — Interface

**Priorité : Élevée**

Les opérations courantes de consultation doivent rester suffisamment rapides pour une utilisation confortable.

## ENF-PERF-002 — Diagnostics

**Priorité : Élevée**

Le lancement d'un diagnostic doit répondre rapidement côté API ; l'analyse réelle est asynchrone.

## ENF-PERF-003 — Concurrence

**Priorité : Élevée**

Le nombre de diagnostics simultanés doit être limité.

## ENF-PERF-004 — Pagination

**Priorité : Moyenne**

Les listes importantes doivent utiliser pagination ou chargement progressif.

---

# 14. Sauvegarde

## ENF-BACKUP-001 — Sauvegardes

**Priorité : Critique**

Les données essentielles doivent être sauvegardées régulièrement.

## ENF-BACKUP-002 — Protection

**Priorité : Élevée**

Les sauvegardes doivent être protégées contre les suppressions et modifications non autorisées.

## ENF-BACKUP-003 — Restauration

**Priorité : Élevée**

Des tests de restauration doivent être réalisés périodiquement.

---

# 15. Développement sécurisé

## ENF-DEV-001 — Revue de code

**Priorité : Élevée**

Les modifications sensibles doivent faire l'objet d'une revue.

## ENF-DEV-002 — Dépendances

**Priorité : Élevée**

Les dépendances doivent être surveillées et mises à jour.

## ENF-DEV-003 — CI/CD sécurisé

**Priorité : Élevée**

Le pipeline doit prévoir progressivement :

- tests ;
- analyse des dépendances ;
- SAST ;
- détection de secrets ;
- contrôles de qualité.

## ENF-DEV-004 — Données de test

**Priorité : Critique**

Les environnements de test ne doivent pas utiliser inutilement des données réelles de production.

---

# 16. Tests de sécurité

## ENF-TEST-001 — Tests unitaires

**Priorité : Critique**

Les composants critiques doivent disposer de tests unitaires.

## ENF-TEST-002 — Tests d'intégration

**Priorité : Critique**

Les interactions entre API, base de données, authentification, scoring et moteur de diagnostic doivent être testées.

## ENF-TEST-003 — Tests de sécurité

**Priorité : Critique**

Le MVP doit être testé notamment contre :

- contrôle d'accès insuffisant ;
- isolation multi-tenant ;
- injections ;
- XSS ;
- SSRF ;
- problèmes de session ;
- rate limiting insuffisant ;
- exposition d'informations sensibles.

---

# 17. Traçabilité et versionnement

## ENF-TRACE-001 — Version du moteur

**Priorité : Critique**

Chaque résultat technique doit conserver la version du moteur utilisé.

## ENF-TRACE-002 — Version du référentiel

**Priorité : Critique**

Chaque diagnostic et score doit conserver la version du référentiel et du modèle de scoring.

## ENF-TRACE-003 — Historique stable

**Priorité : Élevée**

Une évolution future du scoring ne doit pas modifier silencieusement les résultats historiques.

---

# 18. Maintenabilité

## ENF-MAINT-001 — Modularité

**Priorité : Élevée**

Les composants questionnaire, scoring, risques, recommandations, diagnostics et rapports doivent être suffisamment découplés.

## ENF-MAINT-002 — Documentation

**Priorité : Élevée**

Les composants critiques doivent être documentés.

## ENF-MAINT-003 — Observabilité

**Priorité : Élevée**

Les erreurs et performances des composants critiques doivent pouvoir être observées.

---

# 19. Critères de qualité du MVP

Le MVP ne doit pas être considéré comme prêt pour de vraies entreprises si les conditions suivantes ne sont pas satisfaites :

- isolation multi-tenant testée ;
- RBAC côté serveur ;
- MFA administrateur ;
- HTTPS ;
- secrets protégés ;
- validation des entrées ;
- rate limiting ;
- protection SSRF ;
- isolation des workers ;
- limites de ressources ;
- journalisation ;
- sauvegardes ;
- tests de restauration ;
- tests de sécurité essentiels ;
- versionnement du scoring et du moteur ;
- aucune analyse d'une cible non vérifiée ;
- aucune exploitation intrusive.

---

# 20. Points à figer avant conception technique

Les éléments suivants devront être décidés lors de la phase de conception :

1. fournisseur d'authentification ;
2. stratégie de session ;
3. mécanisme MFA ;
4. base de données ;
5. stratégie RLS ;
6. système de file de tâches ;
7. environnement d'exécution des workers ;
8. mécanisme d'isolation ;
9. stockage des rapports ;
10. gestionnaire de secrets ;
11. stratégie de sauvegarde ;
12. monitoring ;
13. conservation des données ;
14. limites exactes des diagnostics ;
15. architecture de déploiement.

---

# 21. Principe directeur

CyberShield doit respecter le principe suivant :

> **L'outil chargé d'améliorer la sécurité des PME/TPE ne doit pas devenir lui-même une nouvelle surface d'attaque majeure.**

La sécurité doit donc être appliquée à chaque couche :

```text
Utilisateur
    ↓
Frontend
    ↓
API / Backend
    ↓
Base de données
    ↓
File de tâches
    ↓
Workers de diagnostic
    ↓
Infrastructure
```
