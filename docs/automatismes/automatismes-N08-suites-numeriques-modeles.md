---
title: "Automatismes Première STMG – Suites numériques : modèles discrets : exercices corrigés et entraînement interactif"
description: "24 questions d'automatismes de Première STMG (suites numériques : modèles discrets), sans calculatrice, en 4 séries chronométrées, avec corrigés détaillés et entraînement interactif."
---

# Automatismes N08 — Suites numériques : modèles discrets

24 questions **sans calculatrice**, réparties en 4 séries courtes à faire en quelques minutes. Chercher d'abord seul, puis ouvrir le corrigé.

<div class="auto-actions" markdown>
[⚡ Faire l'entraînement interactif](qcm-N08-suites-numeriques-modeles.md){ .md-button .md-button--primary }
[📄 Diaporama PDF à projeter](AUTOMATISMES_N08_SUITES_NUMERIQUES_MODELES_DISCRETS.pdf){ .md-button }
[📖 Revoir la notion](../notions/N08-suites-numeriques-modeles.md){ .md-button }
</div>

## Série A — Réactivation : notions des chapitres précédents

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Notions des chapitres précédents. Écrire seulement le résultat demandé. Calculatrice interdite. Tableau 3pt
</div>

<div class="auto-figure"><table class="auto-tableau"><tr><th></th><th>Satisfait</th><th>Insatisfait</th></tr><tr><th>Abonné</th><td><span class="arithmatex">\(30\)</span></td><td><span class="arithmatex">\(10\)</span></td></tr><tr><th>Non abonné</th><td><span class="arithmatex">\(20\)</span></td><td><span class="arithmatex">\(40\)</span></td></tr><tr><th></th></tr></table></div>

<ol class="auto-questions">
<li value="1">Soit <span class="arithmatex">\(f(x)=5-2x\)</span>. Calculer <span class="arithmatex">\(f(-3)\)</span>.</li>
<li value="2"><span class="arithmatex">\(200\)</span> diminue de <span class="arithmatex">\(10\,\%\)</span>. Donner la nouvelle valeur.</li>
<li value="3"><span class="arithmatex">\(f(2)=7\)</span> et <span class="arithmatex">\(f(6)=19\)</span>. Taux de variation entre <span class="arithmatex">\(2\)</span> et <span class="arithmatex">\(6\)</span> ?</li>
<li value="4">Soit <span class="arithmatex">\(f(x)=2x^2-5\)</span>. Calculer <span class="arithmatex">\(f(-3)\)</span>.</li>
<li value="5">Tableau : un client abonné est choisi. Probabilité qu'il soit satisfait ?</li>
<li value="6">Après une hausse de <span class="arithmatex">\(25\,\%\)</span>, quel taux ramène à la valeur initiale ?</li>
</ol>

??? success "Corrigé de la série A"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{f(-3)=11}\)</span> (N04 : image)</li>
    <li value="2"><span class="arithmatex">\(\boxed{180}\)</span> (N02 : coefficient multiplicateur)</li>
    <li value="3"><span class="arithmatex">\(\boxed{3}\)</span> (N05 : taux de variation)</li>
    <li value="4"><span class="arithmatex">\(\boxed{f(-3)=13}\)</span> (N06 : image par <span class="arithmatex">\(ax^2+c\)</span>)</li>
    <li value="5"><span class="arithmatex">\(\boxed{\tfrac34}\)</span> (probabilités conditionnelles)</li>
    <li value="6"><span class="arithmatex">\(\boxed{-20\,\%}\)</span> (taux réciproque)</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Q1 : <span class="arithmatex">\(5-2\times(-3)=5+6\)</span>. Q4 : <span class="arithmatex">\((-3)^2=9\)</span>, puis <span class="arithmatex">\(2\times9-5\)</span>. Q5 : on se restreint à la ligne « Abonné » (<span class="arithmatex">\(40\)</span> clients). Q6 : <span class="arithmatex">\(\dfrac1{1{,}25}=0{,}8\)</span>.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Q4 : le carré s'applique à <span class="arithmatex">\(-3\)</span>, donc <span class="arithmatex">\((-3)^2=+9\)</span>.</div>

