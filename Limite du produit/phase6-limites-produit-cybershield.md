# Phase 6 — Limites du produit — CyberShield

## 1. Objectif

Définir clairement ce que CyberShield fait, ce qu'il ne fait pas et jusqu'où le produit peut aller.

Cette définition évite l'élargissement incontrôlé du MVP, les promesses excessives et les ambiguïtés entre diagnostic automatisé et expertise.

---

## 2. Positionnement

CyberShield est un outil destiné principalement aux TPE et PME permettant de :

1. évaluer leur maturité cybersécurité ;
2. effectuer certains contrôles techniques non intrusifs ;
3. identifier et prioriser les risques ;
4. proposer des recommandations ;
5. suivre les actions de remédiation ;
6. mesurer l'évolution dans le temps.

CyberShield est un **outil d'aide à l'évaluation et à l'amélioration de la cybersécurité**.

Il ne remplace pas systématiquement un expert, un audit ou un pentest.

---

## 3. Limites du diagnostic de maturité

### LIM-MAT-001 — Auto-évaluation
Une partie du diagnostic repose sur les déclarations de l'organisation. Le système ne peut donc pas garantir qu'une réponse déclarative est réellement conforme.

### LIM-MAT-002 — « Je ne sais pas »
Une réponse « Je ne sais pas » représente une incertitude, et non une preuve de conformité ou de non-conformité.

### LIM-MAT-003 — « Non applicable »
Une réponse « Non applicable » doit être justifiée lorsque nécessaire et ne doit pas être utilisée pour augmenter artificiellement le score.

### LIM-MAT-004 — Référentiel
Le score dépend du référentiel et du modèle de scoring CyberShield. Il ne constitue pas une mesure universelle de la sécurité.

---

## 4. Limites du diagnostic technique

### LIM-SCAN-001 — Contrôles passifs
Le MVP se limite aux contrôles explicitement prévus, notamment DNS, SPF, DMARC, DKIM lorsque possible, TLS, HTTPS, HSTS, certains en-têtes HTTP et DNSSEC.

### LIM-SCAN-002 — Pas de pentest
CyberShield ne réalise pas de test d'intrusion dans le MVP.

Il ne doit pas :
- exploiter une vulnérabilité ;
- obtenir un accès non autorisé ;
- tester des mots de passe ;
- contourner une authentification ;
- exécuter du code sur une cible.

### LIM-SCAN-003 — Pas de scan agressif
Le MVP n'effectue pas de scan massif de ports, fuzzing agressif, crawling intensif, exploitation automatisée ou brute force.

### LIM-SCAN-004 — Cible autorisée
Un diagnostic technique ne peut être exécuté que sur une cible explicitement enregistrée et vérifiée.

### LIM-SCAN-005 — Périmètre limité
L'association d'un domaine à une organisation ne signifie pas que CyberShield peut analyser automatiquement toute l'infrastructure liée à ce domaine.

---

## 5. Limites concernant les vulnérabilités

CyberShield peut identifier certains signaux de mauvaise configuration ou d'exposition, mais ne garantit pas la découverte de toutes les vulnérabilités.

Il ne garantit notamment pas l'absence de :
- CVE ;
- compromission ;
- malware ;
- backdoor ;
- vulnérabilité logique ;
- vulnérabilité métier ;
- compte compromis.

---

## 6. Limites concernant les systèmes internes

Le MVP ne réalise pas automatiquement un audit complet des :

- postes de travail ;
- serveurs ;
- Active Directory ;
- équipements réseau ;
- pare-feu ;
- VPN ;
- Wi-Fi ;
- applications internes ;
- systèmes industriels ;
- terminaux mobiles.

---

## 7. Limites concernant les services cloud

Le MVP ne garantit pas automatiquement la sécurité des services cloud utilisés par l'entreprise.

Sont notamment hors périmètre initial :
- Google Workspace ;
- Microsoft 365 ;
- AWS ;
- Azure ;
- OVHcloud ;
- autres SaaS.

