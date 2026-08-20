# Ressources utiles — CyberShield Local

> **Version :** 1.0  
> **Date :** 13 août 2026

## 1. Objectif du document

Ce document rassemble les ressources utiles pour concevoir, développer, sécuriser, tester et documenter CyberShield Local.

Les ressources sont classées par thème afin de faciliter leur utilisation pendant les différentes phases du projet :

- cadrage et cybersécurité des TPE/PME ;
- gestion des risques ;
- sécurité des applications web ;
- DNS, email, TLS et HTTPS ;
- développement avec Node.js ;
- Supabase et PostgreSQL ;
- déploiement cloud et DevSecOps ;
- conformité et protection des données ;
- tests et qualité ;
- recherche utilisateur et validation du produit.

## 2. Ressources institutionnelles et cybersécurité des TPE/PME

### ANSSI et MesServicesCyber

- [MesServicesCyber — catalogue de services et ressources](https://messervices.cyber.gouv.fr/catalogue) : ressources, guides et services de l’ANSSI et de ses partenaires.
- [MesServicesCyber — commencer en cybersécurité](https://messervices.cyber.gouv.fr/parcours-debuter) : parcours guidé pour les organisations qui débutent.
- [MesServicesCyber — approfondir](https://messervices.cyber.gouv.fr/parcours-approfondir) : ressources avancées pour améliorer la posture de sécurité.
- [MesServicesCyber — prestataires labellisés](https://messervices.cyber.gouv.fr/prestataires-labellises) : annuaire de prestataires pouvant accompagner les organisations.
- [Guide des bonnes pratiques informatiques de l’ANSSI](https://messervices.cyber.gouv.fr/guides/guide-des-bonnes-pratiques-de-linformatique) : bonnes pratiques adaptées aux organisations.
- [Guides ANSSI](https://cyber.gouv.fr/publications) : guides et publications officielles.
- [MonAideCyber](https://monaide.cyber.gouv.fr/) : ressources autour du diagnostic et de l’accompagnement cyber.
- [France Num — améliorer la cybersécurité d’une TPE](https://www.francenum.gouv.fr/guides-et-conseils/protection-contre-les-risques/cybersecurite/ameliorer-la-cybersecurite-de-sa-tpe) : conseils accessibles aux petites entreprises.
- [France Num — diagnostic cybersécurité](https://www.francenum.gouv.fr/guides-et-conseils/strategie-numerique/diagnostic-numerique/diagnostic-cybersecurite-un) : exemple d’accompagnement destiné aux PME.
- [Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/) : conseils, assistance et contenus de sensibilisation.
- [17Cyber](https://17cyber.gouv.fr/) : dispositif d’assistance pour les victimes ou personnes confrontées à une situation cyber.

### Référentiels et gestion des risques

- [Guide EBIOS Risk Manager — ANSSI](https://messervices.cyber.gouv.fr/documents-guides/250129_np_anssi_guide_ebios_fr_final_collection_WEB.pdf) : référence pour structurer l’analyse et le traitement des risques.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) : cadre de référence pour identifier, protéger, détecter, répondre et rétablir.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/publications/cybersecurity-framework-csf-20) : version récente du cadre NIST.
- [NIST Small Business Cybersecurity Corner](https://www.nist.gov/itl/smallbusinesscyber) : ressources destinées aux petites entreprises.
- [ISO/IEC 27001 — ISO](https://www.iso.org/isoiec-27001-information-security.html) : système de management de la sécurité de l’information.
- [CIS Controls](https://www.cisecurity.org/controls) : contrôles de sécurité priorisés.
- [MITRE ATT&CK](https://attack.mitre.org/) : base de connaissances sur les tactiques et techniques adverses.

## 3. Sécurité des applications web

### OWASP

- [OWASP Top 10](https://owasp.org/www-project-top-ten/) : principaux risques des applications web.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) : exigences de vérification de sécurité pour les applications et services web. [web:73]
- [OWASP ASVS — exigences](https://owasp.org/www-project-developer-guide/draft/requirements/asvs/) : exigences organisées par domaine, notamment authentification, contrôle d’accès, protection des données, API et configuration. [web:75]
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) : fiches pratiques de développement sécurisé.
- [OWASP API Security Top 10](https://owasp.org/API-Security/) : risques spécifiques aux API.
- [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling) : méthode pour identifier les menaces dès la conception.
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) : analyse des dépendances vulnérables.
- [OWASP ZAP](https://www.zaproxy.org/) : outil de test de sécurité web à utiliser uniquement sur des systèmes autorisés.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) : application volontairement vulnérable pour apprendre et tester en environnement contrôlé.

### Pratiques à appliquer au projet

- utiliser l’ASVS comme checklist de sécurité ;
- appliquer les principes de moindre privilège et de défense en profondeur ;
- documenter les menaces avant les fonctionnalités sensibles ;
- séparer les données entre organisations ;
- valider toutes les entrées ;
- ne jamais exposer de secrets dans les logs ;
- tester les permissions pour chaque rôle ;
- protéger les exports et rapports ;
- traiter les résultats techniques comme des données sensibles.

## 4. DNS, email, TLS et HTTPS

### DNS

- [MDN — DNS](https://developer.mozilla.org/en-US/docs/Glossary/DNS) : introduction au fonctionnement du DNS.
- [Cloudflare Learning Center — DNS](https://www.cloudflare.com/learning/dns/) : explications accessibles sur les enregistrements et la résolution DNS.
- [ICANN — DNS](https://www.icann.org/resources/pages/dns-2012-02-25-en) : ressources institutionnelles sur le système de noms de domaine.
- [DNSViz](https://dnsviz.net/) : visualisation de la chaîne DNSSEC et des erreurs de configuration.
- [DNSSEC Analyzer](https://dnssec-analyzer.verisignlabs.com/) : analyse publique de DNSSEC.

### SPF, DKIM et DMARC

- [RFC 7208 — SPF](https://www.rfc-editor.org/rfc/rfc7208) : spécification technique de SPF.
- [RFC 6376 — DKIM](https://www.rfc-editor.org/rfc/rfc6376) : spécification technique de DKIM.
- [RFC 7489 — DMARC](https://www.rfc-editor.org/rfc/rfc7489) : spécification initiale de DMARC.
- [RFC 8616 — DMARC et internationalisation](https://www.rfc-editor.org/rfc/rfc8616) : compléments liés à DMARC.
- [dmarc.org](https://dmarc.org/) : ressources pédagogiques sur DMARC.
- [Google — exigences email pour les expéditeurs](https://support.google.com/a/answer/81126) : bonnes pratiques d’envoi et d’authentification email.
- [MXToolbox — outils DNS et email](https://mxtoolbox.com/) : vérifications publiques à utiliser comme aide, pas comme unique source de vérité.

### TLS, HTTPS et en-têtes

- [MDN — TLS](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security) : principes de sécurité TLS.
- [MDN — HTTPS](https://developer.mozilla.org/en-US/docs/Glossary/HTTPS) : fonctionnement de HTTPS.
- [MDN — HSTS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security) : fonctionnement de l’en-tête Strict-Transport-Security. [web:72]
- [MDN — en-têtes HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers) : référence des en-têtes HTTP.
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/) : aide à la configuration TLS des serveurs.
- [Qualys SSL Labs — SSL Server Test](https://www.ssllabs.com/ssltest/) : test public de configuration TLS, uniquement pour des domaines autorisés.
- [Security Headers](https://securityheaders.com/) : analyse publique d’en-têtes HTTP.
- [RFC Editor](https://www.rfc-editor.org/) : accès aux spécifications officielles des protocoles Internet.

## 5. Développement Node.js et TypeScript

- [Node.js — documentation officielle](https://nodejs.org/docs/latest/api/) : API et guides Node.js.
- [Node.js — bonnes pratiques de sécurité](https://nodejs.org/en/learn/getting-started/security-best-practices) : recommandations officielles.
- [npm — documentation](https://docs.npmjs.com/) : gestion des paquets et scripts.
- [npm audit](https://docs.npmjs.com/cli/v10/commands/npm-audit) : analyse des vulnérabilités connues dans les dépendances.
- [TypeScript — documentation](https://www.typescriptlang.org/docs/) : typage et configuration TypeScript.
- [Fastify](https://fastify.dev/docs/latest/) : framework Node.js performant pour API.
- [NestJS](https://docs.nestjs.com/) : framework Node.js structuré pour backend.
- [Zod](https://zod.dev/) : validation des données côté serveur.
- [Pino](https://getpino.io/) : journalisation structurée pour Node.js.
- [Helmet](https://helmetjs.github.io/) : middleware de protection HTTP pour applications Node.js.

## 6. Frontend et expérience utilisateur

- [Next.js — documentation](https://nextjs.org/docs) : framework React pour applications web.
- [React — documentation](https://react.dev/) : construction d’interfaces utilisateur.
- [MDN Web Docs](https://developer.mozilla.org/fr/) : référence HTML, CSS, JavaScript et Web APIs.
- [web.dev](https://web.dev/) : performance, accessibilité et bonnes pratiques web.
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) : composants accessibles.
- [WCAG — W3C](https://www.w3.org/WAI/standards-guidelines/wcag/) : règles d’accessibilité web.
- [Figma](https://www.figma.com/) : conception des écrans et prototypes.
- [shadcn/ui](https://ui.shadcn.com/) : composants d’interface réutilisables.

### Écrans à concevoir en priorité

- tableau de bord ;
- questionnaire ;
- résultat du score ;
- détail d’un risque ;
- plan d’action ;
- détail d’un contrôle technique ;
- rapport ;
- gestion des membres et rôles.

## 7. Supabase, PostgreSQL et isolation des données

- [Supabase — documentation](https://supabase.com/docs) : authentification, base de données, stockage et API.
- [Supabase Auth](https://supabase.com/docs/guides/auth) : gestion des utilisateurs et sessions.
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security) : isolation des données au niveau PostgreSQL.
- [Supabase Database Webhooks](https://supabase.com/docs/guides/database/webhooks) : déclenchement d’actions à partir d’événements.
- [Supabase Edge Functions](https://supabase.com/docs/guides/functions) : fonctions backend exécutées côté Supabase.
- [Supabase Storage](https://supabase.com/docs/guides/storage) : stockage des rapports et fichiers avec contrôle d’accès.
- [PostgreSQL — documentation](https://www.postgresql.org/docs/) : base de données relationnelle.
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) : politiques de sécurité au niveau des lignes.
- [OWASP — Multi-Tenant Security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Application_Security_Cheat_Sheet.html) : points d’attention pour un SaaS multi-tenant.

### Tables principales à prévoir

- `users` ;
- `organizations` ;
- `organization_members` ;
- `domains` ;
- `assessments` ;
- `assessment_answers` ;
- `scan_jobs` ;
- `scan_results` ;
- `observations` ;
- `risks` ;
- `recommendations` ;
- `action_items` ;
- `reports` ;
- `audit_logs`.

## 8. Cloud, déploiement et DevSecOps

- [Docker — documentation](https://docs.docker.com/) : conteneurisation.
- [GitHub Actions](https://docs.github.com/en/actions) : automatisation CI/CD.
- [GitHub Advanced Security](https://docs.github.com/en/code-security) : sécurité du code et des dépendances.
- [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot) : alertes et mises à jour des dépendances.
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) : détection des dépendances vulnérables.
- [Semgrep](https://semgrep.dev/docs/) : analyse statique du code.
- [Trivy](https://trivy.dev/) : analyse d’images et de fichiers de configuration.
- [Snyk](https://docs.snyk.io/) : analyse des dépendances et du code.
- [Vercel — documentation](https://vercel.com/docs) : déploiement frontend et applications Next.js.
- [Railway — documentation](https://docs.railway.com/) : déploiement de services backend.
- [OVHcloud — documentation](https://help.ovhcloud.com/) : services cloud et infrastructure.
- [Kubernetes — documentation](https://kubernetes.io/docs/) : orchestration, à réserver à une phase ultérieure.
- [OpenTelemetry](https://opentelemetry.io/docs/) : traces, métriques et logs.
- [Sentry](https://docs.sentry.io/) : suivi des erreurs et incidents applicatifs.

### Pipeline CI recommandé

```text
Lint
  ↓
Tests unitaires
  ↓
Tests d’intégration
  ↓
Analyse des dépendances
  ↓
SAST
  ↓
Build
  ↓
Déploiement de préproduction
  ↓
Tests de sécurité autorisés
  ↓
Déploiement production
```

## 9. Tests et qualité

- [Vitest](https://vitest.dev/) : tests unitaires JavaScript/TypeScript.
- [Jest](https://jestjs.io/) : tests unitaires et d’intégration.
- [Playwright](https://playwright.dev/) : tests end-to-end.
- [Cypress](https://www.cypress.io/) : tests d’interface et end-to-end.
- [Testcontainers](https://testcontainers.com/) : tests avec services isolés.
- [k6](https://grafana.com/docs/k6/latest/) : tests de performance.
- [Postman](https://learning.postman.com/docs/) : conception et test des API.
- [Insomnia](https://docs.insomnia.rest/) : client API.
- [OWASP ZAP](https://www.zaproxy.org/) : tests de sécurité web sur environnements autorisés.

### Tests indispensables

- contrôle d’accès entre organisations ;
- permissions de chaque rôle ;
- vérification obligatoire du domaine ;
- validation des réponses du questionnaire ;
- calcul du score avec les cas limites ;
- gestion de « Je ne sais pas » ;
- gestion de « Non applicable » ;
- analyse d’un domaine indisponible ;
- expiration d’un certificat ;
- doublons de risques ;
- réouverture après correction échouée ;
- export de rapports ;
- journalisation des actions sensibles.

## 10. Protection des données et conformité

- [CNIL — site officiel](https://www.cnil.fr/) : recommandations et obligations liées aux données personnelles.
- [CNIL — sécurité des données personnelles](https://www.cnil.fr/fr/securite-des-donnees) : mesures de sécurité et bonnes pratiques.
- [CNIL — RGPD](https://www.cnil.fr/fr/rgpd-de-quoi-parle-t-on) : présentation du règlement.
- [EUR-Lex — RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj) : texte officiel du règlement européen.
- [ANSSI — guide de sécurité pour les services cloud](https://cyber.gouv.fr/publications/recommandations-de-securite-relatives-aux-services-cloud) : recommandations liées aux services cloud.
- [ANSSI — SecNumCloud](https://cyber.gouv.fr/secnumcloud) : référentiel de qualification cloud en France.
- [EDPB](https://www.edpb.europa.eu/edpb_en) : Comité européen de la protection des données.

### Points à traiter dans le projet

- minimisation des données collectées ;
- base légale et information des utilisateurs ;
- durée de conservation ;
- suppression d’une organisation ;
- export et exercice des droits ;
- chiffrement en transit et au repos ;
- contrôle des accès internes ;
- journalisation sans secrets ni données excessives ;
- sous-traitants et hébergeurs ;
- procédure en cas de violation de données.

Pour les aspects juridiques, il faudra faire valider les choix par un professionnel compétent avant une mise en production commerciale.

## 11. Documentation et gestion de projet

- [Markdown Guide](https://www.markdownguide.org/) : rédaction en Markdown.
- [Mermaid](https://mermaid.js.org/) : diagrammes dans les fichiers Markdown.
- [GitHub Docs](https://docs.github.com/) : gestion du dépôt et collaboration.
- [Conventional Commits](https://www.conventionalcommits.org/) : conventions de messages Git.
- [Semantic Versioning](https://semver.org/lang/fr/) : versionnement des composants.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) : documentation des API.
- [Swagger Editor](https://editor.swagger.io/) : conception et validation OpenAPI.
- [ADR GitHub](https://adr.github.io/) : documentation des décisions d’architecture.
- [PlantUML](https://plantuml.com/) : diagrammes d’architecture et UML.

### Documents à maintenir

- vision du projet ;
- périmètre fonctionnel ;
- parcours utilisateurs ;
- fonctionnement du diagnostic ;
- diagnostic technique ;
- gestion des risques ;
- scoring ;
- MVP ;
- architecture technique ;
- modèle de données ;
- API ;
- politique de sécurité ;
- politique de confidentialité ;
- journal des décisions.

## 12. Recherche utilisateur et validation produit

- [Nielsen Norman Group](https://www.nngroup.com/articles/) : UX research et utilisabilité.
- [Maze — guide UX research](https://maze.co/guides/ux-research/) : méthodes de recherche utilisateur.
- [Google Forms](https://www.google.com/forms/about/) : questionnaires de validation.
- [Typeform](https://www.typeform.com/) : collecte de retours utilisateurs.
- [Figma](https://www.figma.com/) : prototypes testables.
- [Lean Startup](http://theleanstartup.com/) : validation progressive d’une hypothèse produit.

### Questions à poser aux premiers utilisateurs

- Comment évaluez-vous actuellement votre cybersécurité ?
- Quel est le dernier problème cyber rencontré ?
- Qui est responsable de la sécurité ?
- Quelles actions sont les plus difficiles à réaliser ?
- Quel type de rapport serait utile au dirigeant ?
- Combien de temps consacrez-vous au suivi des risques ?
- Qu’est-ce qui vous ferait payer pour cet outil ?
- Quelles informations ne souhaitez-vous jamais transmettre à une plateforme externe ?

## 13. Ressources pour apprendre la pratique

- [TryHackMe](https://tryhackme.com/) : parcours pratiques de cybersécurité.
- [Hack The Box Academy](https://academy.hackthebox.com/) : formations et laboratoires.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) : apprentissage de la sécurité web.
- [OverTheWire](https://overthewire.org/wargames/) : exercices Linux et sécurité.
- [CryptoHack](https://cryptohack.org/) : exercices de cryptographie.
- [picoCTF](https://picoctf.org/) : challenges de cybersécurité.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) : laboratoire web vulnérable.

Ces plateformes doivent être utilisées dans leurs environnements prévus ou sur des systèmes pour lesquels une autorisation explicite existe.

## 14. Ordre de consultation recommandé

### Pour le cadrage

1. [MesServicesCyber](https://messervices.cyber.gouv.fr/catalogue)
2. [Guide ANSSI des bonnes pratiques](https://messervices.cyber.gouv.fr/guides/guide-des-bonnes-pratiques-de-linformatique)
3. [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
4. [Guide EBIOS Risk Manager](https://messervices.cyber.gouv.fr/documents-guides/250129_np_anssi_guide_ebios_fr_final_collection_WEB.pdf)

### Pour la sécurité de l’application

1. [OWASP Top 10](https://owasp.org/www-project-top-ten/)
2. [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
3. [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
4. [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
5. [CNIL — sécurité des données](https://www.cnil.fr/fr/securite-des-donnees)

### Pour le diagnostic technique

1. [MDN — DNS](https://developer.mozilla.org/en-US/docs/Glossary/DNS)
2. [RFC SPF](https://www.rfc-editor.org/rfc/rfc7208)
3. [RFC DKIM](https://www.rfc-editor.org/rfc/rfc6376)
4. [RFC DMARC](https://www.rfc-editor.org/rfc/rfc7489)
5. [MDN — HSTS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
6. [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/)

### Pour le développement

1. [Node.js](https://nodejs.org/docs/latest/api/)
2. [Next.js](https://nextjs.org/docs)
3. [Supabase](https://supabase.com/docs)
4. [PostgreSQL](https://www.postgresql.org/docs/)
5. [Docker](https://docs.docker.com/)
6. [GitHub Actions](https://docs.github.com/en/actions)
7. [Playwright](https://playwright.dev/)

## 15. Liens prioritaires pour le MVP

Si tu dois commencer par seulement dix ressources, consulte d’abord :

1. [MesServicesCyber](https://messervices.cyber.gouv.fr/catalogue)
2. [Guide ANSSI des bonnes pratiques informatiques](https://messervices.cyber.gouv.fr/guides/guide-des-bonnes-pratiques-de-linformatique)
3. [OWASP Top 10](https://owasp.org/www-project-top-ten/)
4. [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
5. [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
6. [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
7. [MDN — DNS](https://developer.mozilla.org/en-US/docs/Glossary/DNS)
8. [RFC DMARC](https://www.rfc-editor.org/rfc/rfc7489)
9. [MDN — HSTS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
10. [CNIL — sécurité des données](https://www.cnil.fr/fr/securite-des-donnees)

## 16. Règles d’utilisation des ressources

- Privilégier les sources officielles et les standards ouverts.
- Vérifier la version et la date des documents avant de les intégrer au projet.
- Ne pas copier une recommandation technique sans comprendre son impact.
- Tester les configurations en environnement de préproduction.
- Ne jamais scanner ou tester un système sans autorisation.
- Documenter la source de chaque règle de scoring ou de diagnostic.
- Séparer les conseils généraux des obligations juridiques.
- Réévaluer régulièrement les recommandations et les dépendances.
