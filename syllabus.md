# Syllabus — Sécurisation des accès par l'authentification

> Cours d'autoformation · 1 journée · RNCP40573 — Expert en informatique et systèmes
> d'information · brique transversale de sécurité adossée au bloc BC03 (compétence C25)

**RNCP** : Répertoire national des certifications professionnelles. **BC03** :
troisième bloc de compétences du titre. **C25** : cinquième compétence du bloc BC03, « Développer des
applications métiers en appliquant des pratiques de sécurité rigoureuses ».

## Le cours en bref

| | |
| --- | --- |
| Intitulé | Sécurisation des accès par l'authentification |
| Référentiel | RNCP40573 — Expert en informatique et systèmes d'information |
| Niveau du titre | 7 (Bac+5) |
| Certificateur | 3W ACADEMY |
| Bloc visé | RNCP40573BC03 — Concevoir et développer une application informatique |
| Compétence travaillée | C25 — Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses |
| Durée | 1 journée |
| Modalité | Autoformation, à rythme libre |
| Public | Adultes en formation continue |
| Prérequis | Aucun prérequis technique pour la lecture ; Docker et Docker Compose pour les ateliers des chapitres 02 et 03 |
| Langue | Français |
| Dépôt du cours | [DiginamicAcademy/cours-securite-authentification](https://github.com/DiginamicAcademy/cours-securite-authentification) |

## Pourquoi ce cours

« Qui êtes-vous ? » est la première question de toute sécurité, et « avez-vous le
droit ? » vient juste après. Confondre les deux — l'authentification (AuthN) et
l'autorisation (AuthZ) — est la faille la plus fréquente du web : un client
connecté qui ouvre la console d'administration, une commande qui se lit en
changeant un numéro dans l'adresse, un mot de passe stocké en clair dans la base.

Le cours suit **DIGICHEESE**, l'entreprise d'étude du parcours : sa boutique en
ligne, son extranet revendeurs et sa console d'administration servent de terrain
d'observation. On y sépare authentification, autorisation et session, on classe les
preuves d'identité, puis on diagnostique les failles d'une application réelle. Ces
réflexes valent au-delà du web : une interface de programmation (API) de données,
un pipeline d'automatisation ou un compte de service posent les mêmes questions
d'identité et de droits.

## Objectifs pédagogiques

À l'issue de ce cours, vous serez capable de :

- **Distinguer** authentification, autorisation et session, et nommer le contrôle en jeu dans un cas concret.
- **Identifier** les vecteurs d'identité — ce qu'on sait, ce qu'on a, ce qu'on est — et leur fragilité.
- **Repérer** une confusion entre authentification et autorisation dans un scénario ou un extrait de code.
- **Choisir** un stockage de mots de passe sûr — algorithme de hachage, sel, politique — et justifier la migration d'un stockage existant.
- **Sécuriser** une session : drapeaux du cookie, expiration, invalidation côté serveur à la déconnexion.
- **Vérifier** un jeton signé (JSON Web Token, JWT) et énumérer les contrôles à appliquer avant d'accepter sa charge utile.
- **Sélectionner** le mécanisme d'accès délégué adapté à un cas — clé d'API, OAuth2 (Open Authorization 2), OpenID Connect (OIDC) — et en expliquer les limites.
- **Concevoir** une politique d'authentification multifacteur (MFA) accessible (facteurs, repli, accessibilité) et les règles applicables aux comptes de service.
- **Proposer** les corrections d'un contrôle d'accès défaillant, classées par urgence selon un critère explicite.

## Programme

| # | Chapitre | Contenu | Lecture | Exercice intégré |
| --- | --- | --- | --- | --- |
| 01 | [Authentifier n'est pas autoriser — AuthN, AuthZ et vecteurs d'identité](01-authentifier-nest-pas-autoriser.md) | AuthN, AuthZ et session ; vecteurs d'identité ; erreurs classiques de contrôle d'accès | 15 min | 🟢 Débutant — 25 min |
| 02 | [Mots de passe — hacher, saler, policer](02-mots-de-passe.md) | Stockage des mots de passe ; bcrypt et argon2 ; sel et coût ; politique NIST (National Institute of Standards and Technology) 800-63B ; migration d'un stockage existant | 23 min | — |
| 03 | [Sessions — le badge de connexion](03-sessions.md) | Cycle de vie d'une session ; fixation et détournement ; drapeaux du cookie ; expiration et déconnexion | 16 min | 🟡 Intermédiaire — 45 min |
| 04 | [JWT et tokens — la lettre signée](04-jwt-et-tokens.md) | Structure d'un JWT ; signature et chiffrement ; erreurs d'usage ; liste de contrôle d'un jeton reçu | 20 min | — |
| 05 | [OAuth2 et OpenID Connect — donner un accès limité](05-oauth2-oidc.md) | Problème résolu par OAuth2 ; flow authorization code, acteurs, périmètres et jetons ; OIDC ; clé d'API ou jeton délégué | 17 min | 🔵 Intégration — 55 min |
| 06 | [MFA et identité data — humains et machines](06-mfa-et-identite-data.md) | MFA : facteurs, friction, accessibilité ; passkeys ; comptes de service et identité des pipelines | 19 min | 🔴 Défi — ≈ 30 min, facultatif |
| A | [Glossaire et ressources](A-Glossaire-et-ressources.md) | Acronymes, définitions et ressources de référence | Annexe | — |

> Niveaux des exercices : 🟢 Débutant · 🟡 Intermédiaire · 🔵 Intégration ·
> 🔴 Défi (facultatif). Les durées de lecture sont celles annoncées par le cours ;
> elles n'incluent ni les auto-évaluations, ni le checkpoint, ni les
> approfondissements facultatifs.

## Démarche pédagogique

- **Autoformation guidée.** Chaque chapitre s'ouvre sur un récit d'accroche, expose
  le concept, puis le met immédiatement en pratique par un atelier rapide de 5 à
  8 minutes.
- **Exercices formatifs.** Quatre exercices sont intégrés aux chapitres 01, 03, 05
  et 06 ; leur correction se déplie dans le chapitre. Le quatrième est un défi
  facultatif. Aucun travail pratique (TP) n'est noté.
- **Auto-évaluations.** Chaque chapitre se termine par « Vérifiez vos acquis », une
  auto-évaluation formative avec ses réponses, puis par une section « Aller plus
  loin » facultative.
- **Lab partagé.** Les ateliers des chapitres 02 et 03 s'exécutent dans le lab
  Docker du parcours ([DiginamicAcademy/lab-securite](https://github.com/DiginamicAcademy/lab-securite)) :
  `cd lab-securite && docker compose up --build -d`.
- **Supports.** Les chapitres sont disponibles en Markdown et dans le PDF du cours,
  qui assemble aussi le glossaire et les corrections en annexe.

## Évaluation

### Pendant le cours

- **Exercices formatifs** : quatre exercices intégrés, corrigés dans le cours,
  jamais notés.
- **Auto-évaluations** : « Vérifiez vos acquis » à la fin de chaque chapitre,
  formatives, réponses disponibles dans le support.
- **Checkpoint de fin de parcours** : la liste de vérification du Readme permet de
  confirmer que les notions principales sont acquises.

### Évaluation notée du module

Le module est évalué par un questionnaire à choix multiple (QCM) de 15 questions
portant sur les six chapitres. Seuil de réussite : 0,7 (70 %). Tentative unique.
Le QCM est organisé hors du support, dans l'environnement de formation ; il ne
figure pas dans le PDF du cours.

### Certification

Ce module ne délivre pas la certification RNCP40573 : il prépare à la compétence
C25 du bloc BC03. L'évaluation du bloc par le certificateur prend la forme d'une
mise en situation professionnelle reconstituée — dossier de conception d'une
application informatique, livraison d'une application optimisée et dossier
technique.

## Ressources

- **Glossaire et ressources** : [A-Glossaire-et-ressources.md](A-Glossaire-et-ressources.md)
  rassemble les acronymes, les définitions et les références utiles — NIST, OWASP (Open Worldwide Application Security Project),
  RFC (Request for Comments), ANSSI (Agence nationale de la sécurité des
  systèmes d'information) et FIDO Alliance (Fast IDentity Online).
- **Lab sécurité** : [DiginamicAcademy/lab-securite](https://github.com/DiginamicAcademy/lab-securite)
  fournit l'application d'étude des ateliers des chapitres 02 et 03.
- **Dépôt du cours** : [DiginamicAcademy/cours-securite-authentification](https://github.com/DiginamicAcademy/cours-securite-authentification)
  contient les chapitres, le glossaire et les documents publiés.

## Accessibilité

Les chapitres sont structurés en titres, listes et tableaux, et les exercices
disposent d'une correction écrite. Le chapitre 06 traite de l'accessibilité des
politiques MFA : facteurs de repli, besoins des personnes en situation de handicap
(PSH) et proportionnalité des contraintes.

## Crédits

Cours conçu par Robin Hotton. Supports rédigés par intelligence artificielle (IA),
relus et validés.
