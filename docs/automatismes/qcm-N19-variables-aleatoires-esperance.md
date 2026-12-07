---
title: "Automatismes Première STMG – Variables aléatoires, espérance et simulation : entraînement interactif corrigé"
description: "Entraînement en ligne aux automatismes de Première STMG (variables aléatoires, espérance et simulation) : chronomètre, score immédiat et correction détaillée, sans calculatrice."
---

# Entraînement interactif — Variables aléatoires, espérance et simulation

Entraînement **sans calculatrice**. Rien n'est enregistré ni envoyé : tout se passe dans le navigateur.

[← Énoncés et corrigés à lire](automatismes-N19-variables-aleatoires-esperance.md)

<div class="auto-qcm" data-banque="banque-automatismes"></div>

<script type="application/json" id="banque-automatismes">
{
 "notion": "N19",
 "cle": "N19",
 "titre": "Variables aléatoires, espérance et simulation",
 "niveau": "Première STMG",
 "series": [
  {
   "lettre": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "duree": "6 min",
   "consigne": "Notions des chapitres précédents. Écrire seulement le résultat demandé. Calculatrice interdite.",
   "qcm": false,
   "figure": "<div class=\"auto-figure\"><img src=\"../figures/N19-variables-aleatoires-esperance-cc80fe116a.svg\" alt=\"Figure de la série A\" width=\"373\"><\/div>"
  },
  {
   "lettre": "B",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "duree": "6 min",
   "consigne": "Reconnaître une loi de Bernoulli et lire son paramètre.",
   "qcm": false,
   "figure": ""
  },
  {
   "lettre": "C",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "duree": "7 min",
   "consigne": "Lire une simulation et interpréter une fréquence observée.",
   "qcm": false,
   "figure": ""
  },
  {
   "lettre": "D",
   "theme": "Réponses courtes — type épreuve",
   "duree": "6 min",
   "consigne": "Donner le résultat, sans justification.",
   "qcm": false,
   "figure": ""
  }
 ],
 "questions": [
  {
   "id": "N19-A1",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(P(A)=0{,}3\\)<\/span>, <span class=\"arithmatex\">\\(P_A(B)=0{,}6\\)<\/span> et <span class=\"arithmatex\">\\(P_{\\overline A}(B)=0{,}2\\)<\/span>. Calculer <span class=\"arithmatex\">\\(P(B)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{0{,}32}\\)<\/span> (N18 : arbre)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(0{,}18+0{,}14\\)<\/span>. Q2 : <span class=\"arithmatex\">\\(\\frac{36+16}{5}\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x=8\\)<\/span>. Q6 : <span class=\"arithmatex\">\\(1{,}5\\times0{,}5=0{,}75\\)<\/span>."
  },
  {
   "id": "N19-A2",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Notes <span class=\"arithmatex\">\\(12\\)<\/span> (coefficient <span class=\"arithmatex\">\\(3\\)<\/span>) et <span class=\"arithmatex\">\\(8\\)<\/span> (coefficient <span class=\"arithmatex\">\\(2\\)<\/span>) : moyenne pondérée ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{10{,}4}\\)<\/span> (moyenne pondérée)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(0{,}18+0{,}14\\)<\/span>. Q2 : <span class=\"arithmatex\">\\(\\frac{36+16}{5}\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x=8\\)<\/span>. Q6 : <span class=\"arithmatex\">\\(1{,}5\\times0{,}5=0{,}75\\)<\/span>."
  },
  {
   "id": "N19-A3",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Résoudre <span class=\"arithmatex\">\\(3x-7=5x+1\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{x=-4}\\)<\/span> (N03 : équation du 1er degré)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(0{,}18+0{,}14\\)<\/span>. Q2 : <span class=\"arithmatex\">\\(\\frac{36+16}{5}\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x=8\\)<\/span>. Q6 : <span class=\"arithmatex\">\\(1{,}5\\times0{,}5=0{,}75\\)<\/span>."
  },
  {
   "id": "N19-A4",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Figure 1 : donner l'image de <span class=\"arithmatex\">\\(1\\)<\/span> et les antécédents de <span class=\"arithmatex\">\\(4\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "image de <span class=\"arithmatex\">\\(1\\)<\/span> : <span class=\"arithmatex\">\\(\\boxed{4}\\)<\/span> ; antécédents de <span class=\"arithmatex\">\\(4\\)<\/span> : <span class=\"arithmatex\">\\(\\boxed{1}\\)<\/span> et <span class=\"arithmatex\">\\(\\boxed{5}\\)<\/span> (N04 : lecture)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(0{,}18+0{,}14\\)<\/span>. Q2 : <span class=\"arithmatex\">\\(\\frac{36+16}{5}\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x=8\\)<\/span>. Q6 : <span class=\"arithmatex\">\\(1{,}5\\times0{,}5=0{,}75\\)<\/span>."
  },
  {
   "id": "N19-A5",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Tableau : un client abonné est choisi ; probabilité qu'il soit satisfait ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{\\tfrac34}\\)<\/span> (probabilités)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(0{,}18+0{,}14\\)<\/span>. Q2 : <span class=\"arithmatex\">\\(\\frac{36+16}{5}\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x=8\\)<\/span>. Q6 : <span class=\"arithmatex\">\\(1{,}5\\times0{,}5=0{,}75\\)<\/span>."
  },
  {
   "id": "N19-A6",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Hausse de <span class=\"arithmatex\">\\(50\\,\\%\\)<\/span> puis baisse de <span class=\"arithmatex\">\\(50\\,\\%\\)<\/span> : taux global ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{-25\\,\\%}\\)<\/span> (évolutions successives)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(0{,}18+0{,}14\\)<\/span>. Q2 : <span class=\"arithmatex\">\\(\\frac{36+16}{5}\\)<\/span>. Q3 : <span class=\"arithmatex\">\\(-2x=8\\)<\/span>. Q6 : <span class=\"arithmatex\">\\(1{,}5\\times0{,}5=0{,}75\\)<\/span>."
  },
  {
   "id": "N19-B1",
   "serie": "B",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Un client achète ou n'achète pas un produit. Peut-on modéliser par une Bernoulli ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Oui : deux issues possibles, donc <strong class=\"auto-resultat\">modèle de Bernoulli possible<\/strong>.",
   "methode": "Une Bernoulli se lit avec <span class=\"arithmatex\">\\(X=1\\)<\/span> ou <span class=\"arithmatex\">\\(X=0\\)<\/span>. Sur <span class=\"arithmatex\">\\(n\\)<\/span> essais, le nombre moyen de succès vaut <span class=\"arithmatex\">\\(np\\)<\/span>."
  },
  {
   "id": "N19-B2",
   "serie": "B",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Si <span class=\"arithmatex\">\\(p=0{,}7\\)<\/span>, donner <span class=\"arithmatex\">\\(P(X=1)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(P(X=1)=p=\\boxed{0{,}7}\\)<\/span>.",
   "methode": "Une Bernoulli se lit avec <span class=\"arithmatex\">\\(X=1\\)<\/span> ou <span class=\"arithmatex\">\\(X=0\\)<\/span>. Sur <span class=\"arithmatex\">\\(n\\)<\/span> essais, le nombre moyen de succès vaut <span class=\"arithmatex\">\\(np\\)<\/span>."
  },
  {
   "id": "N19-B3",
   "serie": "B",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Si <span class=\"arithmatex\">\\(p=0{,}7\\)<\/span>, donner <span class=\"arithmatex\">\\(P(X=0)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(P(X=0)=1-p=\\boxed{0{,}3}\\)<\/span>.",
   "methode": "Une Bernoulli se lit avec <span class=\"arithmatex\">\\(X=1\\)<\/span> ou <span class=\"arithmatex\">\\(X=0\\)<\/span>. Sur <span class=\"arithmatex\">\\(n\\)<\/span> essais, le nombre moyen de succès vaut <span class=\"arithmatex\">\\(np\\)<\/span>."
  },
  {
   "id": "N19-B4",
   "serie": "B",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Pour une Bernoulli de paramètre <span class=\"arithmatex\">\\(p\\)<\/span>, donner <span class=\"arithmatex\">\\(E(X)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(E(X)=\\boxed{p}\\)<\/span>.",
   "methode": "Une Bernoulli se lit avec <span class=\"arithmatex\">\\(X=1\\)<\/span> ou <span class=\"arithmatex\">\\(X=0\\)<\/span>. Sur <span class=\"arithmatex\">\\(n\\)<\/span> essais, le nombre moyen de succès vaut <span class=\"arithmatex\">\\(np\\)<\/span>."
  },
  {
   "id": "N19-B5",
   "serie": "B",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Dans <span class=\"arithmatex\">\\(X=1\\)<\/span> si succès, <span class=\"arithmatex\">\\(X=0\\)<\/span> sinon, que représente <span class=\"arithmatex\">\\(1-X\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(1-X\\)<\/span> vaut <span class=\"arithmatex\">\\(1\\)<\/span> en cas d'échec : il code <strong class=\"auto-resultat\">l'échec<\/strong>.",
   "methode": "Une Bernoulli se lit avec <span class=\"arithmatex\">\\(X=1\\)<\/span> ou <span class=\"arithmatex\">\\(X=0\\)<\/span>. Sur <span class=\"arithmatex\">\\(n\\)<\/span> essais, le nombre moyen de succès vaut <span class=\"arithmatex\">\\(np\\)<\/span>."
  },
  {
   "id": "N19-B6",
   "serie": "B",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Sur <span class=\"arithmatex\">\\(100\\)<\/span> essais avec <span class=\"arithmatex\">\\(p=0{,}7\\)<\/span>, combien de succès attend-on en moyenne ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(100\\times0{,}7=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{70}\\)<\/span> succès en moyenne.",
   "methode": "Une Bernoulli se lit avec <span class=\"arithmatex\">\\(X=1\\)<\/span> ou <span class=\"arithmatex\">\\(X=0\\)<\/span>. Sur <span class=\"arithmatex\">\\(n\\)<\/span> essais, le nombre moyen de succès vaut <span class=\"arithmatex\">\\(np\\)<\/span>."
  },
  {
   "id": "N19-C1",
   "serie": "C",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Une simulation de <span class=\"arithmatex\">\\(200\\)<\/span> clients donne <span class=\"arithmatex\">\\(118\\)<\/span> achats. Calculer la fréquence observée.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\dfrac{118}{200}=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{0{,}59}\\)<\/span>.",
   "methode": "La fréquence observée varie d'une simulation à l'autre. L'espérance décrit un comportement moyen."
  },
  {
   "id": "N19-C2",
   "serie": "C",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Comparer cette fréquence à <span class=\"arithmatex\">\\(p=0{,}6\\)<\/span>.",
   "contexte": [
    "<strong>Q1.<\/strong> Une simulation de <span class=\"arithmatex\">\\(200\\)<\/span> clients donne <span class=\"arithmatex\">\\(118\\)<\/span> achats. Calculer la fréquence observée."
   ],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(0{,}59\\)<\/span> est proche de <span class=\"arithmatex\">\\(0{,}6\\)<\/span> : écart <span class=\"arithmatex\">\\(\\boxed{0{,}01}\\)<\/span>.",
   "methode": "La fréquence observée varie d'une simulation à l'autre. L'espérance décrit un comportement moyen."
  },
  {
   "id": "N19-C3",
   "serie": "C",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "La fréquence <span class=\"arithmatex\">\\(0{,}59\\)<\/span> appartient-elle à l'intervalle <span class=\"arithmatex\">\\([0{,}55;0{,}65]\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Oui, <span class=\"arithmatex\">\\(0{,}55\\leqslant0{,}59\\leqslant0{,}65\\)<\/span> : <strong class=\"auto-resultat\">oui<\/strong>.",
   "methode": "La fréquence observée varie d'une simulation à l'autre. L'espérance décrit un comportement moyen."
  },
  {
   "id": "N19-C4",
   "serie": "C",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Dans un programme, que signifie l'instruction : <span class=\"arithmatex\">\\(\\texttt{alea()&lt;0.6}\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "L'instruction teste si le tirage aléatoire est inférieur à <span class=\"arithmatex\">\\(0{,}6\\)<\/span> : succès avec probabilité <span class=\"arithmatex\">\\(\\boxed{0{,}6}\\)<\/span>.",
   "methode": "La fréquence observée varie d'une simulation à l'autre. L'espérance décrit un comportement moyen."
  },
  {
   "id": "N19-C5",
   "serie": "C",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Un succès rapporte <span class=\"arithmatex\">\\(4\\)<\/span> euros et un échec coûte <span class=\"arithmatex\">\\(1\\)<\/span> euro. Avec <span class=\"arithmatex\">\\(p=0{,}6\\)<\/span>, calculer le gain moyen.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(4\\times0{,}6+(-1)\\times0{,}4=\\)<\/span><wbr><span class=\"arithmatex\">\\(2{,}4-0{,}4=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{2}\\)<\/span> euros.",
   "methode": "La fréquence observée varie d'une simulation à l'autre. L'espérance décrit un comportement moyen."
  },
  {
   "id": "N19-C6",
   "serie": "C",
   "theme": "N19 - Variables aléatoires, espérance et simulation",
   "type": "flash",
   "enonce": "Dire pourquoi deux simulations de même taille ne donnent pas toujours la même fréquence.",
   "contexte": [
    "<strong>Q1.<\/strong> Une simulation de <span class=\"arithmatex\">\\(200\\)<\/span> clients donne <span class=\"arithmatex\">\\(118\\)<\/span> achats. Calculer la fréquence observée.",
    "<strong>Q2.<\/strong> Comparer cette fréquence à <span class=\"arithmatex\">\\(p=0{,}6\\)<\/span>.",
    "<strong>Q3.<\/strong> La fréquence <span class=\"arithmatex\">\\(0{,}59\\)<\/span> appartient-elle à l'intervalle <span class=\"arithmatex\">\\([0{,}55;0{,}65]\\)<\/span> ?",
    "<strong>Q4.<\/strong> Dans un programme, que signifie l'instruction : <span class=\"arithmatex\">\\(\\texttt{alea()&lt;0.6}\\)<\/span> ?",
    "<strong>Q5.<\/strong> Un succès rapporte <span class=\"arithmatex\">\\(4\\)<\/span> euros et un échec coûte <span class=\"arithmatex\">\\(1\\)<\/span> euro. Avec <span class=\"arithmatex\">\\(p=0{,}6\\)<\/span>, calculer le gain moyen."
   ],
   "choix": [],
   "bonne": null,
   "corrige": "À cause de la <strong class=\"auto-resultat\">fluctuation d'échantillonnage<\/strong>.",
   "methode": "La fréquence observée varie d'une simulation à l'autre. L'espérance décrit un comportement moyen."
  },
  {
   "id": "N19-D1",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(X\\)<\/span> ne prend que <span class=\"arithmatex\">\\(1,2,3\\)<\/span>, avec <span class=\"arithmatex\">\\(P(X=1)=0{,}25\\)<\/span> et <span class=\"arithmatex\">\\(P(X=2)=0{,}45\\)<\/span>. Calculer <span class=\"arithmatex\">\\(P(X=3)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{0{,}30}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N19-D2",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(X\\)<\/span> suit une loi de Bernoulli de paramètre <span class=\"arithmatex\">\\(0{,}4\\)<\/span>. Calculer <span class=\"arithmatex\">\\(E(X)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{E(X)=0{,}4}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N19-D3",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(X\\)<\/span> vaut <span class=\"arithmatex\">\\(0;5;10\\)<\/span> avec probabilités <span class=\"arithmatex\">\\(0{,}2;0{,}6;0{,}2\\)<\/span>. Calculer <span class=\"arithmatex\">\\(E(X)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{E(X)=5}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N19-D4",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "On observe <span class=\"arithmatex\">\\(31\\)<\/span> succès en <span class=\"arithmatex\">\\(50\\)<\/span> essais. Calculer la fréquence des succès.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{0{,}62}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N19-D5",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Termes <span class=\"arithmatex\">\\(7\\,;10\\,;13\\,;16\\)<\/span> : donner le modèle et la raison.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "arithmétique, raison <span class=\"arithmatex\">\\(\\boxed{3}\\)<\/span> (retour N09)",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N19-D6",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(f'(x)&gt;0\\)<\/span> sur <span class=\"arithmatex\">\\(]-\\infty;2[\\)<\/span> et <span class=\"arithmatex\">\\(f'(x)&lt;0\\)<\/span> sur <span class=\"arithmatex\">\\(]2;+\\infty[\\)<\/span>. Quel extremum <span class=\"arithmatex\">\\(f\\)<\/span> admet-elle en <span class=\"arithmatex\">\\(2\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{\\text{un maximum}}\\)<\/span> (retour N13)",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  }
 ]
}
</script>

<noscript>L'entraînement interactif nécessite JavaScript. Les énoncés et corrigés sont aussi disponibles <a href="../automatismes-N19-variables-aleatoires-esperance/">en lecture</a>.</noscript>
