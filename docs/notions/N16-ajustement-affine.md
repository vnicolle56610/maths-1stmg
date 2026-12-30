---
title: "Ajustement affine, interpolation et extrapolation"
description: "Cours et exercices de Première STMG pour déterminer un ajustement affine, l’utiliser en interpolation ou extrapolation et critiquer le modèle."
---

# N16 — Ajustement affine, interpolation et extrapolation

L’ajustement affine propose une droite pour résumer une tendance statistique. Les documents font déterminer cette droite, l’utiliser pour interpoler ou extrapoler, puis critiquer la pertinence du modèle. Les prévisions doivent rester liées au contexte et aux limites des données, surtout lorsque l’on sort de la zone observée.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N15-statistiques-deux-variables/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N15 — Statistiques à deux variables : nuages et point moyen</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N17-probabilites-conditionnelles/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N17 — Probabilités conditionnelles et indépendance</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N16_AJUSTEMENT_AFFINE_INTERPOLATION_EXTRAPOLATION.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N16-ajustement-affine/">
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

    - Déterminer un ajustement affine.
    - Utiliser une droite d’ajustement pour interpoler ou extrapoler.
    - Critiquer la pertinence d’un modèle.

## Voir aussi

- [N15 — Statistiques à deux variables : nuages et point moyen](N15-statistiques-deux-variables.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N16 — Ajustement affine, interpolation et extrapolation](../cours/COURS_N16_AJUSTEMENT_AFFINE_INTERPOLATION_EXTRAPOLATION.pdf)
- [TD N16 — Ajustement affine, interpolation et extrapolation](../td/TD_N16_AJUSTEMENT_AFFINE_INTERPOLATION_EXTRAPOLATION.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N16 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N16-ajustement-affine.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Modéliser un nuage par une droite](../parcours-guide/PARCOURS_GUIDE_N16_FICHE_1.pdf)
- 📝 [Fiche 2 — Ajuster avec la méthode de Mayer](../parcours-guide/PARCOURS_GUIDE_N16_FICHE_2.pdf)
- 📝 [Fiche 3 — Prévoir avec une droite d'ajustement](../parcours-guide/PARCOURS_GUIDE_N16_FICHE_3.pdf)
- 📝 [Fiche passerelle — Prévoir et critiquer](../parcours-guide/PARCOURS_GUIDE_N16_FICHE_4.pdf)

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Un ajustement affine approche un nuage de points presque rectiligne par une droite `y = ax+b`, qui résume une tendance globale. Il peut être obtenu au jugé (tracé visuel entre deux points lisibles), par la méthode de Mayer (on partage la série en deux groupes de même effectif, on calcule leurs points moyens `G1` et `G2`, et la droite `(G1G2)` est la droite d'ajustement — elle passe par le point moyen global), ou par une droite dite « des moindres carrés », fournie par une calculatrice, un tableur ou un logiciel : aucune théorie de calcul n'est exigée, cette droite est seulement lue sur l'outil.

    Interpoler, c'est estimer `y` pour une valeur de `x` intérieure à l'intervalle des abscisses observées ; extrapoler, c'est l'estimer pour une valeur extérieure à cet intervalle. Une interpolation est généralement moins risquée qu'une extrapolation proche, et une extrapolation lointaine peut être très peu fiable même si le calcul est correct : le modèle affine ne doit jamais être prolongé indéfiniment, car des contraintes réelles peuvent limiter la grandeur étudiée.

## Exemple

!!! exemple ""

    Pour une série budget publicitaire / ventes, un outil donne la droite d'ajustement `y ≈ 2,67x + 9,13`, avec des abscisses observées entre 2 et 12.

    Pour `x = 9`, on obtient `y ≈ 33,2` : comme `9 ∈ [2 ; 12]`, c'est une interpolation. Pour `x = 15`, on obtient `y ≈ 49,2` : comme `15 > 12`, c'est une extrapolation, à interpréter avec davantage de prudence.

## Repère historique — Legendre ajuste des observations imparfaites

!!! historique ""

    Adrien-Marie Legendre, méthode des moindres carrés, 1805
    {: .frise data-annee="1805" }

    En 1805, Adrien-Marie Legendre publie la méthode des moindres carrés dans un ouvrage consacré à la détermination des orbites des comètes. Le problème vient des observations : les mesures ne concordent pas exactement, alors qu’il faut en tirer une estimation cohérente. Cette méthode sera aussi développée par Gauss. Elle répond à un besoin d’ajustement, sans supposer que les mesures sont toutes parfaitement exactes. Sa théorie n’est pas nécessaire pour utiliser la droite fournie par un logiciel dans ce chapitre.

    Dans une illustration commerciale moderne fictive, un outil propose `y = 3x+10` à partir de budgets publicitaires `x` compris entre 2 et 12 milliers d’euros ; `y` représente des ventes en centaines d’articles. Pour `x = 8`, l’estimation est 34 centaines d’articles : c’est une interpolation. Pour `x = 20`, elle devient 70 centaines : c’est une extrapolation. L’ajustement ne garantit pas ces ventes, surtout hors de la zone observée. Le calcul peut être juste alors que la prévision devient peu crédible : capacité de vente, concurrence ou saturation peuvent rendre le prolongement de la droite inadapté.

    Source : [Biographical Encyclopedia of Astronomers, notice Legendre, hébergée par l’université de St Andrews](https://mathshistory.st-andrews.ac.uk/BEA/legendre_bea.pdf).
