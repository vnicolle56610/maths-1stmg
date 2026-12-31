---
title: "Variations et extremums par dérivation"
description: "Cours et exercices de Première STMG pour utiliser le signe de la dérivée, construire un tableau de variations et résoudre une optimisation simple."
---

# N13 — Variations et extremums par dérivation

Le signe de la dérivée permet d’organiser l’étude des variations d’une fonction. Les ressources font construire des tableaux de variations, repérer des extremums et traiter des problèmes simples d’optimisation. L’attention porte sur le lien entre calcul de dérivée, signe et interprétation graphique ou économique.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N12-fonction-derivee-polynomes/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N12 — Fonction dérivée et polynômes de degré au plus 3</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N14-synthese-analyse-gestion/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N14 — Synthèse d'analyse et problèmes de gestion</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N13_VARIATIONS_EXTREMUMS_DERIVATION.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N13-variations-extremums/">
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

    - Relier le signe de la dérivée aux variations.
    - Construire un tableau de variations.
    - Résoudre un problème d’optimisation simple.

## Voir aussi

- [N12 — Fonction dérivée et polynômes de degré au plus 3](N12-fonction-derivee-polynomes.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N13 — Variations et extremums par dérivation](../cours/COURS_N13_VARIATIONS_EXTREMUMS_DERIVATION.pdf)
- [TD N13 — Variations et extremums par dérivation](../td/TD_N13_VARIATIONS_EXTREMUMS_DERIVATION.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N13 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N13-variations-extremums.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Du signe de la dérivée aux variations](../parcours-guide/PARCOURS_GUIDE_N13_FICHE_1.pdf) : Trouver le signe d'une dérivée du premier degré ou factorisée, puis traduire ce signe en variations.
- 📝 [Fiche 2 — Construire et lire un tableau de variations](../parcours-guide/PARCOURS_GUIDE_N13_FICHE_2.pdf) : Étudier une fonction de degré 2 avec sa dérivée, lire le minimum et le maximum, puis conclure dans un contexte.
- 📝 [Fiche 3 — Étudier une fonction de degré 3](../parcours-guide/PARCOURS_GUIDE_N13_FICHE_3.pdf) : Vérifier la forme factorisée d'une dérivée, dresser le tableau de variations d'une fonction de degré 3 et comparer avec les bornes.
- 📝 [Fiche passerelle — Optimiser et conseiller](../parcours-guide/PARCOURS_GUIDE_N13_FICHE_4.pdf) : Écrire la grandeur à optimiser, tenir compte de l'intervalle d'étude, puis conseiller un responsable.

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Sur un intervalle `I`, si `f'(x) ⩾ 0`, alors `f` est croissante sur `I` ; si `f'(x) ⩽ 0`, alors `f` est décroissante. Pour étudier les variations : calculer `f'(x)`, résoudre `f'(x) = 0`, étudier le signe de `f'`, puis en déduire les variations et les valeurs utiles de `f`. Si `f'` change de signe de négatif à positif en `a`, `f` admet un minimum local en `a` ; de positif à négatif, un maximum local.

    Sur un intervalle fermé, un extremum local n'est pas nécessairement l'extremum sur tout l'intervalle : il faut comparer les valeurs de `f` aux points critiques et aux deux bornes avant de conclure. Une optimisation en contexte se conclut toujours par une interprétation avec les unités.

## Exemple

!!! exemple ""

    Le bénéfice d'une entreprise, en milliers d'euros, est `P(x) = -x² + 48x - 320` pour `x ∈ [0 ; 40]`, où `x` est un nombre de centaines d'articles.

    `P'(x) = -2x + 48` est positif sur `[0 ; 24[`, nul en 24, négatif sur `]24 ; 40]` : `P` croît puis décroît, avec un maximum en `x = 24`. Comme `P(24) = 256`, le bénéfice maximal est de 256 000 euros pour une production de 2400 articles.

## Repère historique — Fermat cherche où une grandeur est maximale

!!! historique ""

    Pierre de Fermat, XVIIe siècle
    {: .frise data-annee="1640" data-etiquette="XVIIe s." }

    Au XVIIe siècle, Pierre de Fermat élabore des méthodes pour déterminer des maxima et des minima. Ces recherches précèdent la présentation actuelle du calcul différentiel et circulent notamment par sa correspondance avec d’autres mathématiciens. Leur question centrale reste familière : parmi les valeurs possibles d’une grandeur, laquelle est la plus grande ou la plus petite ? Le tableau de variations utilisé au lycée est notre outil actuel, et non une présentation attribuée à Fermat.

    Dans un exemple moderne fictif, une entreprise dispose de 40 mètres de clôture pour un enclos rectangulaire. Si un côté mesure `x` mètres, l’autre mesure `20-x` mètres, avec `0 < x < 20`. L’aire est `A(x) = x(20-x)` et sa dérivée vaut `A'(x) = 20-2x`. Elle est positive avant 10 et négative après 10 : l’aire croît puis décroît, avec un maximum de 100 m² pour un carré de côté 10 mètres. L’annulation de la dérivée fournit une valeur à examiner ; c’est l’étude du signe sur tout le domaine qui justifie ici le maximum. La conclusion combine calcul, contrainte de clôture et unité d’aire.

    Source : [MacTutor, université de St Andrews, Fermat et ses méthodes de maxima et minima](https://mathshistory.st-andrews.ac.uk/Biographies/Fermat/).
