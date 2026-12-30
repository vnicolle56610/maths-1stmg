---
title: "Probabilités conditionnelles et indépendance"
description: "Cours et exercices de Première STMG pour utiliser arbres, tableaux croisés, probabilités conditionnelles, indépendance et probabilités totales."
---

# N17 — Probabilités conditionnelles et indépendance

Les probabilités conditionnelles servent à tenir compte d’une information déjà connue. Les ressources consolident les arbres et tableaux croisés, puis introduisent l’indépendance et la formule des probabilités totales. L’enjeu est de choisir le bon événement de référence avant de calculer.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N16-ajustement-affine/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N16 — Ajustement affine, interpolation et extrapolation</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N18-bernoulli-arbres/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N18 — Épreuves indépendantes de Bernoulli et arbres</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N17_PROBABILITES_CONDITIONNELLES_INDEPENDANCE.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N17-probabilites-conditionnelles/">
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

    - Consolider les arbres et tableaux croisés.
    - Calculer une probabilité conditionnelle.
    - Introduire indépendance et probabilités totales.

## Voir aussi

- [N18 — Épreuves indépendantes de Bernoulli et arbres](N18-bernoulli-arbres.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N17 — Probabilités conditionnelles et indépendance](../cours/COURS_N17_PROBABILITES_CONDITIONNELLES_INDEPENDANCE.pdf)
- [TD N17 — Probabilités conditionnelles et indépendance](../td/TD_N17_PROBABILITES_CONDITIONNELLES_INDEPENDANCE.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N17 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N17-probabilites-conditionnelles.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Lire un tableau croisé](../parcours-guide/PARCOURS_GUIDE_N17_FICHE_1.pdf) : Compléter un tableau croisé, calculer une probabilité et une probabilité conditionnelle, choisir la bonne notation.
- 📝 [Fiche 2 — Utiliser un arbre pondéré](../parcours-guide/PARCOURS_GUIDE_N17_FICHE_2.pdf) : Compléter un arbre, calculer la probabilité d'un chemin, puis une probabilité totale.
- 📝 [Fiche 3 — Reconnaître l'indépendance](../parcours-guide/PARCOURS_GUIDE_N17_FICHE_3.pdf) : Calculer une probabilité conditionnelle avec la formule, puis tester l'indépendance de deux événements.
- 📝 [Fiche passerelle — Remonter l'arbre et décider](../parcours-guide/PARCOURS_GUIDE_N17_FICHE_4.pdf) : Calculer une probabilité conditionnelle à partir d'un arbre, repérer une erreur et conseiller un responsable.

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Si `P(A) > 0`, la probabilité de `B` sachant `A` est `P_A(B) = P(A∩B)/P(A)`, d'où la formule du produit `P(A∩B) = P(A) × P_A(B)`. Il faut bien distinguer `P(A∩B)`, `P_A(B)` et `P_B(A)` : ces trois nombres portent sur des dénominateurs différents et répondent à des questions différentes.

    Dans un arbre pondéré, la somme des probabilités des branches issues d'un même nœud vaut 1, et la probabilité d'un chemin est le produit des probabilités rencontrées ; on additionne les probabilités des chemins incompatibles qui réalisent le même événement final. Comme `A` et `Ā` forment une partition de l'univers, la formule des probabilités totales donne, pour tout événement `B` : `P(B) = P(A)×P_A(B) + P(Ā)×P_Ā(B)`.

    Deux événements `A` et `B` sont indépendants lorsque `P_A(B) = P(B)`, ce qui équivaut à `P(A∩B) = P(A)×P(B)`. Indépendance et incompatibilité sont deux notions différentes : deux événements incompatibles de probabilités non nulles ne sont jamais indépendants.

## Exemple

!!! exemple ""

    Un site étudie 1000 commandes : 300 sont express, 80 sont en retard, et 45 sont à la fois express et en retard.

    `P(E∩R) = 45/1000 = 0,045` ; parmi les commandes express, `P_E(R) = 45/300 = 0,15` ; parmi les commandes en retard, `P_R(E) = 45/80 = 0,5625`. Ces trois calculs portent sur les mêmes 45 commandes, mais sur des univers de référence différents : toutes les commandes, puis les commandes express, puis les commandes en retard.

## Repère historique — Bayes et le rôle de l’information connue

!!! historique ""

    Thomas Bayes, mémoire communiqué par Richard Price, 1763
    {: .frise data-annee="1763" }

    En 1763, Richard Price communique à la Royal Society un mémoire retrouvé parmi les papiers de Thomas Bayes, mort deux ans auparavant. Le travail porte sur la manière de raisonner sur une probabilité à partir d’observations. Ce problème historique contribue au développement du raisonnement probabiliste tenant compte de l’information disponible. Il ne se réduit pas à notre formule scolaire du conditionnement, et les notations du chapitre sont actuelles.

    Considérons une situation moderne fictive : sur 1 000 commandes, 100 viennent d’un fournisseur A ; 20 de ces commandes sont défectueuses. Les 900 autres commandes comptent 30 défauts. Parmi les commandes de A, la proportion défectueuse est `20/100 = 20 %`. Parmi les 50 commandes défectueuses, la proportion provenant de A est `20/50 = 40 %`. Les deux calculs utilisent les mêmes 20 commandes, mais l’information connue change le groupe de référence. Une forte proportion de défauts chez un fournisseur ne donne donc pas directement sa part parmi tous les défauts. Un tableau croisé permet de vérifier les effectifs et de choisir le bon dénominateur, sans nouvelle formule à apprendre.

    Source : [Mémoire de Bayes communiqué par Price, lu le 23 décembre 1763, transcription hébergée par Royal Holloway, université de Londres](https://www.gtfp.cs.rhul.ac.uk/pulskamp/Bayes/bayesessay-rjp.pdf).
