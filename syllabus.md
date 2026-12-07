# Syllabus : Sécurisation des accès par l'authentification

> Formation d'une journée, 7 heures, adossée au titre RNCP40573 (Expert en informatique et systèmes d'information) et au bloc RNCP40573BC03 (Concevoir et développer une application informatique).

## Fiche signalétique

| | |
| --- | --- |
| Intitulé | Sécurisation des accès par l'authentification |
| Titre visé | RNCP40573, Expert en informatique et systèmes d'information (EISI) |
| Niveau | niveau 7 |
| Certificateur | 3W ACADEMY |
| Bloc visé | RNCP40573BC03, Concevoir et développer une application informatique |
| Durée | 1 journée (7 h) |
| Mode de déroulement | Formation mixte : elle peut se dérouler en présentiel, en distanciel ou selon une combinaison des deux |
| Encadrement | Formation animée par un formateur ou une formatrice, en présentiel ou à distance selon le mode retenu |
| Public | Apprenants du titre RNCP40573 et du bloc RNCP40573BC03 |
| Prérequis | Aucun prérequis technique pour la lecture ; Docker et Docker Compose pour les ateliers des chapitres 02 et 03 |
| Langue | Français |
| Dépôt du cours | https://github.com/DiginamicAcademy/cours-securite-authentification |

## Public visé

Apprenants du titre RNCP40573 (Expert en informatique et systèmes d'information), dans le cadre du bloc RNCP40573BC03 (Concevoir et développer une application informatique).

## Prérequis

Aucun prérequis technique pour la lecture. Chaque chapitre indique en tête les chapitres à avoir lus avant lui. Les ateliers des chapitres 02 et 03 demandent Docker et Docker Compose, ainsi que le lab du parcours.

## Objectifs pédagogiques

À l'issue de cette formation, vous serez capable de :

1. **Distinguer** authentification, autorisation et session, et nommer le contrôle en jeu dans un cas concret.
2. **Identifier** les vecteurs d'identité (ce qu'on sait, ce qu'on a, ce qu'on est) et leur fragilité.
3. **Repérer** une confusion entre authentification et autorisation dans un scénario ou un extrait de code.
4. **Choisir** un stockage de mots de passe sûr (algorithme de hachage, sel, politique) et justifier la migration d'un stockage existant.
5. **Sécuriser** une session : drapeaux du cookie, expiration, invalidation côté serveur à la déconnexion.
6. **Vérifier** un jeton signé (JSON Web Token, JWT) et énumérer les contrôles à appliquer avant d'accepter sa charge utile.
7. **Sélectionner** le mécanisme d'accès délégué adapté à un cas (clé d'API, OAuth2, OpenID Connect) et en expliquer les limites.
8. **Concevoir** une politique d'authentification multifacteur (MFA) accessible (facteurs, repli, accessibilité) et les règles applicables aux comptes de service.
9. **Proposer** les corrections d'un contrôle d'accès défaillant, classées par urgence selon un critère explicite.

## Contribution au bloc RNCP40573BC03

Bloc RNCP40573BC03, Concevoir et développer une application informatique.

Compétence travaillée :

- **Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses.**

La formation prépare à concevoir et à vérifier les mécanismes d'identité et de contrôle d'accès d'une application métier : distinction entre authentification, autorisation et session, stockage des mots de passe, sécurisation des sessions, vérification des jetons signés, accès délégués, authentification multifacteur et identités de service.

## Programme minuté

### Journée 1, de 9h00 à 12h30 et de 13h30 à 17h00 (7 h)

