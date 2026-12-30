---
title: "Statistiques à deux variables : nuages et point moyen"
description: "Cours et exercices de Première STMG pour représenter une série à deux variables, calculer le point moyen et discuter une tendance."
---

# N15 — Statistiques à deux variables : nuages et point moyen

Une série statistique à deux variables met en relation deux grandeurs observées. Les ressources font représenter un nuage de points, calculer le point moyen et discuter l’existence d’une tendance. Cette lecture prépare l’ajustement affine, sans supposer qu’un modèle linéaire est toujours pertinent.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N14-synthese-analyse-gestion/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N14 — Synthèse d'analyse et problèmes de gestion</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N16-ajustement-affine/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N16 — Ajustement affine, interpolation et extrapolation</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N15_STATISTIQUES_DEUX_VARIABLES_NUAGES_POINT_MOYEN.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N15-statistiques-deux-variables/">
      <strong>Je m’entraîne</strong>
      <span class="notion-work-advice">Essayer une série courte, puis vérifier ma réponse.</span>
      <span class="notion-work-action">Lancer un entraînement <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="#parcours-guide">
      <strong>Je reprends les bases</strong>
      <span class="notion-work-advice">Choisir une fiche avec un exemple résolu.</span>
      <span class="notion-work-action">Voir les fiches guidées <span aria-hidden="true">→</span></span>
    </a>
  </div>
</nav>
<!-- CHOIX-RESSOURCES:END -->

## Objectifs

!!! objectifs ""

    - Représenter une série statistique à deux variables.
    - Calculer le point moyen.
    - Lire un nuage de points et discuter une tendance.

## Voir aussi

- [N16 — Ajustement affine, interpolation et extrapolation](N16-ajustement-affine.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N15 — Statistiques à deux variables : nuages et point moyen](../cours/COURS_N15_STATISTIQUES_DEUX_VARIABLES_NUAGES_POINT_MOYEN.pdf)
- [TD N15 — Statistiques à deux variables : nuages et point moyen](../td/TD_N15_STATISTIQUES_DEUX_VARIABLES_NUAGES_POINT_MOYEN.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N15 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N15-statistiques-deux-variables.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Lire et construire un nuage](../parcours-guide/PARCOURS_GUIDE_N15_FICHE_1.pdf)
- 📝 [Fiche 2 — Décrire un nuage](../parcours-guide/PARCOURS_GUIDE_N15_FICHE_2.pdf)
- 📝 [Fiche 3 — Calculer et utiliser le point moyen](../parcours-guide/PARCOURS_GUIDE_N15_FICHE_3.pdf)
- 📝 [Fiche passerelle — Étudier une série](../parcours-guide/PARCOURS_GUIDE_N15_FICHE_4.pdf)

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Lorsqu'on observe sur les mêmes individus deux caractères quantitatifs `x` et `y`, l'ensemble des couples `(xᵢ ; yᵢ)` forme une série statistique à deux variables. Dans un repère, l'ensemble des points `Mᵢ(xᵢ ; yᵢ)` est le nuage de points : on ne relie jamais ces points entre eux. Le point moyen `G(x̄ ; ȳ)`, où `x̄` et `ȳ` sont les moyennes des deux séries, résume la position centrale du nuage — sans décrire ni sa dispersion ni sa forme, et sans être nécessairement l'un des points observés.

    Un nuage peut suggérer une tendance croissante, décroissante, ou l'absence de tendance nette, ainsi que des points atypiques (qu'il ne faut pas supprimer automatiquement : ils peuvent être réels et informatifs). Une tendance observée ne prouve jamais une causalité entre les deux variables.

## Exemple

!!! exemple ""

    Une entreprise relève, pour six campagnes, la dépense publicitaire `x` (en milliers d'euros) et le chiffre d'affaires `y` (en milliers d'euros) : `(4;52), (6;58), (7;61), (9;70), (10;73), (12;80)`.

    Le point moyen est `x̄ = (4+6+7+9+10+12)/6 = 8` et `ȳ = (52+58+61+70+73+80)/6 ≈ 65,7`, soit `G(8 ; 65,7)`. Le nuage monte globalement de la gauche vers la droite : on observe une tendance croissante entre dépense et chiffre d'affaires.

## Repère historique — Galton compare des graines et leur descendance

!!! historique ""

    Francis Galton, années 1870
    {: .frise data-annee="1875" data-etiquette="années 1870" }

    Dans les années 1870, Francis Galton étudie la taille de graines de pois de senteur et celle des graines produites par leur descendance. Il compare les résultats obtenus à partir de graines de tailles différentes. Cette recherche illustre une idée essentielle des statistiques à deux variables : conserver ensemble les deux mesures que l’on veut comparer. Une moyenne isolée ne montre ni l’association entre ces mesures ni la dispersion des résultats.

    Pour illustrer cette lecture avec des données modernes entièrement fictives, trois lots donnent les couples `(4 ; 5)`, `(6 ; 5)` et `(8 ; 8)`, où les deux coordonnées sont des diamètres en millimètres : diamètre des graines semées et diamètre moyen des graines récoltées dans chaque lot. Le point moyen est `G(6 ; 6)`, qui ne correspond à aucun des trois points observés. Le nuage suggère une tendance globalement croissante, sans que tous les points soient alignés. Ces trois couples inventés ne reproduisent pas l’expérience historique et ne suffisent pas à établir une loi générale. Le point moyen résume une position ; il ne remplace pas l’examen du nuage.

    Source : [MacTutor, université de St Andrews, Galton et ses expériences sur les graines](https://mathshistory.st-andrews.ac.uk/Biographies/Galton/).
