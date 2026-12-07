---
title: "Automatismes Première STMG – Modèles d’évolution, seuils, tableur et Python : exercices corrigés et entraînement interactif"
description: "24 questions d'automatismes de Première STMG (modèles d’évolution, seuils, tableur et Python), sans calculatrice, en 4 séries chronométrées, avec corrigés détaillés et entraînement interactif."
---

# Automatismes N10 — Modèles d’évolution, seuils, tableur et Python

24 questions **sans calculatrice**, réparties en 4 séries courtes à faire en quelques minutes. Chercher d'abord seul, puis ouvrir le corrigé.

<div class="auto-actions" markdown>
[⚡ Faire l'entraînement interactif](qcm-N10-evolution-seuils-python.md){ .md-button .md-button--primary }
[📄 Diaporama PDF à projeter](AUTOMATISMES_N10_MODELES_EVOLUTION_SEUILS_TABLEUR_PYTHON.pdf){ .md-button }
[📖 Revoir la notion](../notions/N10-evolution-seuils-python.md){ .md-button }
</div>

## Série A — Réactivation : notions des chapitres précédents

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Notions des chapitres précédents. Écrire seulement le résultat demandé. Calculatrice interdite.
</div>

<div class="auto-figure"><img src="../figures/N10-evolution-seuils-python-c5b7477299.svg" alt="Figure de la série A" width="373"></div>

<div class="auto-figure"><img src="../figures/N10-evolution-seuils-python-fcc3910940.svg" alt="Figure de la série A" width="331"></div>

<ol class="auto-questions">
<li value="1"><span class="arithmatex">\((u(n))\)</span> est géométrique de raison <span class="arithmatex">\(2\)</span> et <span class="arithmatex">\(u(0)=3\)</span>. Calculer <span class="arithmatex">\(u(4)\)</span>.</li>
<li value="2">Une hausse de <span class="arithmatex">\(5\,\%\)</span> correspond à quel coefficient multiplicateur ?</li>
<li value="3">Résoudre <span class="arithmatex">\(-2x+6&lt;0\)</span>.</li>
<li value="4">Figure 1 : résoudre graphiquement <span class="arithmatex">\(f(x)=1\)</span>.</li>
<li value="5">Diagramme : donner l'effectif total.</li>
<li value="6">La probabilité qu'un client soit satisfait est <span class="arithmatex">\(0{,}82\)</span>. Donner la probabilité de l'événement contraire.</li>
</ol>

??? success "Corrigé de la série A"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{48}\)</span> (N09 : suite géométrique)</li>
    <li value="2"><span class="arithmatex">\(\boxed{1{,}05}\)</span> (N02 : taux)</li>
    <li value="3"><span class="arithmatex">\(\boxed{x&gt;3}\)</span> (N03 : signe de <span class="arithmatex">\(ax+b\)</span>)</li>
    <li value="4"><span class="arithmatex">\(\boxed{S=\{0\,;3\}}\)</span> (N04 : lecture graphique)</li>
    <li value="5"><span class="arithmatex">\(\boxed{20}\)</span> (diagramme en barres)</li>
    <li value="6"><span class="arithmatex">\(\boxed{0{,}18}\)</span> (événement contraire)</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Q1 : <span class="arithmatex">\(3\times2^4\)</span>. Q3 : <span class="arithmatex">\(-2x&lt;-6\)</span>, on divise par <span class="arithmatex">\(-2\)</span>. Q5 : <span class="arithmatex">\(3+6+8+3\)</span>.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Q3 : diviser par un négatif change le sens de l'inégalité.</div>

## Série B — Rang seuil

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Déterminer à partir de quel rang un seuil est dépassé.
</div>

<ol class="auto-questions">
<li value="1">Suite <span class="arithmatex">\(u(n)=50+10n\)</span>. À partir de quel rang <span class="arithmatex">\(u(n)\geqslant 100\)</span> ?</li>
<li value="2">Suite <span class="arithmatex">\(u(n)=20+5n\)</span>. À partir de quel rang <span class="arithmatex">\(u(n)&gt;50\)</span> ?</li>
<li value="3">Valeurs : <span class="arithmatex">\(80;96;115{,}2;138{,}24\)</span>. Quel est le premier terme supérieur à <span class="arithmatex">\(100\)</span> ?</li>
<li value="4">Une clientèle vaut <span class="arithmatex">\(300\)</span> puis augmente de <span class="arithmatex">\(50\)</span> par mois. Quand dépasse-t-elle <span class="arithmatex">\(500\)</span> ?</li>
<li value="5">Si <span class="arithmatex">\(u(0)=40\)</span> et <span class="arithmatex">\(u(n+1)=u(n)+7\)</span>, calculer le premier rang tel que <span class="arithmatex">\(u(n)\geqslant61\)</span>.</li>
<li value="6">Compléter : chercher un seuil, c'est chercher le premier rang pour lequel une condition devient <span class="arithmatex">\(\ldots\)</span>.</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Tester les rangs dans l'ordre.</li><li>Le mot « à partir de » demande le premier rang.</li><li>Différencier <span class="arithmatex">\(&gt;\)</span> et <span class="arithmatex">\(\geqslant\)</span>.</li></ul>
    <p><strong>Vigilance</strong></p><p>Le rang seuil n'est pas toujours la valeur du terme.</p>