## Série B — Modes de génération

<p class="auto-meta">⏱ 7 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Calculer des termes à partir d'une relation ou d'une formule.
</div>

<ol class="auto-questions">
<li value="1">Si <span class="arithmatex">\(u(0)=50\)</span> et <span class="arithmatex">\(u(n+1)=u(n)+8\)</span>, calculer <span class="arithmatex">\(u(1)\)</span>.</li>
<li value="2">Avec la même suite, calculer <span class="arithmatex">\(u(2)\)</span>.</li>
<li value="3">Si <span class="arithmatex">\(v(0)=100\)</span> et <span class="arithmatex">\(v(n+1)=v(n)-12\)</span>, calculer <span class="arithmatex">\(v(3)\)</span>.</li>
<li value="4">Si <span class="arithmatex">\(w(n)=5n+40\)</span>, calculer <span class="arithmatex">\(w(4)\)</span>.</li>
<li value="5">Si <span class="arithmatex">\(q(n)=2n^2+1\)</span>, calculer <span class="arithmatex">\(q(3)\)</span>.</li>
<li value="6">Dire en français ce que signifie <span class="arithmatex">\(u(n+1)=u(n)+8\)</span>.</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Récurrence : pas à pas.</li><li>Formule : remplacer <span class="arithmatex">\(n\)</span>.</li><li>Garder la notation <span class="arithmatex">\(u(n)\)</span>.</li></ul>
    <p><strong>Vigilance</strong></p><p><span class="arithmatex">\(u(n+1)\)</span> désigne le terme suivant.</p>

??? success "Corrigé de la série B"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(u(1)=50+8=\boxed{58}\)</span>.</li>
    <li value="2"><span class="arithmatex">\(u(2)=58+8=\boxed{66}\)</span>.</li>
    <li value="3"><span class="arithmatex">\(v(1)=88\)</span>, <span class="arithmatex">\(v(2)=76\)</span>, <span class="arithmatex">\(v(3)=\boxed{64}\)</span>.</li>
    <li value="4"><span class="arithmatex">\(w(4)=\)</span><wbr><span class="arithmatex">\(5\times4+40=\)</span><wbr><span class="arithmatex">\(\boxed{60}\)</span>.</li>
    <li value="5"><span class="arithmatex">\(q(3)=\)</span><wbr><span class="arithmatex">\(2\times9+1=\)</span><wbr><span class="arithmatex">\(\boxed{19}\)</span>.</li>
    <li value="6"><span class="arithmatex">\(\boxed{\text{On ajoute 8 au terme précédent.}}\)</span></li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Choisir la bonne lecture : récurrence = pas à pas ; formule = calcul direct.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Le rang <span class="arithmatex">\(n\)</span> est un entier : il ne décrit pas un temps continu.</div>

## Série C — Modèles discrets en contexte

<p class="auto-meta">⏱ 7 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Identifier une suite et interpréter un terme dans une situation STMG.
</div>

<ol class="auto-questions">
<li value="1">Un stock vaut <span class="arithmatex">\(500\)</span> unités au départ et augmente de <span class="arithmatex">\(30\)</span> par semaine. Calculer le stock après <span class="arithmatex">\(2\)</span> semaines.</li>
<li value="2">Un abonnement coûte <span class="arithmatex">\(10+4n\)</span> euros au rang <span class="arithmatex">\(n\)</span>. Calculer le coût pour <span class="arithmatex">\(n=6\)</span>.</li>
<li value="3">Un nombre de clients est relevé chaque mois. Est-ce un modèle discret ?</li>
<li value="4">Une température connue à tout instant est-elle naturellement modélisée par une suite ?</li>
<li value="5">On lit les points <span class="arithmatex">\((0;40)\)</span>, <span class="arithmatex">\((1;52)\)</span>, <span class="arithmatex">\((2;61)\)</span>. Donner <span class="arithmatex">\(u(2)\)</span>.</li>
<li value="6">Faut-il relier les points <span class="arithmatex">\((n;u(n))\)</span> par une courbe continue ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Discret : rangs entiers.</li><li>Point : <span class="arithmatex">\((n;u(n))\)</span>.</li><li>Interpréter le rang.</li></ul>
    <p><strong>Vigilance</strong></p><p>Une suite n'est pas une fonction tracée en continu.</p>

