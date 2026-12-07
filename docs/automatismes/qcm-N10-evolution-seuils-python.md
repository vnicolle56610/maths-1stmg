---
title: "Automatismes Première STMG – Modèles d’évolution, seuils, tableur et Python : entraînement interactif corrigé"
description: "Entraînement en ligne aux automatismes de Première STMG (modèles d’évolution, seuils, tableur et Python) : chronomètre, score immédiat et correction détaillée, sans calculatrice."
---

# Entraînement interactif — Modèles d’évolution, seuils, tableur et Python

Entraînement **sans calculatrice**. Rien n'est enregistré ni envoyé : tout se passe dans le navigateur.

[← Énoncés et corrigés à lire](automatismes-N10-evolution-seuils-python.md)

<div class="auto-qcm" data-banque="banque-automatismes"></div>

<script type="application/json" id="banque-automatismes">
{
 "notion": "N10",
 "cle": "N10",
 "titre": "Modèles d’évolution, seuils, tableur et Python",
 "niveau": "Première STMG",
 "series": [
  {
   "lettre": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "duree": "6 min",
   "consigne": "Notions des chapitres précédents. Écrire seulement le résultat demandé. Calculatrice interdite.",
   "qcm": false,
   "figure": "<div class=\"auto-figure\"><img src=\"../figures/N10-evolution-seuils-python-c5b7477299.svg\" alt=\"Figure de la série A\" width=\"373\"><\/div><div class=\"auto-figure\"><img src=\"../figures/N10-evolution-seuils-python-fcc3910940.svg\" alt=\"Figure de la série A\" width=\"331\"><\/div>"
  },
  {
   "lettre": "B",
   "theme": "Rang seuil",
   "duree": "6 min",
   "consigne": "Déterminer à partir de quel rang un seuil est dépassé.",
   "qcm": false,
   "figure": ""
  },
  {
   "lettre": "C",
   "theme": "Tableur et algorithme",
   "duree": "7 min",
   "consigne": "Lire une formule de tableur ou un petit algorithme.",
   "qcm": false,
   "figure": ""
  },
  {
   "lettre": "D",
   "theme": "Réponses courtes — type épreuve",
   "duree": "7 min",
   "consigne": "Donner le résultat, sans justification.",
   "qcm": false,
   "figure": ""
  }
 ],
 "questions": [
  {
   "id": "N10-A1",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\((u(n))\\)<\/span> est géométrique de raison <span class=\"arithmatex\">\\(2\\)<\/span> et <span class=\"arithmatex\">\\(u(0)=3\\)<\/span>. Calculer <span class=\"arithmatex\">\\(u(4)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{48}\\)<\/span> (N09 : suite géométrique)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(3\\times2^4\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x&lt;-6\\)<\/span>, on divise par <span class=\"arithmatex\">\\(-2\\)<\/span>. Q5 : <span class=\"arithmatex\">\\(3+6+8+3\\)<\/span>."
  },
  {
   "id": "N10-A2",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Une hausse de <span class=\"arithmatex\">\\(5\\,\\%\\)<\/span> correspond à quel coefficient multiplicateur ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{1{,}05}\\)<\/span> (N02 : taux)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(3\\times2^4\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x&lt;-6\\)<\/span>, on divise par <span class=\"arithmatex\">\\(-2\\)<\/span>. Q5 : <span class=\"arithmatex\">\\(3+6+8+3\\)<\/span>."
  },
  {
   "id": "N10-A3",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Résoudre <span class=\"arithmatex\">\\(-2x+6&lt;0\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{x&gt;3}\\)<\/span> (N03 : signe de <span class=\"arithmatex\">\\(ax+b\\)<\/span>)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(3\\times2^4\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x&lt;-6\\)<\/span>, on divise par <span class=\"arithmatex\">\\(-2\\)<\/span>. Q5 : <span class=\"arithmatex\">\\(3+6+8+3\\)<\/span>."
  },
  {
   "id": "N10-A4",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Figure 1 : résoudre graphiquement <span class=\"arithmatex\">\\(f(x)=1\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{S=\\{0\\,;3\\}}\\)<\/span> (N04 : lecture graphique)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(3\\times2^4\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x&lt;-6\\)<\/span>, on divise par <span class=\"arithmatex\">\\(-2\\)<\/span>. Q5 : <span class=\"arithmatex\">\\(3+6+8+3\\)<\/span>."
  },
  {
   "id": "N10-A5",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Diagramme : donner l'effectif total.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{20}\\)<\/span> (diagramme en barres)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(3\\times2^4\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x&lt;-6\\)<\/span>, on divise par <span class=\"arithmatex\">\\(-2\\)<\/span>. Q5 : <span class=\"arithmatex\">\\(3+6+8+3\\)<\/span>."
  },
  {
   "id": "N10-A6",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "La probabilité qu'un client soit satisfait est <span class=\"arithmatex\">\\(0{,}82\\)<\/span>. Donner la probabilité de l'événement contraire.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{0{,}18}\\)<\/span> (événement contraire)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(3\\times2^4\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x&lt;-6\\)<\/span>, on divise par <span class=\"arithmatex\">\\(-2\\)<\/span>. Q5 : <span class=\"arithmatex\">\\(3+6+8+3\\)<\/span>."
  },
  {
   "id": "N10-B1",
   "serie": "B",
   "theme": "Rang seuil",
   "type": "flash",
   "enonce": "Suite <span class=\"arithmatex\">\\(u(n)=50+10n\\)<\/span>. À partir de quel rang <span class=\"arithmatex\">\\(u(n)\\geqslant 100\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(50+10n\\geqslant100\\)<\/span> : premier rang <span class=\"arithmatex\">\\(\\boxed{5}\\)<\/span>.",
   "methode": "Un rang seuil se vérifie toujours en testant le rang trouvé et le précédent."
  },
  {
   "id": "N10-B2",
   "serie": "B",
   "theme": "Rang seuil",
   "type": "flash",
   "enonce": "Suite <span class=\"arithmatex\">\\(u(n)=20+5n\\)<\/span>. À partir de quel rang <span class=\"arithmatex\">\\(u(n)&gt;50\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(20+5n&gt;50\\)<\/span> : <span class=\"arithmatex\">\\(n&gt;6\\)<\/span>, premier rang <span class=\"arithmatex\">\\(\\boxed{7}\\)<\/span>.",
   "methode": "Un rang seuil se vérifie toujours en testant le rang trouvé et le précédent."
  },
  {
   "id": "N10-B3",
   "serie": "B",
   "theme": "Rang seuil",
   "type": "flash",
   "enonce": "Valeurs : <span class=\"arithmatex\">\\(80;96;115{,}2;138{,}24\\)<\/span>. Quel est le premier terme supérieur à <span class=\"arithmatex\">\\(100\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Premier terme supérieur à <span class=\"arithmatex\">\\(100\\)<\/span> : <span class=\"arithmatex\">\\(\\boxed{115{,}2}\\)<\/span>, rang <span class=\"arithmatex\">\\(2\\)<\/span>.",
   "methode": "Un rang seuil se vérifie toujours en testant le rang trouvé et le précédent."
  },
  {
   "id": "N10-B4",
   "serie": "B",
   "theme": "Rang seuil",
   "type": "flash",
   "enonce": "Une clientèle vaut <span class=\"arithmatex\">\\(300\\)<\/span> puis augmente de <span class=\"arithmatex\">\\(50\\)<\/span> par mois. Quand dépasse-t-elle <span class=\"arithmatex\">\\(500\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(300+50n&gt;500\\)<\/span> : premier mois <span class=\"arithmatex\">\\(\\boxed{5}\\)<\/span>.",
   "methode": "Un rang seuil se vérifie toujours en testant le rang trouvé et le précédent."
  },
  {
   "id": "N10-B5",
   "serie": "B",
   "theme": "Rang seuil",
   "type": "flash",
   "enonce": "Si <span class=\"arithmatex\">\\(u(0)=40\\)<\/span> et <span class=\"arithmatex\">\\(u(n+1)=u(n)+7\\)<\/span>, calculer le premier rang tel que <span class=\"arithmatex\">\\(u(n)\\geqslant61\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(40;47;54;61\\)<\/span> : premier rang <span class=\"arithmatex\">\\(\\boxed{3}\\)<\/span>.",
   "methode": "Un rang seuil se vérifie toujours en testant le rang trouvé et le précédent."
  },
  {
   "id": "N10-B6",
   "serie": "B",
   "theme": "Rang seuil",
   "type": "flash",
   "enonce": "Compléter : chercher un seuil, c'est chercher le premier rang pour lequel une condition devient <span class=\"arithmatex\">\\(\\ldots\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{\\text{vraie}}\\)<\/span>.",
   "methode": "Un rang seuil se vérifie toujours en testant le rang trouvé et le précédent."
  },
  {
   "id": "N10-C1",
   "serie": "C",
   "theme": "Tableur et algorithme",
   "type": "flash",
   "enonce": "En B2, on a <span class=\"arithmatex\">\\(120\\)<\/span>. En B3 : <code>=B2+8<\/code>. Quelle valeur en B3 ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{128}\\)<\/span>.",
   "methode": "La boucle « tant que » continue tant que la condition est vraie."
  },
  {
   "id": "N10-C2",
   "serie": "C",
   "theme": "Tableur et algorithme",
   "type": "flash",
   "enonce": "En B2, on a <span class=\"arithmatex\">\\(200\\)<\/span>. En B3 : <code>=B2*1,04<\/code>. Quelle valeur en B3 ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{208}\\)<\/span>.",
   "methode": "La boucle « tant que » continue tant que la condition est vraie."
  },
  {
   "id": "N10-C3",
   "serie": "C",
   "theme": "Tableur et algorithme",
   "type": "flash",
   "enonce": "Si on recopie <code>=B2+8<\/code> vers le bas, quel type de suite obtient-on ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{\\text{arithmétique}}\\)<\/span>.",
   "methode": "La boucle « tant que » continue tant que la condition est vraie."
  },
  {
   "id": "N10-C4",
   "serie": "C",
   "theme": "Tableur et algorithme",
   "type": "flash",
   "enonce": "Si on recopie <code>=B2*0,95<\/code> vers le bas, quel type de suite obtient-on ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{\\text{géométrique}}\\)<\/span>.",
   "methode": "La boucle « tant que » continue tant que la condition est vraie."
  },
  {
   "id": "N10-C5",
   "serie": "C",
   "theme": "Tableur et algorithme",
   "type": "flash",
   "enonce": "Algorithme : <span class=\"arithmatex\">\\(n=0\\)<\/span>, <span class=\"arithmatex\">\\(u=100\\)<\/span>. Tant que <span class=\"arithmatex\">\\(u&lt;140\\)<\/span> : <span class=\"arithmatex\">\\(u=u+10\\)<\/span>, <span class=\"arithmatex\">\\(n=n+1\\)<\/span>. Valeur finale de <span class=\"arithmatex\">\\(n\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(100;110;120;130;140\\)<\/span> : <span class=\"arithmatex\">\\(\\boxed{n=4}\\)<\/span>.",
   "methode": "La boucle « tant que » continue tant que la condition est vraie."
  },
  {
   "id": "N10-C6",
   "serie": "C",
   "theme": "Tableur et algorithme",
   "type": "flash",
   "enonce": "Dans un programme, pourquoi initialise-t-on <span class=\"arithmatex\">\\(n=0\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Pour partir du <span class=\"arithmatex\">\\(\\boxed{\\text{rang initial}}\\)<\/span>.",
   "methode": "La boucle « tant que » continue tant que la condition est vraie."
  },
  {
   "id": "N10-D1",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Un capital de <span class=\"arithmatex\">\\(1\\,000\\)<\/span> euros augmente de <span class=\"arithmatex\">\\(3\\,\\%\\)<\/span>. Donner sa nouvelle valeur.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{1\\,030\\text{ euros}}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N10-D2",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(u(n)=250-20n\\)<\/span>, <span class=\"arithmatex\">\\(n\\in\\mathbb N\\)<\/span>. Donner le premier rang tel que <span class=\"arithmatex\">\\(u(n)\\leq150\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{n=5}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N10-D3",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "À quelle évolution en pourcentage correspond la formule <code>=B2*1,07<\/code> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Une hausse de <span class=\"arithmatex\">\\(7\\,\\%\\)<\/span>.",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N10-D4",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Calculer <span class=\"arithmatex\">\\(10+15+20+25\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{70}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N10-D5",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Donner les racines de <span class=\"arithmatex\">\\(3(x-2)(x+4)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{2}\\)<\/span> et <span class=\"arithmatex\">\\(\\boxed{-4}\\)<\/span> (retour N07)",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N10-D6",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(u(n)=3n+2\\)<\/span>. Calculer <span class=\"arithmatex\">\\(u(4)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{14}\\)<\/span> (retour N08)",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  }
 ]
}
</script>

<noscript>L'entraînement interactif nécessite JavaScript. Les énoncés et corrigés sont aussi disponibles <a href="../automatismes-N10-evolution-seuils-python/">en lecture</a>.</noscript>
