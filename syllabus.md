# Syllabus : Sécurisation des accès par l'authentification

> Cours d'autoformation, 1 journée, RNCP40573 (Expert en informatique et systèmes d'information), brique transversale de sécurité adossée au bloc BC03 (compétence C25)

## Fiche signalétique

| | |
| --- | --- |
| Intitulé | Sécurisation des accès par l'authentification |
| Référentiel | RNCP40573, Expert en informatique et systèmes d'information (EISI) |
| Niveau du titre | 7 (Bac+5) |
| Certificateur | 3W ACADEMY |
| Bloc visé | RNCP40573BC03, Concevoir et développer une application informatique |
| Compétence travaillée | C25, Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses |
| Durée | 1 journée (7 h) |
| Modalité | Autoformation, à rythme libre |
| Public | Apprenants du titre RNCP40573 et du bloc RNCP40573BC03 |
| Prérequis | Aucun prérequis technique pour la lecture ; Docker et Docker Compose pour les ateliers des chapitres 02 et 03 |
| Langue | Français |
| Dépôt du cours | [DiginamicAcademy/cours-securite-authentification](https://github.com/DiginamicAcademy/cours-securite-authentification) |

## Public visé

Apprenants du titre RNCP40573 (Expert en informatique et systèmes d'information), dans le cadre du bloc RNCP40573BC03 (Concevoir et développer une application informatique). Le cours est conçu en autoformation : chacun avance à son rythme, sur une journée de contenu.

## Prérequis

Aucun prérequis technique pour la lecture. Chaque chapitre indique en tête les chapitres à avoir lus avant lui. Les ateliers des chapitres 02 et 03 demandent Docker et Docker Compose, avec le lab du parcours.

## Objectifs pédagogiques

À l'issue de ce cours, vous serez capable de :

- **Distinguer** authentification, autorisation et session, et nommer le contrôle en jeu dans un cas concret.
- **Identifier** les vecteurs d'identité (ce qu'on sait, ce qu'on a, ce qu'on est) et leur fragilité.
- **Repérer** une confusion entre authentification et autorisation dans un scénario ou un extrait de code.
- **Choisir** un stockage de mots de passe sûr (algorithme de hachage, sel, politique) et justifier la migration d'un stockage existant.
- **Sécuriser** une session : drapeaux du cookie, expiration, invalidation côté serveur à la déconnexion.
- **Vérifier** un jeton signé (JSON Web Token, JWT) et énumérer les contrôles à appliquer avant d'accepter sa charge utile.
- **Sélectionner** le mécanisme d'accès délégué adapté à un cas (clé d'API, OAuth2, OpenID Connect) et en expliquer les limites.
- **Concevoir** une politique d'authentification multifacteur (MFA) accessible (facteurs, repli, accessibilité) et les règles applicables aux comptes de service.
- **Proposer** les corrections d'un contrôle d'accès défaillant, classées par urgence selon un critère explicite.

## Contribution au bloc RNCP40573BC03

Bloc : Concevoir et développer une application informatique.

Compétence travaillée :

- **C25** : Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses.

Le cours prépare à concevoir et à vérifier les mécanismes d'identité et de contrôle d'accès d'une application métier : distinction entre authentification, autorisation et session, stockage des mots de passe, sécurisation des sessions, vérification des jetons signés, accès délégués, authentification multifacteur et identités de service.

## Programme

| # | Chapitre | Contenu | Lecture | Atelier | Exercice |
| --- | --- | --- | --- | --- | --- |
| 01 | [Authentifier n'est pas autoriser : AuthN, AuthZ et vecteurs d'identité](01-authentifier-nest-pas-autoriser.md) | AuthN, AuthZ et session ; vecteurs d'identité ; erreurs classiques de contrôle d'accès | 10 min | 5 min | 25 min (Débutant) |
| 02 | [Mots de passe : hacher, saler, policer](02-mots-de-passe.md) | Stockage des mots de passe ; bcrypt et argon2 ; sel et coût ; politique NIST 800-63B ; migration d'un stockage existant | 15 min | 8 min | Aucun |
| 03 | [Sessions : le badge de connexion](03-sessions.md) | Cycle de vie d'une session ; fixation et détournement ; drapeaux du cookie ; expiration et déconnexion | 11 min | 5 min | 45 min (Intermédiaire) |
| 04 | [JWT et tokens : la lettre signée](04-jwt-et-tokens.md) | Structure d'un JWT ; signature et chiffrement ; erreurs d'usage ; contrôles avant d'accepter un jeton | 12 min | 8 min | Aucun |
| 05 | [OAuth2 et OpenID Connect : donner un accès limité](05-oauth2-oidc.md) | Problème résolu par OAuth2 ; flow authorization code, acteurs, périmètres et jetons ; OpenID Connect ; clé d'API ou jeton délégué | 12 min | 5 min | 55 min (Intégration) |
| 06 | [MFA et identité data : humains et machines](06-mfa-et-identite-data.md) | MFA : facteurs, friction, accessibilité ; passkeys ; comptes de service et identité des pipelines | 14 min | 5 min | Environ 30 min (Défi, facultatif) |
| A | [Glossaire et ressources](A-Glossaire-et-ressources.md) | Acronymes, définitions et ressources de référence | Annexe | Aucun | Aucun |