| Horaire | Phase | Contenu | Durée |
| --- | --- | --- | --- |
| 9h00 à 9h15 | Accueil | Présentation des objectifs, du déroulé et du checkpoint de fin de parcours. | 15 min |
| 9h15 à 9h30 | Chapitre 01 : Authentifier n'est pas autoriser | Lecture et atelier : AuthN, AuthZ, session et vecteurs d'identité. | 15 min |
| 9h30 à 9h55 | TP : Diagnostiquer l'authentification d'une application | Exercice de diagnostic des contrôles et des failles. | 25 min |
| 9h55 à 10h05 | Auto-évaluation | "Vérifiez vos acquis" du chapitre 01 et échanges. | 10 min |
| 10h05 à 10h20 | Pause | | 15 min |
| 10h20 à 10h43 | Chapitre 02 : Mots de passe | Lecture et atelier : hachage, sel, coût et politique. | 23 min |
| 10h43 à 10h53 | Auto-évaluation | "Vérifiez vos acquis" du chapitre 02. | 10 min |
| 10h53 à 11h09 | Chapitre 03 : Sessions | Lecture et atelier : cycle de vie, fixation, détournement et drapeaux. | 16 min |
| 11h09 à 11h54 | TP : Sécuriser la session d'une application | Exercice de correction du code et de réglage des drapeaux. | 45 min |
| 11h54 à 12h04 | Auto-évaluation | "Vérifiez vos acquis" du chapitre 03 et échanges. | 10 min |
| 12h04 à 12h30 | Synthèse intermédiaire | Retour sur AuthN, AuthZ, mots de passe et sessions ; questions. | 26 min |
| 12h30 à 13h30 | Pause déjeuner | | 60 min |
| 13h30 à 13h50 | Chapitre 04 : JWT et tokens | Lecture et atelier : structure, signature, erreurs d'usage et contrôles. | 20 min |
| 13h50 à 14h00 | Auto-évaluation | "Vérifiez vos acquis" du chapitre 04. | 10 min |
| 14h00 à 14h17 | Chapitre 05 : OAuth2 et OpenID Connect | Lecture et atelier : acteurs, flow authorization code, périmètres et jetons. | 17 min |
| 14h17 à 15h12 | TP : Concevoir l'authentification d'une API de données | Exercice de cartographie, de choix des mécanismes et de définition des jetons. | 55 min |
| 15h12 à 15h22 | Auto-évaluation | "Vérifiez vos acquis" du chapitre 05 et échanges. | 10 min |
| 15h22 à 15h37 | Pause | | 15 min |
| 15h37 à 15h56 | Chapitre 06 : MFA et identité data | Lecture et atelier : facteurs, accessibilité, passkeys et comptes de service. | 19 min |
| 15h56 à 16h26 | TP facultatif : Proposer une politique MFA accessible et conforme | Exercice de politique MFA, d'accessibilité, de RGPD et de gestion d'incident. | 30 min |
| 16h26 à 16h31 | Auto-évaluation | "Vérifiez vos acquis" du chapitre 06. | 5 min |
| 16h31 à 16h51 | Évaluation notée | QCM de 15 questions, seuil de réussite 0,7, tentative unique. | 20 min |
| 16h51 à 17h00 | Bilan | Checkpoint de fin de parcours, questions et clôture. | 9 min |

La pause déjeuner de 12h30 à 13h30 n'entre pas dans les 7 heures de formation.

## Méthodes pédagogiques

- **Animation par un formateur ou une formatrice.** La journée est conduite en présentiel ou à distance selon le mode retenu ; le formateur ou la formatrice présente les notions, anime les échanges et corrige les exercices avec le groupe.
- **Lecture guidée et ateliers courts.** Chaque chapitre part d'un récit d'accroche, expose le concept, puis le met en pratique par un atelier rapide de 5 à 8 minutes.
- **Exercices formatifs.** Les exercices des chapitres 01, 03, 05 et 06 sont corrigés dans le support ; le dernier est facultatif. Ils ne sont pas notés.
- **Auto-évaluations.** Chaque chapitre se termine par "Vérifiez vos acquis", une auto-évaluation formative avec ses réponses, puis par une section "Aller plus loin" facultative.
- **Lab partagé.** Les ateliers des chapitres 02 et 03 s'exécutent dans le lab Docker du parcours, avec la commande indiquée dans les chapitres.
- **Évaluation finale.** Le QCM noté se déroule dans l'outil d'évaluation en ligne / LMS, hors du support PDF.

## Moyens

