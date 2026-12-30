---
title: "Suites arithmétiques et géométriques en STMG"
description: "Cours et exercices de Première STMG pour reconnaître des modèles discrets linéaires ou exponentiels, travailler récurrence et formule explicite."
---

# N09 — Suites arithmétiques et géométriques

Les suites arithmétiques et géométriques modélisent deux types d’évolutions discrètes. Les ressources font reconnaître un ajout constant ou une multiplication constante, travailler récurrence et formule explicite, puis comparer croissance linéaire et croissance exponentielle dans des situations accessibles. Les tableaux de valeurs aident à garder le sens des calculs.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N08-suites-numeriques-modeles/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N08 — Suites numériques : modèles discrets</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N10-evolution-seuils-python/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N10 — Modèles d'évolution, seuils, tableur et Python</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N09_SUITES_ARITHMETIQUES_GEOMETRIQUES.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N09-suites-arithmetiques-geometriques/">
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

    - Reconnaître un modèle discret linéaire ou exponentiel.
    - Travailler récurrence et formule explicite.
    - Comparer croissances arithmétique et géométrique.

## Voir aussi

- [N08 — Suites numériques : modèles discrets](N08-suites-numeriques-modeles.md)
- [N10 — Modèles d’évolution, seuils, tableur et Python](N10-evolution-seuils-python.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N09 — Suites arithmétiques et géométriques](../cours/COURS_N09_SUITES_ARITHMETIQUES_GEOMETRIQUES.pdf)
- [TD N09 — Suites arithmétiques et géométriques](../td/TD_N09_SUITES_ARITHMETIQUES_GEOMETRIQUES.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N09 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N09-suites-arithmetiques-geometriques.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Ajouter ou multiplier ?](../parcours-guide/PARCOURS_GUIDE_N09_FICHE_1.pdf)
- 📝 [Fiche 2 — Utiliser une formule explicite](../parcours-guide/PARCOURS_GUIDE_N09_FICHE_2.pdf)
- 📝 [Fiche 3 — Variations et comparaison](../parcours-guide/PARCOURS_GUIDE_N09_FICHE_3.pdf)
- 📝 [Fiche passerelle — Choisir un modèle et décider](../parcours-guide/PARCOURS_GUIDE_N09_FICHE_4.pdf)

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Une suite `u` est arithmétique lorsqu'on passe d'un terme au suivant en ajoutant toujours le même nombre `r`, la raison : `u(n+1) = u(n) + r` ; elle modélise une évolution absolue constante, et son terme général est `u(n) = u(0) + nr`. On la reconnaît en vérifiant que les différences `u(n+1)-u(n)` sont toutes égales.

    Une suite `v` à termes strictement positifs est géométrique lorsqu'on passe d'un terme au suivant en multipliant toujours par le même nombre `q > 0`, la raison : `v(n+1) = q × v(n)` ; elle modélise une évolution relative constante, et son terme général est `v(n) = v(0) × qⁿ`. On la reconnaît en vérifiant que les quotients `v(n+1)/v(n)` sont tous égaux. Un taux d'évolution `t` se traduit en raison géométrique par `q = 1+t`.

    Une suite arithmétique de raison `r` est strictement croissante si `r > 0`, décroissante si `r < 0`. Une suite géométrique positive de raison `q` est strictement croissante si `q > 1`, décroissante si `0 < q < 1`. Une suite n'est pas nécessairement de l'un de ces deux types : il faut vérifier que la règle est valable pour tous les rangs étudiés.

## Exemple

!!! exemple ""

    Deux magasins partent de 500 clients. Le magasin A gagne 40 clients par mois : `u(n) = 500 + 40n`, arithmétique de raison 40. Le magasin B gagne 8 % de clients par mois : `v(n) = 500 × 1,08ⁿ`, géométrique de raison 1,08.

    Au rang 12 : `u(12) = 980`, tandis que `v(12) ≈ 1259`. Le modèle géométrique donne ici l'effectif le plus élevé, mais cette comparaison ne vaut que pour les rangs étudiés.

## Repère historique — Malthus compare deux rythmes de croissance

!!! historique ""

    Thomas Robert Malthus, *Essai sur le principe de population*, 1798
    {: .frise data-annee="1798" }

    Dans son Essai sur le principe de population, publié en 1798, Thomas Robert Malthus oppose une population qui, sans frein, pourrait croître selon une progression géométrique à des ressources alimentaires qu’il envisage selon une progression arithmétique. Ce raisonnement met en débat des hypothèses économiques et démographiques ; il ne constitue pas une loi universelle décrivant toutes les sociétés. Son intérêt mathématique est de distinguer une multiplication répétée d’un ajout répété.

    Voici une illustration moderne fictive, distincte des données et des exemples de Malthus : deux indices valent initialement 100. Le premier gagne 20 points par période, le second est multiplié par 1,20. Après une période, ils valent tous deux 120 ; après deux périodes, ils valent respectivement 140 et 144. Une même première hausse peut donc cacher deux règles différentes. Avec les notations du chapitre, les modèles sont `u(n) = 100+20n` et `v(n) = 100 × 1,20ⁿ`. Pour appliquer l’un d’eux à une situation réelle, il faut justifier la règle et la durée pendant laquelle on la suppose valable : quelques valeurs ne garantissent pas une prévision indéfinie.

    Source : [Université Fordham, texte du premier Essai de Malthus sur la population (1798)](https://sourcebooks.web.fordham.edu/mod/1798malthus.asp).
