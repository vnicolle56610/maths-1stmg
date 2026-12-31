---
title: "Épreuves indépendantes de Bernoulli et arbres"
description: "Cours et exercices de Première STMG pour reconnaître une épreuve de Bernoulli et représenter des répétitions indépendantes avec un arbre."
---

# N18 — Épreuves indépendantes de Bernoulli et arbres

Une épreuve de Bernoulli n’a que deux issues : succès ou échec. Les ressources font reconnaître ce modèle, représenter des répétitions indépendantes et construire des arbres jusqu’à un nombre limité d’épreuves. Le calcul reste guidé par la structure de l’arbre.

<!-- NOTION-NAV:START -->
<nav class="notion-nav" aria-label="Navigation entre notions">
<a class="notion-nav__btn notion-nav__btn--prev" href="../N17-probabilites-conditionnelles/"><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M16 6v12L6 12z" fill="currentColor"/></svg></span><span class="notion-nav__text"><small>Notion précédente</small><span class="notion-nav__title">N17 — Probabilités conditionnelles et indépendance</span></span></a>
<a class="notion-nav__btn notion-nav__btn--next" href="../N19-variables-aleatoires-esperance/"><span class="notion-nav__text"><small>Notion suivante</small><span class="notion-nav__title">N19 — Variables aléatoires, espérance et simulation</span></span><span class="notion-nav__icon"><svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true"><path d="M8 6v12l10-6z" fill="currentColor"/></svg></span></a>
</nav>
<!-- NOTION-NAV:END -->

<!-- CHOIX-RESSOURCES:START -->
<nav class="notion-work" aria-labelledby="choisir-mon-travail">
  <h2 id="choisir-mon-travail">Par où commencer ?</h2>
  <div class="notion-work-grid">
    <a class="notion-work-card" href="../../cours/COURS_N18_EPREUVES_BERNOULLI_REPETITIONS_INDEPENDANTES.pdf">
      <strong>Je découvre</strong>
      <span class="notion-work-advice">Lire le cours et ses exemples.</span>
      <span class="notion-work-action">Ouvrir le cours <span aria-hidden="true">→</span></span>
    </a>
    <a class="notion-work-card" href="../../automatismes/qcm-N18-bernoulli-arbres/">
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

    - Reconnaître une épreuve de Bernoulli.
    - Représenter des répétitions indépendantes.
    - Construire et exploiter un arbre jusqu’à n ≤ 4.

## Voir aussi

- [N17 — Probabilités conditionnelles et indépendance](N17-probabilites-conditionnelles.md)
- [N19 — Variables aléatoires, espérance et simulation](N19-variables-aleatoires-esperance.md)

## Documents

<!-- AUTO-DOCS:START -->
- [Cours N18 — Épreuves indépendantes de Bernoulli et arbres](../cours/COURS_N18_EPREUVES_BERNOULLI_REPETITIONS_INDEPENDANTES.pdf)
- [TD N18 — Épreuves indépendantes de Bernoulli et arbres](../td/TD_N18_EPREUVES_BERNOULLI_REPETITIONS_INDEPENDANTES.pdf)
<!-- AUTO-DOCS:END -->

<!-- AUTOMATISMES-WEB:START -->
- ⚡ [Automatismes N18 en ligne : énoncés, corrigés et entraînement interactif](../automatismes/automatismes-N18-bernoulli-arbres.md)
<!-- AUTOMATISMES-WEB:END -->

<!-- PARCOURS-GUIDE:START -->
### Parcours guidé

Des fiches pour reprendre la notion en autonomie : à la maison, après une absence ou avant une évaluation. Chaque bloc commence par un **exemple résolu**. Les réponses sont imprimées **à l'envers** dans les cadres « Je vérifie » : répondre d'abord, retourner la feuille ensuite. En cas d'erreur, relire le cadre « Dans mon cours ».

**Pour réviser** : pour chaque bloc, tenter d'abord la dernière question sans aide. Si elle est réussie, passer au bloc suivant ; sinon, lire l'exemple résolu et faire tout le bloc. Terminer par les exercices du TD indiqués à côté des questions.