- Un formateur ou une formatrice pour animer la journée, en présentiel ou à distance selon le mode retenu.
- Les supports de cours, en français, en Markdown et en PDF.
- Le lab Docker du parcours, https://github.com/DiginamicAcademy/lab-securite, pour les ateliers des chapitres 02 et 03.
- Un navigateur et un éditeur de texte ; Docker et Docker Compose pour les ateliers.
- L'outil d'évaluation en ligne / LMS pour le QCM noté, qui ne figure pas dans le support PDF.
- La formation peut se dérouler en présentiel ou à distance ; les supports et le lab sont accessibles dans les deux cas.

## Modalités d'évaluation

### Pendant la formation

- **Exercices formatifs** : les exercices des chapitres 01, 03, 05 et 06 sont corrigés dans le support et ne sont pas notés.
- **Auto-évaluations** : "Vérifiez vos acquis" à la fin de chaque chapitre, formatives, avec les réponses dans le support.
- **Checkpoint de fin de parcours** : la liste de vérification du Readme permet de confirmer que les notions principales sont acquises.

### Évaluation notée

Le module est évalué par un questionnaire à choix multiple (QCM) de 15 questions, d'une durée de 20 minutes, portant sur les six chapitres. Seuil de réussite : 0,7 (70 %). Tentative unique. Le QCM est organisé dans l'outil d'évaluation en ligne / LMS ; il ne figure pas dans le support PDF.

### Certification

Ce module ne délivre pas la certification RNCP40573 : il prépare à la compétence du bloc RNCP40573BC03. L'évaluation du bloc par le certificateur prend la forme d'une mise en situation professionnelle reconstituée : production d'un dossier de conception, puis livraison d'une application optimisée et d'un dossier technique.

## Accessibilité

La formation peut se dérouler en présentiel ou à distance. Les chapitres sont structurés en titres, listes et tableaux, et chaque exercice dispose d'une correction écrite. Le chapitre 06 traite de l'accessibilité des politiques MFA : facteurs de repli, besoins des personnes en situation de handicap (PSH) et proportionnalité des contraintes. Une politique MFA sans facteur de repli exclut une partie du public ; le cours en fait une contrainte de conception.

## Ressources

### Chapitres

**Chapitre 01 : Authentifier n'est pas autoriser, AuthN, AuthZ et vecteurs d'identité.**
Résumé : le chapitre distingue authentification, autorisation et session, classe les preuves d'identité en trois familles et passe en revue les erreurs classiques de contrôle d'accès.
Portée : il contribue aux objectifs 1, 2, 3 et 9. Il fournit la distinction entre AuthN, AuthZ et session (objectif 1), la classification des preuves et de leur fragilité (objectif 2), le diagnostic des confusions dans un scénario ou un extrait de code (objectif 3) et la méthode de correction classée par urgence (objectif 9).

**Chapitre 02 : Mots de passe, hacher, saler, policer.**
Résumé : il montre pourquoi le stockage en clair et les hachages rapides sans sel exposent les comptes, puis présente bcrypt et argon2, le rôle du sel et du coût, la politique NIST 800-63B et la migration d'un stockage existant.
Portée : il contribue à l'objectif 4. Il donne les critères pour choisir un algorithme de hachage adapté, régler le sel et le coût, appliquer une politique de mots de passe et justifier une migration progressive.

**Chapitre 03 : Sessions, le badge de connexion.**
Résumé : il décrit le cycle de vie d'une session, distingue la fixation du détournement et détaille les drapeaux du cookie, l'expiration et l'invalidation à la déconnexion.
Portée : il contribue à l'objectif 5, et prolonge les objectifs 2 et 3. Il apprend à sécuriser une session par les drapeaux, les deux expirations et l'invalidation côté serveur, et à reconnaître la session comme un vecteur d'identité volable.

**Chapitre 04 : JWT et tokens, la lettre signée.**
Résumé : il décompose un JWT en en-tête, charge utile et signature, distingue signature et chiffrement, recense les erreurs d'usage et fournit la liste des contrôles à appliquer côté serveur.
Portée : il contribue à l'objectif 6. Il fournit la méthode pour vérifier la signature, l'algorithme, l'expiration, l'émetteur, le destinataire, le périmètre et la révocation avant d'accepter la charge utile.

