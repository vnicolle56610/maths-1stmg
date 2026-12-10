---
title: "Second degré : paraboles et formes simples"
description: "Cours et exercices de Première STMG pour reconnaître une parabole, lire son sommet, son axe et ses variations dans des formes simples."
---

# N06 — Fonctions du second degré : paraboles et formes simples

Une fonction du second degré se reconnaît souvent à sa parabole. Les ressources travaillent l’allure de la courbe, l’axe de symétrie, le sommet, les variations et l’association entre une expression simple et sa représentation. Cette première approche reste graphique avant l’utilisation de formes factorisées.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N05-taux-variation-fonctions/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N05 — Taux de variation et fonctions monotones</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N07-second-degre-factorise/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N07 — Second degré factorisé : racines, signe et problèmes</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N06_FONCTIONS_SECOND_DEGRE_PARABOLES_FORMES_SIMPLES.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N06-second-degre-paraboles/">
      <strong>Je m’entraîne</strong>
      <span class="notion-work-advice">Essayer une série courte, puis vérifier ma réponse.</span>
      <span class="notion-work-action">Lancer un entraînement <span aria-hidden="true">→</span></span>
    </a>
  </div>
</nav>
<!-- CHOIX-RESSOURCES:END -->

## Objectifs

!!! objectifs ""

    - Reconnaître une parabole.
    - Associer une courbe à une expression simple.
    - Identifier allure, axe de symétrie, sommet et variations.

## Voir aussi

- [N07 — Second degré factorisé : racines, signe et problèmes](N07-second-degre-factorise.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N06 — Fonctions du second degré : paraboles et formes simples](../cours/COURS_N06_FONCTIONS_SECOND_DEGRE_PARABOLES_FORMES_SIMPLES.pdf)
- [TD N06 — Fonctions du second degré : paraboles et formes simples](../td/TD_N06_FONCTIONS_SECOND_DEGRE_PARABOLES_FORMES_SIMPLES.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N06 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N06-second-degre-paraboles.md)
<!-- AUTOMATISMES-WEB:END -->

## Notions essentielles

!!! essentiel ""

    Une fonction polynôme du second degré s'écrit `f(x) = ax² + bx + c`, avec `a ≠ 0`. Sa courbe est une parabole : elle possède un axe de symétrie vertical et un sommet situé sur cet axe — un minimum si `a > 0`, un maximum si `a < 0`. Deux abscisses symétriques par rapport à l'axe ont la même image.

    Pour une forme `a(x-h)² + k`, l'axe est directement `x = h` et le sommet est `S(h ; k)` : cette lecture directe ne demande aucune formule générale du sommet. Pour une forme factorisée `a(x-x1)(x-x2)`, l'axe de symétrie est à mi-distance des racines, `x = (x1+x2)/2`, et le sommet s'obtient en calculant l'image de cette abscisse.

## Exemple

!!! exemple ""

    Le bénéfice mensuel d'une entreprise, en milliers d'euros, est modélisé par `B(x) = -2(x-5)² + 18`, où `x` est le prix de vente en dizaines d'euros.

    L'axe est `x = 5` et le sommet est `S(5 ; 18)`. Comme le coefficient est négatif, il s'agit d'un maximum : le bénéfice est maximal, égal à 18 milliers d'euros, pour un prix de 50 euros.

## Repère historique — La parabole avant les formules de bénéfice

!!! historique ""

    Apollonius de Perge, *Coniques*, vers 200 avant notre ère
    {: .frise data-annee="-200" data-etiquette="v. −200" }

    Vers 200 avant notre ère, Apollonius de Perge étudie dans ses Coniques des courbes obtenues en coupant un cône par un plan, dont la parabole. Il développe un travail géométrique sur ces courbes, sans utiliser nos formules de fonctions ni nos coordonnées actuelles. Une parabole est donc d’abord un objet géométrique ; son emploi pour représenter une expression du second degré appartient à une autre étape de l’histoire des mathématiques.

    Dans le modèle économique moderne fictif de l’exemple, `B(x) = -2(x-5)² + 18`, le calcul permet de retrouver la symétrie du dessin : `B(4) = B(6) = 16`. Les prix de 40 € et 60 € donnent ainsi le même bénéfice de 16 milliers d’euros dans ce modèle. Comme un carré est positif ou nul, `B(x)` ne dépasse pas 18, valeur atteinte pour `x = 5`. Le sommet traduit ici un bénéfice maximal. Cette lecture économique est actuelle : elle ne décrit pas une application d’Apollonius. La forme de la courbe permet de relier symétrie, expression et interprétation, sans formule générale du sommet.

    Source : [MacTutor, université de St Andrews, Apollonius de Perge et les Coniques](https://mathshistory.st-andrews.ac.uk/Biographies/Apollonius/).
