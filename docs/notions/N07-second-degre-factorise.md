---
title: "Second degré factorisé : racines, signe et problèmes"
description: "Cours et exercices de Première STMG pour utiliser une forme factorisée, trouver les racines et étudier le signe d’une expression du second degré."
---

# N07 — Second degré factorisé : racines, signe et problèmes

La forme factorisée rend visibles les racines d’une expression du second degré. Les ressources font vérifier une racine conjecturée, factoriser dans des cas simples et utiliser cette écriture pour étudier le signe. Ce travail prolonge la lecture des paraboles et sert dans des problèmes contextualisés.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N06-second-degre-paraboles/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N06 — Fonctions du second degré : paraboles et formes simples</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N08-suites-numeriques-modeles/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N08 — Suites numériques : modèles discrets</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N07_SECOND_DEGRE_FACTORISE.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N07-second-degre-factorise/">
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

    - Vérifier une racine conjecturée.
    - Factoriser dans des cas simples lorsqu’une racine est connue.
    - Utiliser une forme factorisée pour trouver racines et signe.

## Voir aussi

- [N06 — Fonctions du second degré : paraboles et formes simples](N06-second-degre-paraboles.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N07 — Second degré factorisé : racines, signe et problèmes](../cours/COURS_N07_SECOND_DEGRE_FACTORISE.pdf)
- [TD N07 — Second degré factorisé : racines, signe et problèmes](../td/TD_N07_SECOND_DEGRE_FACTORISE.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N07 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N07-second-degre-factorise.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Trouver les racines](../parcours-guide/PARCOURS_GUIDE_N07_FICHE_1.pdf)
- 📝 [Fiche 2 — Étudier le signe](../parcours-guide/PARCOURS_GUIDE_N07_FICHE_2.pdf)
- 📝 [Fiche 3 — Conclure en gestion](../parcours-guide/PARCOURS_GUIDE_N07_FICHE_3.pdf)
- 📝 [Fiche passerelle — Enchaîner et décider](../parcours-guide/PARCOURS_GUIDE_N07_FICHE_4.pdf)

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Un nombre réel `α` est une racine d'un polynôme `P` lorsque `P(α) = 0` ; pour vérifier qu'un nombre conjecturé est une racine, on remplace `x` par ce nombre. Dans une forme factorisée `P(x) = a(x-x1)(x-x2)`, les racines sont directement `x1` et `x2`, car un produit est nul si et seulement si l'un de ses facteurs est nul. Lorsqu'une racine est déjà connue, on peut factoriser dans les cas simples en cherchant `P(x) = (x-α)(ax+d)`, puis en identifiant `d` par développement.

    Pour `x1 < x2`, la forme `a(x-x1)(x-x2)` est du signe de `a` à l'extérieur des racines, et du signe opposé entre elles ; les racines elles-mêmes annulent l'expression. Dans un problème, « équilibre » se traduit souvent par `P(x) = 0`, « gain » par `P(x) > 0`, « perte » par `P(x) < 0` — on résout puis on croise avec l'intervalle admissible du contexte avant de conclure. Lorsqu'aucune factorisation simple n'apparaît, un balayage numérique donne un encadrement approché, jamais une valeur exacte.

## Exemple

!!! exemple ""

    Le bénéfice d'une entreprise, en milliers d'euros, est modélisé sur `[0 ; 10]` par `B(x) = -0,5(x-2)(x-8)`, où `x` est le nombre de centaines d'articles vendus.

    Les racines sont 2 et 8 : ce sont les seuils d'équilibre. Comme le coefficient est négatif, `B(x) > 0` pour `x ∈ ]2 ; 8[` : l'entreprise réalise un bénéfice lorsqu'elle vend strictement entre 200 et 800 articles.

## Repère historique — Des dettes de Brahmagupta aux racines admissibles

!!! historique ""

    Brahmagupta, Inde, 628
    {: .frise data-annee="628" }

    En 628, le mathématicien indien Brahmagupta présente des règles de calcul faisant intervenir des quantités positives et négatives, exprimées notamment en termes de biens et de dettes. Il travaille aussi sur des problèmes du second degré. Cette prise en compte des quantités négatives élargit le calcul : un résultat négatif peut avoir un sens, mais ce sens dépend de ce que représente l’inconnue. Les notations et les tableaux de signes du cours sont toutefois modernes.

    Considérons un exemple moderne fictif : un rectangle a pour largeur `x` mètres, pour longueur `x+1` mètres et pour aire 6 m². Avec nos écritures, `x²+x-6 = (x-2)(x+3)`. Les deux racines du polynôme sont 2 et −3, ce que l’on vérifie par substitution. Pourtant, seule la valeur 2 convient comme largeur ; une longueur négative n’est pas admissible ici. Si l’inconnue représentait un solde financier, sa négativité ne suffirait pas à l’exclure. Résoudre l’équation et interpréter ses racines sont donc deux étapes distinctes : l’intervalle autorisé par le problème fait partie de la réponse.

    Source : [MacTutor, université de St Andrews, Brahmagupta, calcul des dettes et des biens](https://mathshistory.st-andrews.ac.uk/Biographies/Brahmagupta/).