Les durées de lecture et d'atelier sont celles annoncées en tête des chapitres. Les quatre exercices intégrés, dont un défi facultatif, totalisent environ 2 h 35. Chaque chapitre se termine par une auto-évaluation "Vérifiez vos acquis" et par une section "Aller plus loin" facultative. Le checkpoint de fin de parcours figure dans le [Readme](Readme.md) du cours.

Les durées annoncées totalisent environ 4 h 25 hors auto-évaluations et checkpoint. La journée est une unité de contenu, pas un créneau à remplir : le parcours se suit à rythme libre.

## Méthodes pédagogiques

- **Autoformation guidée.** Chaque chapitre part d'un récit d'accroche, expose le concept, puis le met en pratique par un atelier rapide de 5 à 8 minutes.
- **Exercices formatifs.** Quatre exercices sont intégrés aux chapitres 01, 03, 05 et 06 ; leur correction se déplie dans le chapitre. Le quatrième est un défi facultatif. Aucun travail pratique n'est noté : la note du module vient du QCM décrit dans les modalités d'évaluation.
- **Auto-évaluations.** Chaque chapitre se termine par "Vérifiez vos acquis", une auto-évaluation formative avec ses réponses, puis par une section "Aller plus loin" facultative.
- **Lab partagé.** Les ateliers des chapitres 02 et 03 s'exécutent dans le lab Docker du parcours : `cd lab-securite && docker compose up --build -d`.
- **Supports.** Les chapitres sont disponibles en Markdown et dans le PDF du cours, qui assemble aussi le glossaire, les exercices et leurs corrections.

## Moyens

- Les supports de cours, en français, en Markdown et en PDF.
- Le lab Docker du parcours ([DiginamicAcademy/lab-securite](https://github.com/DiginamicAcademy/lab-securite)), pour les ateliers des chapitres 02 et 03.
- Un navigateur et un éditeur de texte ; Docker et Docker Compose pour les ateliers.
- L'environnement de formation pour le QCM noté, qui ne figure pas dans le PDF du cours.

## Modalités d'évaluation

### Pendant le cours

- **Exercices formatifs** : quatre exercices intégrés, corrigés dans le cours, jamais notés.
- **Auto-évaluations** : "Vérifiez vos acquis" à la fin de chaque chapitre, formatives, réponses disponibles dans le support.
- **Checkpoint de fin de parcours** : la liste de vérification du [Readme](Readme.md) permet de confirmer que les notions principales sont acquises.

### Évaluation notée du module

Le module est évalué par un questionnaire à choix multiple (QCM) de 15 questions, d'une durée de 20 minutes, portant sur les six chapitres. Seuil de réussite : 0,7 (70 %). Tentative unique. Le QCM est organisé hors du support, dans l'environnement de formation ; il ne figure pas dans le PDF du cours.

### Certification

Ce module ne délivre pas la certification RNCP40573 : il prépare à la compétence C25 du bloc BC03. L'évaluation du bloc par le certificateur prend la forme d'une mise en situation professionnelle reconstituée : construction d'un dossier de conception d'une application informatique, livraison d'une application après optimisation et d'un dossier technique.

## Accessibilité

Les chapitres sont structurés en titres, listes et tableaux, et chaque exercice dispose d'une correction écrite. Le chapitre 06 traite de l'accessibilité des politiques MFA : facteurs de repli, besoins des personnes en situation de handicap (PSH) et proportionnalité des contraintes.

## Ressources

- [Glossaire et ressources](A-Glossaire-et-ressources.md) : acronymes, définitions et références utiles (NIST, OWASP, RFC, ANSSI, FIDO Alliance).
- [Lab sécurité](https://github.com/DiginamicAcademy/lab-securite) : application d'étude des ateliers des chapitres 02 et 03.
- [Dépôt du cours](https://github.com/DiginamicAcademy/cours-securite-authentification) : chapitres, glossaire et documents publiés.
- [Readme du cours](Readme.md) : sommaire, travaux pratiques et checkpoint de fin de parcours.

## Mise à jour

- Dernière mise à jour du syllabus : 4 décembre 2026.
- Version du cours : v1.0.4.
- Référentiel RNCP consulté le 4 décembre 2026 : [fiche RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/).