- 📝 [Fiche 1 — Reconnaître une épreuve de Bernoulli](../parcours-guide/PARCOURS_GUIDE_N18_FICHE_1.pdf) : Reconnaître une épreuve à deux issues, choisir le succès, donner son paramètre, puis décider si des répétitions sont identiques et indépendantes.
- 📝 [Fiche 2 — Calculer avec un arbre](../parcours-guide/PARCOURS_GUIDE_N18_FICHE_2.pdf) : Construire l'arbre de deux répétitions, calculer la probabilité d'un chemin, puis celle d'exactement un succès.
- 📝 [Fiche 3 — Exactement, au moins, au plus](../parcours-guide/PARCOURS_GUIDE_N18_FICHE_3.pdf) : Traduire une phrase par des chemins, calculer la probabilité d'exactement un ou deux succès sur trois, puis utiliser l'événement contraire.
- 📝 [Fiche passerelle — Choisir la bonne stratégie](../parcours-guide/PARCOURS_GUIDE_N18_FICHE_4.pdf) : Choisir entre un chemin, une somme de chemins et l'événement contraire, puis décider dans un contexte de gestion.

À la maison, ignorer les cases « STOP ». Faire le ticket de sortie seul, à la fin, puis l'apporter au cours suivant pour le faire vérifier.
<!-- PARCOURS-GUIDE:END -->

## Notions essentielles

!!! essentiel ""

    Une épreuve de Bernoulli est une expérience aléatoire à exactement deux issues : le succès `S`, de probabilité `p`, et l'échec `S̄`, de probabilité `1-p`. Le mot « succès » est une simple convention : il ne signifie pas forcément un résultat favorable dans le contexte.

    Répéter une même épreuve de Bernoulli de façon identique et indépendante signifie que la probabilité de succès reste `p` à chaque étape, et que le résultat d'une étape ne modifie pas les probabilités des étapes suivantes : les mêmes probabilités réapparaissent alors à chaque niveau de l'arbre, et la probabilité d'un chemin est le produit des probabilités de ses branches. On se limite à au plus 4 répétitions : pour calculer la probabilité d'un événement, on traduit l'événement en termes de `S` et `S̄`, on repère tous les chemins qui le réalisent, on calcule chaque chemin, puis on additionne. Pour « au moins un succès », il est souvent plus court de passer par l'événement contraire : `P(au moins un S) = 1 - P(aucun S)`.

## Exemple

!!! exemple ""

    Une entreprise envoie une offre à trois clients indépendants, chacun l'acceptant avec une probabilité de 0,30.

    « Exactement deux succès » correspond aux trois chemins `SSS̄`, `SS̄S`, `S̄SS`, chacun de probabilité `0,30² × 0,70 = 0,063`. La probabilité cherchée est donc `3 × 0,063 = 0,189`.

## Repère historique — Bernoulli étudie les expériences répétées

!!! historique ""

    Jacques Bernoulli, *Ars conjectandi*, 1713
    {: .frise data-annee="1713" }

    L’Ars conjectandi de Jacques Bernoulli paraît en 1713, huit ans après sa mort. Cet ouvrage rassemble des recherches sur les jeux de hasard, le dénombrement et les probabilités, notamment dans les expériences répétées. La répétition devient un objet d’étude : on ne s’intéresse plus seulement à une issue isolée, mais aux suites de résultats possibles. L’expression « épreuve de Bernoulli » et l’arbre du cours appartiennent à notre présentation actuelle.

    Dans une illustration moderne fictive, trois clients acceptent ou refusent une offre. On suppose leurs décisions indépendantes, avec la même probabilité d’acceptation `0,30`. La probabilité de trois refus est alors `0,70 × 0,70 × 0,70 = 0,343`. L’événement contraire donne une probabilité d’au moins une acceptation égale à `1-0,343 = 0,657`. Trois refus successifs ne rendent pas une acceptation suivante plus probable si les hypothèses restent les mêmes. En pratique, ces hypothèses doivent être discutées : des clients influencés par une recommandation commune pourraient avoir des décisions liées. Le nom du modèle ne garantit donc pas son adéquation à la situation ; l’arbre traduit les hypothèses que l’on a choisies.

    Source : [MacTutor, université de St Andrews, Jacques Bernoulli et l’Ars conjectandi](https://mathshistory.st-andrews.ac.uk/Biographies/Bernoulli_Jacob/).