??? success "Corrigé de la série C"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(500+2\times30=\)</span><wbr><span class="arithmatex">\(\boxed{560}\)</span> unités.</li>
    <li value="2"><span class="arithmatex">\(10+4\times6=\boxed{34}\)</span> euros.</li>
    <li value="3">Oui : <span class="arithmatex">\(\boxed{\text{modèle discret}}\)</span>, car les mois sont des rangs séparés.</li>
    <li value="4">Non : c'est plutôt un modèle <span class="arithmatex">\(\boxed{\text{continu}}\)</span>.</li>
    <li value="5">Le point <span class="arithmatex">\((2;61)\)</span> donne <span class="arithmatex">\(\boxed{u(2)=61}\)</span>.</li>
    <li value="6">Non : on représente par un <span class="arithmatex">\(\boxed{\text{nuage de points}}\)</span>.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Une suite modélise une évolution rang par rang : jours, semaines, mois, années.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Ne pas relier automatiquement les points d'une suite.</div>

## Série D — Réponses courtes : type épreuve

<p class="auto-meta">⏱ 7 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Donner le résultat, sans justification.
</div>

<ol class="auto-questions">
<li value="1"><span class="arithmatex">\(u(0)=7\)</span>, <span class="arithmatex">\(u(n+1)=u(n)+3\)</span>. Calculer <span class="arithmatex">\(u(2)\)</span>.</li>
<li value="2"><span class="arithmatex">\(v(n)=4n+1\)</span>. Calculer <span class="arithmatex">\(v(5)\)</span>.</li>
<li value="3">Le point de coordonnées <span class="arithmatex">\((3;80)\)</span> représente un terme de <span class="arithmatex">\(u\)</span>. Écrire l'égalité correspondante.</li>
<li value="4">Donner un exemple de quantité de gestion relevée à intervalles réguliers et modélisable par une suite.</li>
<li value="5">Pour quelles valeurs de <span class="arithmatex">\(x\)</span> a-t-on <span class="arithmatex">\(3x-12&lt;0\)</span> ?</li>
<li value="6">Une courbe passe par <span class="arithmatex">\((0;2)\)</span>, <span class="arithmatex">\((2;5)\)</span> et <span class="arithmatex">\((4;1)\)</span>. Donner l'image de <span class="arithmatex">\(2\)</span> et un antécédent de <span class="arithmatex">\(1\)</span>.</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><p>Numéroter les réponses. Si une question bloque, poursuivre puis y revenir.</p>
    <p><strong>Vigilance</strong></p><p>Seul le résultat est retenu. Relire signes, unités et nature de la réponse.</p>

??? success "Corrigé de la série D"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{u(2)=13}\)</span></li>
    <li value="2"><span class="arithmatex">\(\boxed{v(5)=21}\)</span></li>
    <li value="3"><span class="arithmatex">\(\boxed{u(3)=80}\)</span></li>
    <li value="4">Par exemple, le stock à chaque fin de mois.</li>
    <li value="5"><span class="arithmatex">\(\boxed{x&lt;4}\)</span> (retour N03 : signe de <span class="arithmatex">\(ax+b\)</span>)</li>
    <li value="6">image de <span class="arithmatex">\(2\)</span> : <span class="arithmatex">\(\boxed{5}\)</span> ; antécédent de <span class="arithmatex">\(1\)</span> : <span class="arithmatex">\(\boxed{4}\)</span> (retour N04)</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Cette reprise de rédaction est formative ; elle ne change pas la réussite aux automatismes.</div>

---

*Ces questions reprennent le diaporama d'automatismes N08 utilisé en classe. Licence CC BY-NC-SA 4.0 : réutilisation libre en classe, en citant la source.*