??? success "Corrigé de la série B"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(50+10n\geqslant100\)</span> : premier rang <span class="arithmatex">\(\boxed{5}\)</span>.</li>
    <li value="2"><span class="arithmatex">\(20+5n&gt;50\)</span> : <span class="arithmatex">\(n&gt;6\)</span>, premier rang <span class="arithmatex">\(\boxed{7}\)</span>.</li>
    <li value="3">Premier terme supérieur à <span class="arithmatex">\(100\)</span> : <span class="arithmatex">\(\boxed{115{,}2}\)</span>, rang <span class="arithmatex">\(2\)</span>.</li>
    <li value="4"><span class="arithmatex">\(300+50n&gt;500\)</span> : premier mois <span class="arithmatex">\(\boxed{5}\)</span>.</li>
    <li value="5"><span class="arithmatex">\(40;47;54;61\)</span> : premier rang <span class="arithmatex">\(\boxed{3}\)</span>.</li>
    <li value="6"><span class="arithmatex">\(\boxed{\text{vraie}}\)</span>.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Un rang seuil se vérifie toujours en testant le rang trouvé et le précédent.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Pour une condition stricte <span class="arithmatex">\(&gt;\)</span>, l'égalité ne suffit pas.</div>

## Série C — Tableur et algorithme

<p class="auto-meta">⏱ 7 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Lire une formule de tableur ou un petit algorithme.
</div>

<ol class="auto-questions">
<li value="1">En B2, on a <span class="arithmatex">\(120\)</span>. En B3 : <code>=B2+8</code>. Quelle valeur en B3 ?</li>
<li value="2">En B2, on a <span class="arithmatex">\(200\)</span>. En B3 : <code>=B2*1,04</code>. Quelle valeur en B3 ?</li>
<li value="3">Si on recopie <code>=B2+8</code> vers le bas, quel type de suite obtient-on ?</li>
<li value="4">Si on recopie <code>=B2*0,95</code> vers le bas, quel type de suite obtient-on ?</li>
<li value="5">Algorithme : <span class="arithmatex">\(n=0\)</span>, <span class="arithmatex">\(u=100\)</span>. Tant que <span class="arithmatex">\(u&lt;140\)</span> : <span class="arithmatex">\(u=u+10\)</span>, <span class="arithmatex">\(n=n+1\)</span>. Valeur finale de <span class="arithmatex">\(n\)</span> ?</li>
<li value="6">Dans un programme, pourquoi initialise-t-on <span class="arithmatex">\(n=0\)</span> ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Une formule recopiée décrit une récurrence.</li><li>Addition constante : arithmétique.</li><li>Multiplication constante : géométrique.</li></ul>
    <p><strong>Vigilance</strong></p><p>Dans une boucle, chaque passage augmente souvent le rang d'une unité.</p>

??? success "Corrigé de la série C"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{128}\)</span>.</li>
    <li value="2"><span class="arithmatex">\(\boxed{208}\)</span>.</li>
    <li value="3"><span class="arithmatex">\(\boxed{\text{arithmétique}}\)</span>.</li>
    <li value="4"><span class="arithmatex">\(\boxed{\text{géométrique}}\)</span>.</li>
    <li value="5"><span class="arithmatex">\(100;110;120;130;140\)</span> : <span class="arithmatex">\(\boxed{n=4}\)</span>.</li>
    <li value="6">Pour partir du <span class="arithmatex">\(\boxed{\text{rang initial}}\)</span>.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> La boucle « tant que » continue tant que la condition est vraie.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> On sort de la boucle dès que la condition devient fausse.</div>

## Série D — Réponses courtes : type épreuve

<p class="auto-meta">⏱ 7 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Donner le résultat, sans justification.
</div>

<ol class="auto-questions">
<li value="1">Un capital de <span class="arithmatex">\(1\,000\)</span> euros augmente de <span class="arithmatex">\(3\,\%\)</span>. Donner sa nouvelle valeur.</li>
<li value="2"><span class="arithmatex">\(u(n)=250-20n\)</span>, <span class="arithmatex">\(n\in\mathbb N\)</span>. Donner le premier rang tel que <span class="arithmatex">\(u(n)\leq150\)</span>.</li>
<li value="3">À quelle évolution en pourcentage correspond la formule <code>=B2*1,07</code> ?</li>
<li value="4">Calculer <span class="arithmatex">\(10+15+20+25\)</span>.</li>
<li value="5">Donner les racines de <span class="arithmatex">\(3(x-2)(x+4)\)</span>.</li>
<li value="6"><span class="arithmatex">\(u(n)=3n+2\)</span>. Calculer <span class="arithmatex">\(u(4)\)</span>.</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><p>Numéroter les réponses. Si une question bloque, poursuivre puis y revenir.</p>
    <p><strong>Vigilance</strong></p><p>Seul le résultat est retenu. Relire signes, unités et nature de la réponse.</p>

??? success "Corrigé de la série D"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{1\,030\text{ euros}}\)</span></li>
    <li value="2"><span class="arithmatex">\(\boxed{n=5}\)</span></li>
    <li value="3">Une hausse de <span class="arithmatex">\(7\,\%\)</span>.</li>
    <li value="4"><span class="arithmatex">\(\boxed{70}\)</span></li>
    <li value="5"><span class="arithmatex">\(\boxed{2}\)</span> et <span class="arithmatex">\(\boxed{-4}\)</span> (retour N07)</li>
    <li value="6"><span class="arithmatex">\(\boxed{14}\)</span> (retour N08)</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Cette reprise de rédaction est formative ; elle ne change pas la réussite aux automatismes.</div>

---

*Ces questions reprennent le diaporama d'automatismes N10 utilisé en classe. Licence CC BY-NC-SA 4.0 : réutilisation libre en classe, en citant la source.*
