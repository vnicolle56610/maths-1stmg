---
title: "Suites numériques : modèles discrets"
description: "Cours et exercices de Première STMG pour définir une suite, calculer des termes, utiliser différents modes de génération et représenter un modèle discret."
---

# N08 — Suites numériques : modèles discrets

Une suite numérique décrit une grandeur observée par étapes, souvent année après année ou période après période. Les ressources font utiliser différents modes de génération, calculer des termes et représenter graphiquement une suite. Le chapitre prépare les modèles arithmétiques et géométriques.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N07-second-degre-factorise/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N07 — Second degré factorisé : racines, signe et problèmes</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N09-suites-arithmetiques-geometriques/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N09 — Suites arithmétiques et géométriques</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N08_SUITES_NUMERIQUES_MODELES_DISCRETS.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N08-suites-numeriques-modeles/">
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

    - Comprendre une suite comme modèle discret.
    - Utiliser différents modes de génération.
    - Calculer des termes et représenter une suite.

## Voir aussi

- [N09 — Suites arithmétiques et géométriques](N09-suites-arithmetiques-geometriques.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N08 — Suites numériques : modèles discrets](../cours/COURS_N08_SUITES_NUMERIQUES_MODELES_DISCRETS.pdf)
- [TD N08 — Suites numériques : modèles discrets](../td/TD_N08_SUITES_NUMERIQUES_MODELES_DISCRETS.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N08 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N08-suites-numeriques-modeles.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Rang, terme et formule](../parcours-guide/PARCOURS_GUIDE_N08_FICHE_1.pdf) : Lire un rang et un terme, calculer un terme avec une formule explicite, interpréter le résultat.
- 📝 [Fiche 2 — Calculer avec une récurrence](../parcours-guide/PARCOURS_GUIDE_N08_FICHE_2.pdf) : Calculer des termes de proche en proche et traduire une situation par une relation de récurrence.
- 📝 [Fiche 3 — Représenter une suite](../parcours-guide/PARCOURS_GUIDE_N08_FICHE_3.pdf) : Placer et lire des points, décrire le sens de variation, écrire une formule de tableur.
- 📝 [Fiche passerelle — Modéliser et comparer](../parcours-guide/PARCOURS_GUIDE_N08_FICHE_4.pdf) : Traduire une situation avec des départs et des arrivées, repérer une erreur, comparer deux prévisions.

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Une suite numérique est une liste ordonnée de nombres repérés par des entiers appelés rangs ; le nombre associé au rang `n` est noté `u(n)` — c'est le terme de rang `n`. Une évolution est discrète lorsqu'elle est observée à des étapes séparées (chaque mois, chaque année…), ce qui explique que les rangs soient des entiers.

    Une suite peut être définie par une formule explicite, où `u(n)` s'exprime directement en fonction de `n` (utile pour calculer un terme éloigné), ou par une relation de récurrence, où l'on connaît un terme initial et une règle donnant chaque terme à partir du précédent (le calcul se fait alors pas à pas). La représentation graphique d'une suite est un nuage de points `(n ; u(n))` : les points ne sont jamais reliés, car aucun terme n'est défini entre deux rangs entiers. Une suite est croissante lorsque `u(n+1) ⩾ u(n)`, décroissante lorsque `u(n+1) ⩽ u(n)` ; elle peut aussi n'être ni l'une ni l'autre.

## Exemple

!!! exemple ""

    Deux modèles décrivent le nombre de comptes actifs d'une plateforme : `u(n) = 400 + 35n` (formule explicite) et `v(0) = 400`, `v(n+1) = 0,9 × v(n) + 80` (récurrence).

    Avec `u`, on calcule directement `u(10)`. Avec `v`, il faut calculer successivement `v(1) = 440`, puis `v(2) = 476`, etc. : la récurrence impose un calcul pas à pas.

## Repère historique — Halley ordonne les données de mortalité par âge

!!! historique ""

    Edmond Halley, table de mortalité de Breslau, 1693
    {: .frise data-annee="1693" }

    En 1693, Edmond Halley publie une table de mortalité à partir de données de la ville de Breslau, aujourd’hui Wrocław. Ce travail relie l’âge à la mortalité et contribue au développement des tables utilisées en assurance sur la vie. L’enjeu est d’organiser des nombres pour comparer les âges, plutôt que de conserver seulement un total global. Ce contexte illustre l’utilité de valeurs rangées selon un indice entier ; il ne suppose pas que leur évolution obéisse à une règle simple et constante.

    Dans une illustration moderne entièrement fictive, on suit un groupe initial de 1 000 personnes, sans nouvelle entrée. On note `u(n)` le nombre de personnes encore en vie au bout de `n` années : `u(0) = 1000`, `u(1) = 990`, `u(2) = 977`. Le rang mesure une durée et le terme un effectif. Ces trois observations définissent les premières valeurs, mais ne donnent pas automatiquement une formule pour `u(10)`. Une relation de récurrence serait une hypothèse supplémentaire à préciser. Les notations sont actuelles ; ces nombres ne proviennent pas de la table de Halley.

    Source : [MacTutor, université de St Andrews, Edmond Halley et sa table de 1693](https://mathshistory.st-andrews.ac.uk/Biographies/Halley/).
