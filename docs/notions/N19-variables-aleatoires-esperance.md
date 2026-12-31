---
title: "Variables aléatoires, espérance et simulation"
description: "Cours et exercices de Première STMG pour définir une variable aléatoire discrète, calculer une loi, une espérance et simuler une loi de Bernoulli."
---

# N19 — Variables aléatoires, espérance et simulation

Une variable aléatoire associe une valeur numérique aux issues d’une expérience. Les ressources font établir une loi de probabilité, calculer une espérance et utiliser la simulation, notamment autour de la loi de Bernoulli. L’objectif est d’interpréter le résultat moyen attendu, pas seulement d’appliquer une formule.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N18-bernoulli-arbres/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N18 — Épreuves indépendantes de Bernoulli et arbres</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N20-synthese-annuelle-epreuve/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N20 — Synthèse annuelle et préparation à l'épreuve anticipée</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N19_VARIABLES_ALEATOIRES_ESPERANCE_SIMULATION.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N19-variables-aleatoires-esperance/">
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

    - Définir une variable aléatoire discrète en contexte.
    - Calculer une loi de probabilité et une espérance.
    - Reconnaître et simuler une loi de Bernoulli.

## Voir aussi

- [N18 — Épreuves indépendantes de Bernoulli et arbres](N18-bernoulli-arbres.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N19 — Variables aléatoires, espérance et simulation](../cours/COURS_N19_VARIABLES_ALEATOIRES_ESPERANCE_SIMULATION.pdf)
- [TD N19 — Variables aléatoires, espérance et simulation](../td/TD_N19_VARIABLES_ALEATOIRES_ESPERANCE_SIMULATION.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N19 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N19-variables-aleatoires-esperance.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Lire et compléter une loi de probabilité](../parcours-guide/PARCOURS_GUIDE_N19_FICHE_1.pdf) : Trouver les valeurs d'une variable aléatoire, compléter sa loi, puis calculer une probabilité comme P(X ⩽ a).
- 📝 [Fiche 2 — Calculer et interpréter une espérance](../parcours-guide/PARCOURS_GUIDE_N19_FICHE_2.pdf) : Calculer une espérance, traiter un gain algébrique, puis interpréter le résultat comme une moyenne à long terme.
- 📝 [Fiche 3 — Loi de Bernoulli et simulation](../parcours-guide/PARCOURS_GUIDE_N19_FICHE_3.pdf) : Écrire une loi de Bernoulli, comprendre un programme de simulation, puis comparer une fréquence observée et une probabilité.
- 📝 [Fiche passerelle — Comparer deux offres et décider](../parcours-guide/PARCOURS_GUIDE_N19_FICHE_4.pdf) : Comparer deux espérances, fixer un prix, puis conseiller une décision en tenant compte du risque.

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Une variable aléatoire discrète `X` associe un nombre réel à chaque issue d'une expérience aléatoire. Sa loi de probabilité associe à chaque valeur possible `xᵢ` la probabilité `P(X=xᵢ)`, avec la somme de toutes ces probabilités égale à 1 ; les valeurs `xᵢ` elles-mêmes ne sont pas des probabilités, elles peuvent être négatives (un gain algébrique, par exemple).

    L'espérance de `X` est `E(X) = x1×p1 + ⋯ + xn×pn` : une moyenne pondérée des valeurs possibles. Ce n'est pas nécessairement une valeur que `X` peut prendre, et elle ne prédit pas le résultat d'une expérience unique — elle s'interprète comme la moyenne observée sur un grand nombre de répétitions comparables. La loi de Bernoulli de paramètre `p` correspond à `X=1` en cas de succès et `X=0` en cas d'échec, avec `P(X=1)=p` ; son espérance est `E(X) = p`.

    Une simulation permet d'observer la fluctuation d'échantillonnage : deux échantillons de même taille, obtenus avec le même paramètre `p`, ne donnent généralement pas exactement la même fréquence de succès. Lorsque la taille de l'échantillon augmente, les fréquences observées ont tendance à se concentrer davantage autour de `p`.

## Exemple

!!! exemple ""

    Un jeu promotionnel fait gagner 0 € (60 % des clients), 2 € (30 %) ou 8 € (10 %). En notant `X` le montant du bon gagné :

    `E(X) = 0×0,60 + 2×0,30 + 8×0,10 = 1,40`. L'enseigne doit prévoir un coût moyen de 1,40 € par client, sur un grand nombre de clients — ce n'est le montant gagné par aucun client en particulier.

## Repère historique — Huygens attribue une valeur à une chance

!!! historique ""

    Christiaan Huygens, *De ratiociniis in ludo aleae*, 1657
    {: .frise data-annee="1657" }

    En 1657, Christiaan Huygens publie De ratiociniis in ludo aleae, un traité sur le calcul dans les jeux de hasard. Une question centrale est d’évaluer ce que vaut une chance de recevoir différents montants. Le raisonnement conduit à pondérer les gains possibles selon leurs chances de survenir : c’est l’idée que l’on retrouve dans l’espérance. Nos variables aléatoires et nos notations actuelles ne sont pas celles du traité.

    Dans le jeu promotionnel moderne fictif de l’exemple, un client reçoit un bon de 0 €, 2 € ou 8 €, avec les probabilités respectives 0,60, 0,30 et 0,10. Le montant moyen prévu est 1,40 € par client. Pour 1 000 participations ayant chacune cette loi, le total des montants des bons a une espérance de 1 400 €. Ce montant n’est pas un plafond garanti : une simulation peut donner un total supérieur ou inférieur. Si l’on simule des participations indépendantes, on peut observer cette fluctuation. Pour l’enseigne, le calcul porte ici sur la valeur faciale des bons attribués, pas automatiquement sur le coût réel de leur utilisation, qui dépend d’autres conditions commerciales.

    Source : [Bibliothèque de l’ETH Zurich, des jeux de hasard à la théorie des probabilités](https://library.ethz.ch/en/collections-and-archives/platforms/virtual-exhibitions/Its-all-math-and-games/game-types/from-games-of-chance-to-probability-theory.html).
