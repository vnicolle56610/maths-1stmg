---
title: "Automatismes Première STMG – Épreuves indépendantes de Bernoulli et arbres : entraînement interactif corrigé"
description: "Entraînement en ligne aux automatismes de Première STMG (épreuves indépendantes de Bernoulli et arbres) : chronomètre, score immédiat et correction détaillée, sans calculatrice."
---

# Entraînement interactif — Épreuves indépendantes de Bernoulli et arbres

Entraînement **sans calculatrice**. Rien n'est enregistré ni envoyé : tout se passe dans le navigateur.

[← Énoncés et corrigés à lire](automatismes-N18-bernoulli-arbres.md)

<div class="auto-qcm" data-banque="banque-automatismes"></div>

<script type="application/json" id="banque-automatismes">
{
 "notion": "N18",
 "cle": "N18",
 "titre": "Épreuves indépendantes de Bernoulli et arbres",
 "niveau": "Première STMG",
 "series": [
  {
   "lettre": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "duree": "6 min",
   "consigne": "Notions des chapitres précédents. Écrire seulement le résultat demandé. Calculatrice interdite.",
   "qcm": false,
   "figure": "<div class=\"auto-figure\"><img src=\"../figures/N18-bernoulli-arbres-3f29e35229.svg\" alt=\"Figure de la série A\" width=\"373\"><\/div>"
  },
  {
   "lettre": "B",
   "theme": "Calculer des chemins d'arbre",
   "duree": "6 min",
   "consigne": "Multiplier les probabilités d'un chemin.",
   "qcm": false,
   "figure": ""
  },
  {
   "lettre": "C",
   "theme": "Au moins un succès",
   "duree": "6 min",
   "consigne": "Utiliser le complémentaire quand c'est plus rapide.",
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
   "id": "N18-A1",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(P(A)=0{,}5\\)<\/span> et <span class=\"arithmatex\">\\(P_A(B)=0{,}4\\)<\/span>. Calculer <span class=\"arithmatex\">\\(P(A\\cap B)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{0{,}2}\\)<\/span> (N17 : arbres)",
   "methode": "Q3 : <span class=\"arithmatex\">\\(0{,}85=1-0{,}15\\)<\/span>. Q4 : <span class=\"arithmatex\">\\(u(1)=5\\)<\/span> puis <span class=\"arithmatex\">\\(u(2)=13\\)<\/span>. Q6 : rang de <span class=\"arithmatex\">\\(Q_1\\)<\/span> : <span class=\"arithmatex\">\\(\\lceil7/4\\rceil=2\\)<\/span>."
  },
  {
   "id": "N18-A2",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(P(S)=0{,}7\\)<\/span>. Donner <span class=\"arithmatex\">\\(P(\\overline S)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{0{,}3}\\)<\/span> (événement contraire)",
   "methode": "Q3 : <span class=\"arithmatex\">\\(0{,}85=1-0{,}15\\)<\/span>. Q4 : <span class=\"arithmatex\">\\(u(1)=5\\)<\/span> puis <span class=\"arithmatex\">\\(u(2)=13\\)<\/span>. Q6 : rang de <span class=\"arithmatex\">\\(Q_1\\)<\/span> : <span class=\"arithmatex\">\\(\\lceil7/4\\rceil=2\\)<\/span>."
  },
  {
   "id": "N18-A3",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Un prix est multiplié par <span class=\"arithmatex\">\\(0{,}85\\)<\/span>. Donner le taux d'évolution.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{-15\\,\\%}\\)<\/span> (N02 : coefficient multiplicateur)",
   "methode": "Q3 : <span class=\"arithmatex\">\\(0{,}85=1-0{,}15\\)<\/span>. Q4 : <span class=\"arithmatex\">\\(u(1)=5\\)<\/span> puis <span class=\"arithmatex\">\\(u(2)=13\\)<\/span>. Q6 : rang de <span class=\"arithmatex\">\\(Q_1\\)<\/span> : <span class=\"arithmatex\">\\(\\lceil7/4\\rceil=2\\)<\/span>."
  },
  {
   "id": "N18-A4",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(u(0)=1\\)<\/span> et <span class=\"arithmatex\">\\(u(n+1)=2u(n)+3\\)<\/span>. Calculer <span class=\"arithmatex\">\\(u(2)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{13}\\)<\/span> (N08 : suite récurrente)",
   "methode": "Q3 : <span class=\"arithmatex\">\\(0{,}85=1-0{,}15\\)<\/span>. Q4 : <span class=\"arithmatex\">\\(u(1)=5\\)<\/span> puis <span class=\"arithmatex\">\\(u(2)=13\\)<\/span>. Q6 : rang de <span class=\"arithmatex\">\\(Q_1\\)<\/span> : <span class=\"arithmatex\">\\(\\lceil7/4\\rceil=2\\)<\/span>."
  },
  {
   "id": "N18-A5",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Figure 1 : résoudre graphiquement <span class=\"arithmatex\">\\(f(x)\\leq1\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{[0;3]}\\)<\/span> (lecture graphique)",
   "methode": "Q3 : <span class=\"arithmatex\">\\(0{,}85=1-0{,}15\\)<\/span>. Q4 : <span class=\"arithmatex\">\\(u(1)=5\\)<\/span> puis <span class=\"arithmatex\">\\(u(2)=13\\)<\/span>. Q6 : rang de <span class=\"arithmatex\">\\(Q_1\\)<\/span> : <span class=\"arithmatex\">\\(\\lceil7/4\\rceil=2\\)<\/span>."
  },
  {
   "id": "N18-A6",
   "serie": "A",
   "theme": "Réactivation — notions des chapitres précédents",
   "type": "flash",
   "enonce": "Série ordonnée <span class=\"arithmatex\">\\(3\\,;5\\,;6\\,;8\\,;9\\,;12\\,;14\\)<\/span>. Donner la médiane et les quartiles.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(Me=\\boxed{8}\\)<\/span>, <span class=\"arithmatex\">\\(Q_1=\\boxed{5}\\)<\/span>, <span class=\"arithmatex\">\\(Q_3=\\boxed{12}\\)<\/span> (statistiques)",
   "methode": "Q3 : <span class=\"arithmatex\">\\(0{,}85=1-0{,}15\\)<\/span>. Q4 : <span class=\"arithmatex\">\\(u(1)=5\\)<\/span> puis <span class=\"arithmatex\">\\(u(2)=13\\)<\/span>. Q6 : rang de <span class=\"arithmatex\">\\(Q_1\\)<\/span> : <span class=\"arithmatex\">\\(\\lceil7/4\\rceil=2\\)<\/span>."
  },
  {
   "id": "N18-B1",
   "serie": "B",
   "theme": "Calculer des chemins d'arbre",
   "type": "flash",
   "enonce": "On répète <span class=\"arithmatex\">\\(3\\)<\/span> fois une épreuve avec <span class=\"arithmatex\">\\(p=0{,}3\\)<\/span>. Calculer <span class=\"arithmatex\">\\(P(SSS)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(P(SSS)=\\)<\/span><wbr><span class=\"arithmatex\">\\(0{,}3^3=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{0{,}027}\\)<\/span>.",
   "methode": "Pour « exactement », compter les chemins favorables puis additionner leurs probabilités."
  },
  {
   "id": "N18-B2",
   "serie": "B",
   "theme": "Calculer des chemins d'arbre",
   "type": "flash",
   "enonce": "Calculer <span class=\"arithmatex\">\\(P(SSE)\\)<\/span>.",
   "contexte": [
    "<strong>Q1.<\/strong> On répète <span class=\"arithmatex\">\\(3\\)<\/span> fois une épreuve avec <span class=\"arithmatex\">\\(p=0{,}3\\)<\/span>. Calculer <span class=\"arithmatex\">\\(P(SSS)\\)<\/span>."
   ],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(P(SSE)=\\)<\/span><wbr><span class=\"arithmatex\">\\(0{,}3\\times0{,}3\\times0{,}7=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{0{,}063}\\)<\/span>.",
   "methode": "Pour « exactement », compter les chemins favorables puis additionner leurs probabilités."
  },
  {
   "id": "N18-B3",
   "serie": "B",
   "theme": "Calculer des chemins d'arbre",
   "type": "flash",
   "enonce": "Calculer <span class=\"arithmatex\">\\(P(SES)\\)<\/span>.",
   "contexte": [
    "<strong>Q1.<\/strong> On répète <span class=\"arithmatex\">\\(3\\)<\/span> fois une épreuve avec <span class=\"arithmatex\">\\(p=0{,}3\\)<\/span>. Calculer <span class=\"arithmatex\">\\(P(SSS)\\)<\/span>.",
    "<strong>Q2.<\/strong> Calculer <span class=\"arithmatex\">\\(P(SSE)\\)<\/span>."
   ],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(P(SES)=\\)<\/span><wbr><span class=\"arithmatex\">\\(0{,}3\\times0{,}7\\times0{,}3=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{0{,}063}\\)<\/span>.",
   "methode": "Pour « exactement », compter les chemins favorables puis additionner leurs probabilités."
  },
  {
   "id": "N18-B4",
   "serie": "B",
   "theme": "Calculer des chemins d'arbre",
   "type": "flash",
   "enonce": "Comparer <span class=\"arithmatex\">\\(P(SSE)\\)<\/span> et <span class=\"arithmatex\">\\(P(SES)\\)<\/span>.",
   "contexte": [
    "<strong>Q1.<\/strong> On répète <span class=\"arithmatex\">\\(3\\)<\/span> fois une épreuve avec <span class=\"arithmatex\">\\(p=0{,}3\\)<\/span>. Calculer <span class=\"arithmatex\">\\(P(SSS)\\)<\/span>.",
    "<strong>Q2.<\/strong> Calculer <span class=\"arithmatex\">\\(P(SSE)\\)<\/span>.",
    "<strong>Q3.<\/strong> Calculer <span class=\"arithmatex\">\\(P(SES)\\)<\/span>."
   ],
   "choix": [],
   "bonne": null,
   "corrige": "Elles sont <strong class=\"auto-resultat\">égales<\/strong>.",
   "methode": "Pour « exactement », compter les chemins favorables puis additionner leurs probabilités."
  },
  {
   "id": "N18-B5",
   "serie": "B",
   "theme": "Calculer des chemins d'arbre",
   "type": "flash",
   "enonce": "Combien de chemins donnent exactement deux succès en <span class=\"arithmatex\">\\(3\\)<\/span> épreuves ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Il y a <span class=\"arithmatex\">\\(\\boxed{3}\\)<\/span> chemins : <span class=\"arithmatex\">\\(SSE, SES, ESS\\)<\/span>.",
   "methode": "Pour « exactement », compter les chemins favorables puis additionner leurs probabilités."
  },
  {
   "id": "N18-B6",
   "serie": "B",
   "theme": "Calculer des chemins d'arbre",
   "type": "flash",
   "enonce": "En déduire la probabilité d'obtenir exactement deux succès.",
   "contexte": [
    "<strong>Q1.<\/strong> On répète <span class=\"arithmatex\">\\(3\\)<\/span> fois une épreuve avec <span class=\"arithmatex\">\\(p=0{,}3\\)<\/span>. Calculer <span class=\"arithmatex\">\\(P(SSS)\\)<\/span>.",
    "<strong>Q2.<\/strong> Calculer <span class=\"arithmatex\">\\(P(SSE)\\)<\/span>.",
    "<strong>Q3.<\/strong> Calculer <span class=\"arithmatex\">\\(P(SES)\\)<\/span>.",
    "<strong>Q4.<\/strong> Comparer <span class=\"arithmatex\">\\(P(SSE)\\)<\/span> et <span class=\"arithmatex\">\\(P(SES)\\)<\/span>.",
    "<strong>Q5.<\/strong> Combien de chemins donnent exactement deux succès en <span class=\"arithmatex\">\\(3\\)<\/span> épreuves ?"
   ],
   "choix": [],
   "bonne": null,
   "corrige": "Donc <span class=\"arithmatex\">\\(P=\\)<\/span><wbr><span class=\"arithmatex\">\\(3\\times0{,}063=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{0{,}189}\\)<\/span>.",
   "methode": "Pour « exactement », compter les chemins favorables puis additionner leurs probabilités."
  },
  {
   "id": "N18-C1",
   "serie": "C",
   "theme": "Au moins un succès",
   "type": "flash",
   "enonce": "Pour <span class=\"arithmatex\">\\(2\\)<\/span> épreuves indépendantes avec <span class=\"arithmatex\">\\(p=0{,}4\\)<\/span>, quelle est la probabilité d'aucun succès ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Aucun succès : <span class=\"arithmatex\">\\(0{,}6^2=\\boxed{0{,}36}\\)<\/span>.",
   "methode": "Pour « au moins un », calculer souvent <span class=\"arithmatex\">\\(1-P(\\text{aucun})\\)<\/span>."
  },
  {
   "id": "N18-C2",
   "serie": "C",
   "theme": "Au moins un succès",
   "type": "flash",
   "enonce": "En déduire la probabilité d'au moins un succès.",
   "contexte": [
    "<strong>Q1.<\/strong> Pour <span class=\"arithmatex\">\\(2\\)<\/span> épreuves indépendantes avec <span class=\"arithmatex\">\\(p=0{,}4\\)<\/span>, quelle est la probabilité d'aucun succès ?"
   ],
   "choix": [],
   "bonne": null,
   "corrige": "Au moins un succès : <span class=\"arithmatex\">\\(1-0{,}36=\\boxed{0{,}64}\\)<\/span>.",
   "methode": "Pour « au moins un », calculer souvent <span class=\"arithmatex\">\\(1-P(\\text{aucun})\\)<\/span>."
  },
  {
   "id": "N18-C3",
   "serie": "C",
   "theme": "Au moins un succès",
   "type": "flash",
   "enonce": "Pour <span class=\"arithmatex\">\\(3\\)<\/span> épreuves avec <span class=\"arithmatex\">\\(p=0{,}5\\)<\/span>, calculer la probabilité d'aucun succès.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Aucun succès : <span class=\"arithmatex\">\\(0{,}5^3=\\boxed{0{,}125}\\)<\/span>.",
   "methode": "Pour « au moins un », calculer souvent <span class=\"arithmatex\">\\(1-P(\\text{aucun})\\)<\/span>."
  },
  {
   "id": "N18-C4",
   "serie": "C",
   "theme": "Au moins un succès",
   "type": "flash",
   "enonce": "En déduire la probabilité d'au moins un succès.",
   "contexte": [
    "<strong>Q1.<\/strong> Pour <span class=\"arithmatex\">\\(2\\)<\/span> épreuves indépendantes avec <span class=\"arithmatex\">\\(p=0{,}4\\)<\/span>, quelle est la probabilité d'aucun succès ?",
    "<strong>Q2.<\/strong> En déduire la probabilité d'au moins un succès.",
    "<strong>Q3.<\/strong> Pour <span class=\"arithmatex\">\\(3\\)<\/span> épreuves avec <span class=\"arithmatex\">\\(p=0{,}5\\)<\/span>, calculer la probabilité d'aucun succès."
   ],
   "choix": [],
   "bonne": null,
   "corrige": "Au moins un succès : <span class=\"arithmatex\">\\(1-0{,}125=\\)<\/span><wbr><span class=\"arithmatex\">\\(\\boxed{0{,}875}\\)<\/span>.",
   "methode": "Pour « au moins un », calculer souvent <span class=\"arithmatex\">\\(1-P(\\text{aucun})\\)<\/span>."
  },
  {
   "id": "N18-C5",
   "serie": "C",
   "theme": "Au moins un succès",
   "type": "flash",
   "enonce": "Pour <span class=\"arithmatex\">\\(4\\)<\/span> épreuves avec <span class=\"arithmatex\">\\(p=0{,}25\\)<\/span>, écrire la probabilité d'aucun succès sous forme de puissance.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Aucun succès : <span class=\"arithmatex\">\\(\\boxed{0{,}75^4}\\)<\/span>.",
   "methode": "Pour « au moins un », calculer souvent <span class=\"arithmatex\">\\(1-P(\\text{aucun})\\)<\/span>."
  },
  {
   "id": "N18-C6",
   "serie": "C",
   "theme": "Au moins un succès",
   "type": "flash",
   "enonce": "Que signifie « au moins un » ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "« Au moins un » signifie <strong class=\"auto-resultat\">un ou plusieurs<\/strong>.",
   "methode": "Pour « au moins un », calculer souvent <span class=\"arithmatex\">\\(1-P(\\text{aucun})\\)<\/span>."
  },
  {
   "id": "N18-D1",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Combien d'issues distingue-t-on dans une épreuve de Bernoulli ?",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{2}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N18-D2",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "La probabilité de succès vaut <span class=\"arithmatex\">\\(0{,}2\\)<\/span>. Donner celle de l'échec.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{0{,}8}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N18-D3",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Deux essais indépendants réussissent chacun avec probabilité <span class=\"arithmatex\">\\(0{,}5\\)<\/span>. Calculer la probabilité de deux succès.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{0{,}25}\\)<\/span>",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N18-D4",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "Donner l'événement contraire de « au moins un succès ».",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "Aucun succès.",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N18-D5",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(f(x)=x^2-4x\\)<\/span>. Calculer <span class=\"arithmatex\">\\(f'(3)\\)<\/span>.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{2}\\)<\/span> (retour N12 : <span class=\"arithmatex\">\\(f'(x)=2x-4\\)<\/span>)",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  },
  {
   "id": "N18-D6",
   "serie": "D",
   "theme": "Réponses courtes — type épreuve",
   "type": "flash",
   "enonce": "<span class=\"arithmatex\">\\(f'(x)=3-x\\)<\/span>. Donner l'intervalle où <span class=\"arithmatex\">\\(f\\)<\/span> est croissante.",
   "contexte": [],
   "choix": [],
   "bonne": null,
   "corrige": "<span class=\"arithmatex\">\\(\\boxed{]-\\infty;3]}\\)<\/span> (retour N13)",
   "methode": "Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis."
  }
 ]
}
</script>

<noscript>L'entraînement interactif nécessite JavaScript. Les énoncés et corrigés sont aussi disponibles <a href="../automatismes-N18-bernoulli-arbres/">en lecture</a>.</noscript>
