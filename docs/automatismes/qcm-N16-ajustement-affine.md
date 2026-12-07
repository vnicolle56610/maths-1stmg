---
title: "Automatismes Première STMG – Ajustement affine, interpolation et extrapolation : entraînement interactif corrigé"
description: "Entraînement en ligne aux automatismes de Première STMG (ajustement affine, interpolation et extrapolation) : chronomètre, score immédiat et correction détaillée, sans calculatrice."
---

# Entraînement interactif — Ajustement affine, interpolation et extrapolation

Entraînement **sans calculatrice**. Rien n'est enregistré ni envoyé : tout se passe dans le navigateur.

[← Énoncés et corrigés à lire](automatismes-N16-ajustement-affine.md)

<div class="auto-qcm" data-banque="banque-automatismes"></div>

<script type="application/json" id="banque-automatismes">
{
 "notion": "N16",
 "cle": "N16",
 "titre": "Ajustement affine, interpolation et extrapolation",
 "niveau": "Première STMG",
 "series": [
  {
   "lettre": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "duree": "6 min",
   "consigne": "Notions des chapitres précédents. Écrire seulement le résultat demandé. Calculatrice interdite.",
   "qcm": false,
   "figure": ""
  },
  {
   "lettre": "B",
   "theme": "Interpolation ou extrapolation",
   "duree": "6 min",
   "consigne": "Décider si une prévision reste dans la zone observée.",
   "qcm": false,
   "figure": ""
  },
  {
   "lettre": "C",
   "theme": "Ajustement par deux points",
   "duree": "6 min",
   "consigne": "Déterminer rapidement une équation de droite.",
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
   "id": "N16-A1",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Nuage : <span class=\"arithmatex\">\\(x\\)<\/span> vaut <span class=\"arithmatex\">\\(1\\,;2\\,;3\\)<\/span> et <span class=\"arithmatex\">\\(y\\)<\/span> vaut <span class=\"arithmatex\">\\(2\\,;4\\,;9\\)<\/span>. Donner le point moyen.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{G(2\\,;5)}\\)<\/span> (N15 : point moyen)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(\\bar x=\\frac{1+2+3}{3}\\)<\/span>, <span class=\"arithmatex\">\\(\\bar y=\\frac{2+4+9}{3}\\)<\/span>. Q3 : les deux conditions à la fois."
  },
  {
   "id": "N16-A2",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Coefficient directeur de <span class=\"arithmatex\">\\((AB)\\)<\/span>, <span class=\"arithmatex\">\\(A(0\\,;2)\\)<\/span> et <span class=\"arithmatex\">\\(B(5\\,;12)\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{2}\\)<\/span> (N05 : coefficient directeur)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(\\bar x=\\frac{1+2+3}{3}\\)<\/span>, <span class=\"arithmatex\">\\(\\bar y=\\frac{2+4+9}{3}\\)<\/span>. Q3 : les deux conditions à la fois."
  },
  {
   "id": "N16-A3",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Donner <span class=\"arithmatex\">\\([1\\,;5]\\cap[3\\,;9]\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{[3;5]}\\)<\/span> (N01 : intersection)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(\\bar x=\\frac{1+2+3}{3}\\)<\/span>, <span class=\"arithmatex\">\\(\\bar y=\\frac{2+4+9}{3}\\)<\/span>. Q3 : les deux conditions à la fois."
  },
  {
   "id": "N16-A4",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(f(x)=3x^2-1\\)<\/span>. Donner le sommet et l'ouverture de la parabole.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{S(0;-1)}\\)<\/span>, vers le haut (N06 : parabole)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(\\bar x=\\frac{1+2+3}{3}\\)<\/span>, <span class=\"arithmatex\">\\(\\bar y=\\frac{2+4+9}{3}\\)<\/span>. Q3 : les deux conditions à la fois."
  },
  {
   "id": "N16-A5",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Calculer la moyenne de <span class=\"arithmatex\">\\(5\\,;7\\,;7\\,;9\\,;12\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{8}\\)<\/span> (statistiques)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(\\bar x=\\frac{1+2+3}{3}\\)<\/span>, <span class=\"arithmatex\">\\(\\bar y=\\frac{2+4+9}{3}\\)<\/span>. Q3 : les deux conditions à la fois."
  },
  {
   "id": "N16-A6",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Une urne contient <span class=\"arithmatex\">\\(4\\)<\/span> boules rouges et <span class=\"arithmatex\">\\(6\\)<\/span> noires. Donner la probabilité de tirer une rouge.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{\\tfrac25}\\)<\/span> (probabilités)",
   "methode": "Q1 : <span class=\"arithmatex\">\\(\\bar x=\\frac{1+2+3}{3}\\)<\/span>, <span class=\"arithmatex\">\\(\\bar y=\\frac{2+4+9}{3}\\)<\/span>. Q3 : les deux conditions à la fois."
  },
  {
   "id": "N16-B1",
   "serie": "B",
   "theme": "Interpolation ou extrapolation",
   "type": "flash",
   "enonce": "Les données observées vont de <span class=\"arithmatex\">\\(x=2019\\)<\/span> à <span class=\"arithmatex\">\\(x=2024\\)<\/span>. Prévoir <span class=\"arithmatex\">\\(x=2022\\)<\/span> : interpolation ou extrapolation ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(2022\\)<\/span> est dans l'intervalle observé : <strong class=\"auto-resultat\">interpolation<\/strong>.",
   "methode": "Toujours situer la valeur demandée par rapport aux valeurs observées."
  },
  {
   "id": "N16-B2",
   "serie": "B",
   "theme": "Interpolation ou extrapolation",
   "type": "flash",
   "enonce": "Mêmes données. Prévoir <span class=\"arithmatex\">\\(x=2027\\)<\/span> : interpolation ou extrapolation ?",
   "contexte": [
    "<strong>Q1.<\/strong> Les données observées vont de <span class=\"arithmatex\">\\(x=2019\\)<\/span> à <span class=\"arithmatex\">\\(x=2024\\)<\/span>. Prévoir <span class=\"arithmatex\">\\(x=2022\\)<\/span> : interpolation ou extrapolation ?"
   ],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(2027\\)<\/span> est hors de l'intervalle : <strong class=\"auto-resultat\">extrapolation<\/strong>.",
   "methode": "Toujours situer la valeur demandée par rapport aux valeurs observées."
  },
  {
   "id": "N16-B3",
   "serie": "B",
   "theme": "Interpolation ou extrapolation",
   "type": "flash",
   "enonce": "Les <span class=\"arithmatex\">\\(x\\)<\/span> observés vont de <span class=\"arithmatex\">\\(0\\)<\/span> à <span class=\"arithmatex\">\\(50\\)<\/span>. Prévoir pour <span class=\"arithmatex\">\\(x=20\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(20\\in[0;50]\\)<\/span> : <strong class=\"auto-resultat\">interpolation<\/strong>.",
   "methode": "Toujours situer la valeur demandée par rapport aux valeurs observées."
  },
  {
   "id": "N16-B4",
   "serie": "B",
   "theme": "Interpolation ou extrapolation",
   "type": "flash",
   "enonce": "Les <span class=\"arithmatex\">\\(x\\)<\/span> observés vont de <span class=\"arithmatex\">\\(0\\)<\/span> à <span class=\"arithmatex\">\\(50\\)<\/span>. Prévoir pour <span class=\"arithmatex\">\\(x=80\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(80\\notin[0;50]\\)<\/span> : <strong class=\"auto-resultat\">extrapolation<\/strong>.",
   "methode": "Toujours situer la valeur demandée par rapport aux valeurs observées."
  },
  {
   "id": "N16-B5",
   "serie": "B",
   "theme": "Interpolation ou extrapolation",
   "type": "flash",
   "enonce": "Quelle prévision est généralement la plus risquée : interpolation ou extrapolation ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "La plus risquée est <strong class=\"auto-resultat\">l'extrapolation<\/strong>.",
   "methode": "Toujours situer la valeur demandée par rapport aux valeurs observées."
  },
  {
   "id": "N16-B6",
   "serie": "B",
   "theme": "Interpolation ou extrapolation",
   "type": "flash",
   "enonce": "Pourquoi une extrapolation très lointaine doit-elle être critiquée ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Le modèle peut ne plus être valable loin des données : <strong class=\"auto-resultat\">prudence<\/strong>.",
   "methode": "Toujours situer la valeur demandée par rapport aux valeurs observées."
  },
  {
   "id": "N16-C1",
   "serie": "C",
   "theme": "Ajustement par deux points",
   "type": "flash",
   "enonce": "Une droite passe par <span class=\"arithmatex\">\\(A(0;12)\\)<\/span> et <span class=\"arithmatex\">\\(B(4;20)\\)<\/span>. Calculer son coefficient directeur.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(a=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\frac{20-12}{4-0}=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\frac{8}{4}=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{2}\\)<\/span>.",
   "methode": "Une droite d'ajustement <span class=\"arithmatex\">\\(y=ax+b\\)<\/span> se lit comme un modèle de tendance."
  },
  {
   "id": "N16-C2",
   "serie": "C",
   "theme": "Ajustement par deux points",
   "type": "flash",
   "enonce": "Avec ces deux points, donner l'équation réduite de la droite.",
   "contexte": [
    "<strong>Q1.<\/strong> Une droite passe par <span class=\"arithmatex\">\\(A(0;12)\\)<\/span> et <span class=\"arithmatex\">\\(B(4;20)\\)<\/span>. Calculer son coefficient directeur."
   ],
   "choix": [],
   "bonne": null,
   "corrige": "Comme <span class=\"arithmatex\">\\(b=12\\)<\/span>, l'équation est <span class=\"arithmatex\">\\(\\boxed{y=2x+12}\\)<\/span>.",
   "methode": "Une droite d'ajustement <span class=\"arithmatex\">\\(y=ax+b\\)<\/span> se lit comme un modèle de tendance."
  },
  {
   "id": "N16-C3",
   "serie": "C",
   "theme": "Ajustement par deux points",
   "type": "flash",
   "enonce": "Utiliser cette droite pour prévoir <span class=\"arithmatex\">\\(y\\)<\/span> lorsque <span class=\"arithmatex\">\\(x=6\\)<\/span>.",
   "contexte": [
    "<strong>Q1.<\/strong> Une droite passe par <span class=\"arithmatex\">\\(A(0;12)\\)<\/span> et <span class=\"arithmatex\">\\(B(4;20)\\)<\/span>. Calculer son coefficient directeur.",
    "<strong>Q2.<\/strong> Avec ces deux points, donner l'équation réduite de la droite."
   ],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(y=2\\times6+12=\\boxed{24}\\)<\/span>.",
   "methode": "Une droite d'ajustement <span class=\"arithmatex\">\\(y=ax+b\\)<\/span> se lit comme un modèle de tendance."
  },
  {
   "id": "N16-C4",
   "serie": "C",
   "theme": "Ajustement par deux points",
   "type": "flash",
   "enonce": "La prévision pour <span class=\"arithmatex\">\\(x=6\\)<\/span> est-elle une extrapolation si les données vont de <span class=\"arithmatex\">\\(0\\)<\/span> à <span class=\"arithmatex\">\\(4\\)<\/span> ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Oui, <span class=\"arithmatex\">\\(6&gt;4\\)<\/span> : <strong class=\"auto-resultat\">extrapolation<\/strong>.",
   "methode": "Une droite d'ajustement <span class=\"arithmatex\">\\(y=ax+b\\)<\/span> se lit comme un modèle de tendance."
  },
  {
   "id": "N16-C5",
   "serie": "C",
   "theme": "Ajustement par deux points",
   "type": "flash",
   "enonce": "Une droite d'ajustement passe-t-elle toujours par tous les points du nuage ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Non, elle passe seulement <strong class=\"auto-resultat\">au plus près<\/strong> du nuage.",
   "methode": "Une droite d'ajustement <span class=\"arithmatex\">\\(y=ax+b\\)<\/span> se lit comme un modèle de tendance."
  },
  {
   "id": "N16-C6",
   "serie": "C",
   "theme": "Ajustement par deux points",
   "type": "flash",
   "enonce": "Une droite d'ajustement doit-elle passer près du point moyen ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Oui, elle doit être cohérente avec <strong class=\"auto-resultat\">le point moyen<\/strong>.",
   "methode": "Une droite d'ajustement <span class=\"arithmatex\">\\(y=ax+b\\)<\/span> se lit comme un modèle de tendance."
  },
  {
   "id": "N16-D1",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Donner le coefficient directeur de la droite <span class=\"arithmatex\">\\(y=3x-4\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{3}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N16-D2",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Pour <span class=\"arithmatex\">\\(y=3x-4\\)<\/span> et <span class=\"arithmatex\">\\(x=5\\)<\/span>, calculer <span class=\"arithmatex\">\\(y\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{y=11}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N16-D3",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Comment nomme-t-on une prévision hors de la plage de données observée ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Une extrapolation.",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N16-D4",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "La droite <span class=\"arithmatex\">\\(y=2x+3\\)<\/span> passe par le point moyen <span class=\"arithmatex\">\\(G(4;\\overline y)\\)<\/span>. Calculer <span class=\"arithmatex\">\\(\\overline y\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{\\overline y=11}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N16-D5",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Donner les racines de <span class=\"arithmatex\">\\(-2(x-1)(x+6)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{1}\\)<\/span> et <span class=\"arithmatex\">\\(\\boxed{-6}\\)<\/span> (retour N07)",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N16-D6",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\((u(n))\\)<\/span> est géométrique de raison <span class=\"arithmatex\">\\(2\\)<\/span> et <span class=\"arithmatex\">\\(u(0)=3\\)<\/span>. Calculer <span class=\"arithmatex\">\\(u(5)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{96}\\)<\/span> (retour N09)",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  }
 ]
}
</script>

<noscript>L'entraînement interactif nécessite JavaScript. Les énoncés et corrigés sont aussi disponibles <a href="../automatismes-N16-ajustement-affine/">en lecture</a>.</noscript>