**Chapitre 05 : OAuth2 et OpenID Connect, donner un accès limité.**
Résumé : il explique le problème résolu par OAuth2, décrit le flow authorization code et ses acteurs, les périmètres et les types de jetons, puis présente OpenID Connect et le choix entre clé d'API et jeton délégué.
Portée : il contribue à l'objectif 7, et appuie les objectifs 6 et 8. Il apprend à sélectionner le mécanisme adapté à un consommateur, à définir les périmètres et les durées de vie, et à distinguer l'autorisation OAuth2 de l'authentification OpenID Connect.

**Chapitre 06 : MFA et identité data, humains et machines.**
Résumé : il expose ce que la MFA change et ne change pas, les facteurs et leur coût de friction, l'accessibilité et les passkeys, puis les règles des comptes de service et l'identité des pipelines.
Portée : il contribue à l'objectif 8, et appuie l'objectif 7. Il apprend à arbitrer les facteurs selon la population et les données exposées, à prévoir un facteur de repli accessible et à encadrer un compte de service par le moindre privilège, la rotation et la journalisation.

**Annexe : Glossaire et ressources.**
Résumé : elle rassemble les acronymes, les définitions et les références utiles (NIST, OWASP, RFC, ANSSI, FIDO Alliance).
Portée : elle soutient tous les objectifs en donnant le vocabulaire et les sources de référence à consulter pendant la formation.

### Travaux pratiques

**Diagnostiquer l'authentification d'une application (chapitre 01, 25 min).**
Résumé : à partir d'une démonstration de l'extranet et de la console d'administration de DIGICHEESE, l'exercice demande de distinguer les contrôles d'authentification, d'autorisation et de session, de repérer les failles, de classer les vecteurs d'identité et de proposer des corrections.
Portée : il met en pratique les objectifs 1, 2, 3 et 9, en reliant chaque constat à la catégorie de contrôle correspondante et en classant les corrections par urgence selon un critère explicite.

**Sécuriser la session d'une application (chapitre 03, 45 min).**
Résumé : à partir d'un code FastAPI de gestion de sessions, l'exercice demande de repérer les failles, de corriger le code, de régler les drapeaux et les expirations, puis de vérifier la déconnexion.
Portée : il met en pratique l'objectif 5, et prolonge l'objectif 3, en exigeant un jeton tiré au sort, renouvelé à la connexion, des drapeaux justifiés par la menace et une invalidation serveur à la déconnexion.

**Concevoir l'authentification d'une API de données (chapitre 05, 55 min).**
Résumé : à partir de trois consommateurs d'une API de données (ERP partenaire, tableau de bord, pipelines internes), l'exercice demande de cartographier les acteurs, de choisir les mécanismes, de définir les jetons et les contrôles serveur, avec une révocation en moins de quinze minutes.
Portée : il met en pratique l'objectif 7, et appuie les objectifs 6 et 8, en confrontant le choix de la clé d'API, d'OAuth2 et d'OpenID Connect aux contraintes de durée de vie, de périmètre et de révocation.

**Proposer une politique MFA accessible et conforme (chapitre 06, environ 30 min, facultatif).**
Résumé : à partir du cas d'un éditeur de 200 personnes, l'exercice demande de proposer une politique MFA par population, un facteur de repli accessible, une conformité au RGPD et une procédure de gestion d'incident.
Portée : il met en pratique l'objectif 8, et appuie l'objectif 7, en exigeant une politique proportionnée, accessible et applicable, avec des choix justifiés pour chaque population et chaque donnée personnelle.

### Autres ressources

- Le lab Docker du parcours, https://github.com/DiginamicAcademy/lab-securite, fournit l'application d'étude des ateliers des chapitres 02 et 03.
- Le dépôt du cours, https://github.com/DiginamicAcademy/cours-securite-authentification, contient les chapitres, le glossaire et les documents publiés.

## Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.0.6.
- Référentiel RNCP consulté le 7 décembre 2026 : [fiche RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/).