La présence d'un service cloud ne signifie pas qu'il a été audité par CyberShield.

---

## 8. Limites concernant les sauvegardes

Le MVP peut interroger l'organisation sur ses sauvegardes et éventuellement contrôler certains éléments, mais ne garantit pas automatiquement que :

- les sauvegardes existent réellement ;
- elles sont restaurables ;
- elles sont complètes ;
- elles sont protégées contre les ransomwares ;
- elles sont correctement isolées.

---

## 9. Limites du scoring

### LIM-SCORE-001 — Pas de certification
Le score CyberShield n'est pas une certification.

### LIM-SCORE-002 — Pas de conformité automatique
Un bon score ne signifie pas automatiquement que l'entreprise est conforme au RGPD, à NIS2, à ISO 27001, aux référentiels ANSSI ou à des exigences sectorielles.

### LIM-SCORE-003 — Score contextuel
Le score dépend du contexte de l'organisation et du référentiel CyberShield. Il ne doit pas être comparé sans précaution entre entreprises différentes.

### LIM-SCORE-004 — Risque critique
Un score élevé ne doit pas masquer l'existence d'un risque critique. Les risques prioritaires doivent être affichés séparément.

---

## 10. Limites des recommandations

Les recommandations sont générées à partir des observations disponibles.

Elles constituent des orientations et ne garantissent pas qu'une correction donnée éliminera totalement le risque.

Certaines recommandations peuvent nécessiter :
- validation par un professionnel ;
- analyse du contexte ;
- intervention d'un administrateur ;
- modification d'infrastructure ;
- solution tierce.

---

## 11. Limites du plan d'action

CyberShield peut suivre une action mais ne garantit pas qu'elle a été correctement réalisée lorsqu'elle repose uniquement sur une déclaration utilisateur.

Lorsqu'un contrôle automatisable existe, une nouvelle vérification peut être utilisée.

```text
Action déclarée corrigée
        ≠
Correction techniquement prouvée
```

---

## 12. Limites de l'automatisation

Le MVP ne doit pas effectuer automatiquement des changements potentiellement dangereux sur l'infrastructure du client.

Sont notamment exclus :
- modification DNS ;
- modification de firewall ;
- création ou suppression de comptes ;
- modification de politiques Microsoft 365 ;
- modification de configuration cloud ;
- installation de logiciels ;
- modification de serveurs ;
- correction automatique de vulnérabilités.

---

## 13. Limites de la sensibilisation

Le module de sensibilisation permet de diffuser des contenus et suivre certaines activités.

Il ne garantit pas :
- l'assimilation réelle des notions ;
- l'application des bonnes pratiques ;
- l'absence future d'erreur humaine.

La simulation de phishing est hors périmètre du MVP.

---

## 14. Limites des rapports

Un rapport CyberShield représente l'état de l'organisation au moment du diagnostic.

Il peut devenir obsolète lorsque :
- l'infrastructure change ;
- de nouveaux services sont déployés ;
- une vulnérabilité apparaît ;
- une configuration est modifiée ;
- le contexte de menace évolue.

Le rapport ne constitue donc pas une garantie permanente de sécurité.

---

## 15. Limites temporelles

Les résultats sont associés à une date et à une version du moteur.

Un résultat ancien ne doit pas être présenté comme un état actuel sans indication de sa date.

---

## 16. Limites du périmètre organisationnel

Le MVP est conçu autour d'une organisation et de ses utilisateurs autorisés.

Les structures complexes pourront nécessiter des évolutions pour gérer :
- groupes ;
- filiales ;
- plusieurs entités juridiques ;
- plusieurs environnements ;
- plusieurs domaines ;
- plusieurs responsables sécurité.

Ces besoins ne doivent pas être implicitement ajoutés au MVP.

---

## 17. Hors périmètre explicite du MVP

