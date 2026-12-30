---
title: "Taux de variation et fonctions monotones"
description: "Cours et exercices de Première STMG pour interpréter un taux de variation, le relier à une pente de sécante et caractériser la monotonie."
---

# N05 — Taux de variation et fonctions monotones

Le taux de variation mesure une évolution moyenne entre deux valeurs. Les documents le relient à la pente d’une sécante et à la monotonie d’une fonction sur un intervalle. Le travail fait le lien entre calcul, lecture graphique et interprétation d’une situation.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N04-fonctions-registres-lectures/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N04 — Fonctions : registres et lectures graphiques</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N06-second-degre-paraboles/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N06 — Fonctions du second degré : paraboles et formes simples</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N05_TAUX_VARIATION_FONCTIONS_MONOTONES.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N05-taux-variation-fonctions/">
      <strong>Je m’entraîne</strong>
      <span class="notion-work-advice">Essayer une série courte, puis vérifier ma réponse.</span>
      <span class="notion-work-action">Lancer un entraînement <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="#parcours-guide">
      <strong>Je reprends les bases</strong>
      <span class="notion-work-advice">Choisir une fiche avec un exemple résolu.</span>
      <span class="notion-work-action">Voir les fiches guidées <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../preparer-evaluation/#mt3-2026-2027">
      <strong>Je prépare un contrôle</strong>
      <span class="notion-work-advice">Retrouver les savoir-faire et les devoirs blancs.</span>
      <span class="notion-work-action">Préparer une évaluation <span aria-hidden="true">→</span></span>
    </a>
  </div>
</nav>
<!-- CHOIX-RESSOURCES:END -->

## Objectifs

!!! objectifs ""

    - Définir et interpréter un taux de variation.
    - Relier taux de variation et pente d’une sécante.
    - Caractériser une fonction monotone sur un intervalle.

## Voir aussi

- [N04 — Fonctions : registres et lectures graphiques](N04-fonctions-registres-lectures.md)
- [N11 — Nombre dérivé : sécantes, tangentes, interprétation](N11-nombre-derive-tangentes.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N05 — Taux de variation et fonctions monotones](../cours/COURS_N05_TAUX_VARIATION_FONCTIONS_MONOTONES.pdf)
- [TD N05 — Taux de variation et fonctions monotones](../td/TD_N05_TAUX_VARIATION_FONCTIONS_MONOTONES.pdf)
- [Corrigé TD N05](../corriges/CORRIGE_TD_N05_TAUX_VARIATION_FONCTIONS_MONOTONES.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTO-EVAL:START -->
- 🎯 Pour réviser : [devoir blanc du mini-test 3 du jeudi 17 décembre 2026](../preparer-evaluation/index.md#mt3-2026-2027)
<!-- AUTO-EVAL:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N05 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N05-taux-variation-fonctions.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Calculer et interpréter un taux](../parcours-guide/PARCOURS_GUIDE_N05_FICHE_1.pdf) · ✔️ [corrigé](../parcours-guide/PARCOURS_GUIDE_N05_FICHE_1_CORRIGE.pdf) : Repérer les données, calculer un taux de variation, donner son unité et le distinguer d'un taux d'évolution.
- 📝 [Fiche 2 — Lire et comprendre les variations](../parcours-guide/PARCOURS_GUIDE_N05_FICHE_2.pdf) · ✔️ [corrigé](../parcours-guide/PARCOURS_GUIDE_N05_FICHE_2_CORRIGE.pdf) : Calculer la pente d'une sécante, donner le signe d'un taux, lire les variations sur une courbe et comparer des images.
- 📝 [Fiche 3 — Sens et rythmes de variation](../parcours-guide/PARCOURS_GUIDE_N05_FICHE_3.pdf) · ✔️ [corrigé](../parcours-guide/PARCOURS_GUIDE_N05_FICHE_3_CORRIGE.pdf) : Relier le signe de tous les taux au sens de variation, reconnaître le taux constant d'une fonction affine et comparer des rythmes moyens dans un tableau.
- 📝 [Fiche passerelle — Choisir et justifier](../parcours-guide/PARCOURS_GUIDE_N05_FICHE_4.pdf) · ✔️ [corrigé](../parcours-guide/PARCOURS_GUIDE_N05_FICHE_4_CORRIGE.pdf) : Réfuter une affirmation sur le sens de variation, choisir les taux utiles pour comparer des rythmes et rédiger une conclusion prudente.

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier. Ne lire le corrigé qu'après avoir cherché.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Pour une fonction `f` et deux nombres distincts `a` et `b`, le taux de variation entre `a` et `b` est `τ(a;b) = (f(b)-f(a))/(b-a)` : il mesure la variation moyenne de `f(x)` par unité de variation de `x`, avec son unité propre (ce n'est pas un pourcentage). Graphiquement, ce taux est la pente de la sécante passant par `A(a ; f(a))` et `B(b ; f(b))`.

    Le signe du taux indique le sens : `τ(a;b) > 0` si la sécante monte, `< 0` si elle descend, `= 0` si elle est horizontale. Une fonction est croissante sur un intervalle `I` lorsque, pour tous `a < b` dans `I`, `f(a) ⩽ f(b)` ; elle est décroissante lorsque `f(a) ⩾ f(b)`. Une fonction est croissante sur `I` si et seulement si tous ses taux de variation sur `I` sont positifs ou nuls (décroissante : négatifs ou nuls) — un seul taux calculé sur un intervalle ne renseigne que sur cet intervalle.

    Pour une fonction affine `f(x) = mx+p`, le taux de variation entre deux nombres distincts vaut toujours `m` : le rythme de variation est constant, contrairement à une fonction non affine.

## Exemple

!!! exemple ""

    Le coût logistique `C(x)` d'une entreprise passe de 700 € à 1000 € entre 100 et 200 commandes, puis à 1600 € pour 350 commandes, puis à 2350 € pour 500 commandes.

    Les taux de variation successifs sont `(1000-700)/(200-100) = 3`, `(1600-1000)/(350-200) = 4`, puis `(2350-1600)/(500-350) = 5` euros par commande. Tous positifs : le coût est croissant, mais pas à rythme constant.

## Repère historique — Oresme donne une forme aux grandeurs qui varient

!!! historique ""

    Nicole Oresme, XIVe siècle
    {: .frise data-annee="1350" data-etiquette="XIVe s." }

    Au XIVe siècle, Nicole Oresme propose de représenter géométriquement une grandeur dont l’intensité varie, notamment dans l’étude du mouvement. Une longueur portée sur une ligne sert de référence ; des hauteurs représentent les intensités correspondantes. Ce travail montre l’intérêt d’un dessin pour comparer des variations. Il précède les conventions actuelles des graphiques et ne doit pas être confondu avec la définition moderne d’une fonction ou du taux de variation.

    Dans un exemple moderne fictif, un coût passe de 700 € pour 100 commandes à 1 000 € pour 200 commandes. Avec les outils du chapitre, la pente de la sécante vaut `(1000-700)/(200-100) = 3` euros par commande : le coût augmente en moyenne de 3 € par commande supplémentaire entre ces deux niveaux d’activité. Cela ne signifie ni une hausse de 3 %, ni un supplément constant de 3 € à chaque commande. Deux points donnent une variation moyenne ; pour affirmer que le coût est croissant sur tout l’intervalle, il faut connaître son comportement pour toutes les valeurs intermédiaires. Le dessin aide à poser cette question, sans remplacer sa vérification.

    Source : [MacTutor, université de St Andrews, Nicole Oresme et la représentation des grandeurs variables](https://mathshistory.st-andrews.ac.uk/Biographies/Oresme/).