- pentest ;
- exploitation de vulnérabilités ;
- scan intrusif ;
- scan massif de ports ;
- brute force ;
- phishing simulé ;
- remédiation automatique ;
- intégrations cloud avancées ;
- Microsoft 365 ;
- Google Workspace ;
- audit complet des postes ;
- audit complet Active Directory ;
- audit réseau interne ;
- analyse complète des sauvegardes ;
- SIEM ;
- EDR ;
- antivirus ;
- détection d'incidents en temps réel ;
- réponse automatique à incident ;
- certification ;
- audit réglementaire complet ;
- SOC complet.

---

## 18. Limites légales et d'autorisation

CyberShield ne doit analyser que des ressources pour lesquelles l'organisation dispose d'une autorisation légitime.

La vérification technique du domaine permet de contrôler le périmètre, mais ne doit pas être considérée comme une preuve juridique universelle de propriété.

L'utilisateur reste responsable de l'autorisation d'analyse des ressources soumises.

---

## 19. Ce que CyberShield ne promet pas

CyberShield ne doit jamais promettre :

- « Votre entreprise est sécurisée. »
- « Votre entreprise est invulnérable. »
- « Aucun attaquant ne peut vous compromettre. »
- « Votre entreprise est automatiquement conforme au RGPD/NIS2/ISO 27001. »
- « Le diagnostic remplace un pentest. »
- « Le score garantit votre niveau réel de sécurité. »

Le positionnement doit rester :

> **CyberShield aide les TPE/PME à identifier leurs principales faiblesses de cybersécurité, à les prioriser et à suivre leur amélioration.**

---

## 20. Limites techniques du produit

Un diagnostic peut produire :

- résultat inconnu ;
- résultat incomplet ;
- erreur temporaire ;
- contrôle impossible ;
- information nécessitant une vérification humaine.

Le système ne doit jamais transformer automatiquement une absence d'information en preuve de vulnérabilité.

---

## 21. Frontière entre automatisation et expertise

```text
                 CYBERSHIELD
                      │
        ┌─────────────┴─────────────┐
        │                           │
     AUTOMATISÉ                 HUMAIN
        │                           │
 Questionnaire                Validation
 Contrôles passifs            Contexte métier
 Scoring                      Arbitrage
 Priorisation                 Expertise
 Recontrôles                  Décisions
        │                           │
        └─────────────┬─────────────┘
                      ↓
              AMÉLIORATION CONTINUE
```

CyberShield automatise l'évaluation et le suivi, mais ne remplace pas l'expertise humaine lorsque celle-ci est nécessaire.

---

## 22. Gestion de l'évolution du périmètre

Toute nouvelle fonctionnalité proposée pendant le développement doit être classée :

1. **MVP** — indispensable au produit initial ;
2. **Post-MVP** — pertinente mais non nécessaire au lancement ;
3. **Hors produit** — incompatible avec le positionnement ;
4. **À étudier** — nécessite une analyse de sécurité, juridique ou technique.

Aucune fonctionnalité Post-MVP ne doit être ajoutée au MVP uniquement parce qu'elle est techniquement réalisable.

---

## 23. Critère de validation du périmètre

Chaque fonctionnalité du MVP doit posséder :

- un objectif ;
- un utilisateur concerné ;
- une règle métier ;
- une exigence fonctionnelle ;
- des exigences non fonctionnelles ;
- des critères d'acceptation ;
- une limite clairement définie.

---

## 24. Positionnement final du MVP

```text
ÉVALUER
   ↓
DÉTECTER
   ↓
PRIORISER
   ↓
RECOMMANDER
   ↓
AGIR
   ↓
RECONTRÔLER
   ↓
MESURER L'ÉVOLUTION
```

Avec une frontière claire :

```text
CyberShield ≠ Pentest
CyberShield ≠ SOC
CyberShield ≠ EDR
CyberShield ≠ Antivirus
CyberShield ≠ Certification
CyberShield ≠ Audit réglementaire complet
```

CyberShield est un **outil de diagnostic et de pilotage de la cybersécurité adapté aux TPE/PME**.
