---
title: "Automatismes Première STMG – Ajustement affine, interpolation et extrapolation : exercices corrigés et entraînement interactif"
description: "24 questions d'automatismes de Première STMG (ajustement affine, interpolation et extrapolation), sans calculatrice, en 4 séries chronométrées, avec corrigés détaillés et entraînement interactif."
---

# Automatismes N16 — Ajustement affine, interpolation et extrapolation

24 questions **sans calculatrice**, réparties en 4 séries courtes à faire en quelques minutes. Chercher d'abord seul, puis ouvrir le corrigé.

<div class="auto-actions" markdown>
[⚡ Faire l'entraînement interactif](qcm-N16-ajustement-affine.md){ .md-button .md-button--primary }
[📄 Diaporama PDF à projeter](AUTOMATISMES_N16_AJUSTEMENT_AFFINE_INTERPOLATION_EXTRAPOLATION.pdf){ .md-button }
[📖 Revoir la notion](../notions/N16-ajustement-affine.md){ .md-button }
</div>

## Série A — Réactivation : notions des chapitres précédents

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Notions des chapitres précédents. Écrire seulement le résultat demandé. Calculatrice interdite.
</div>

<ol class="auto-questions">
<li value="1">Nuage : <span class="arithmatex">\(x\)</span> vaut <span class="arithmatex">\(1\,;2\,;3\)</span> et <span class="arithmatex">\(y\)</span> vaut <span class="arithmatex">\(2\,;4\,;9\)</span>. Donner le point moyen.</li>
<li value="2">Coefficient directeur de <span class="arithmatex">\((AB)\)</span>, <span class="arithmatex">\(A(0\,;2)\)</span> et <span class="arithmatex">\(B(5\,;12)\)</span> ?</li>
<li value="3">Donner <span class="arithmatex">\([1\,;5]\cap[3\,;9]\)</span>.</li>
<li value="4"><span class="arithmatex">\(f(x)=3x^2-1\)</span>. Donner le sommet et l'ouverture de la parabole.</li>
<li value="5">Calculer la moyenne de <span class="arithmatex">\(5\,;7\,;7\,;9\,;12\)</span>.</li>
<li value="6">Une urne contient <span class="arithmatex">\(4\)</span> boules rouges et <span class="arithmatex">\(6\)</span> noires. Donner la probabilité de tirer une rouge.</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Vigilance</strong></p><p>Seul le résultat est retenu. Relire signes et nature de la réponse.</p>

??? success "Corrigé de la série A"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{G(2\,;5)}\)</span> (N15 : point moyen)</li>
    <li value="2"><span class="arithmatex">\(\boxed{2}\)</span> (N05 : coefficient directeur)</li>
    <li value="3"><span class="arithmatex">\(\boxed{[3;5]}\)</span> (N01 : intersection)</li>
    <li value="4"><span class="arithmatex">\(\boxed{S(0;-1)}\)</span>, vers le haut (N06 : parabole)</li>
    <li value="5"><span class="arithmatex">\(\boxed{8}\)</span> (statistiques)</li>
    <li value="6"><span class="arithmatex">\(\boxed{\tfrac25}\)</span> (probabilités)</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Q1 : <span class="arithmatex">\(\bar x=\frac{1+2+3}{3}\)</span>, <span class="arithmatex">\(\bar y=\frac{2+4+9}{3}\)</span>. Q3 : les deux conditions à la fois.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Q3 : l'intersection est plus petite que chaque intervalle.</div>

## Série B — Interpolation ou extrapolation

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Décider si une prévision reste dans la zone observée.
</div>

<ol class="auto-questions">
<li value="1">Les données observées vont de <span class="arithmatex">\(x=2019\)</span> à <span class="arithmatex">\(x=2024\)</span>. Prévoir <span class="arithmatex">\(x=2022\)</span> : interpolation ou extrapolation ?</li>
<li value="2">Mêmes données. Prévoir <span class="arithmatex">\(x=2027\)</span> : interpolation ou extrapolation ?</li>
<li value="3">Les <span class="arithmatex">\(x\)</span> observés vont de <span class="arithmatex">\(0\)</span> à <span class="arithmatex">\(50\)</span>. Prévoir pour <span class="arithmatex">\(x=20\)</span>.</li>
<li value="4">Les <span class="arithmatex">\(x\)</span> observés vont de <span class="arithmatex">\(0\)</span> à <span class="arithmatex">\(50\)</span>. Prévoir pour <span class="arithmatex">\(x=80\)</span>.</li>
<li value="5">Quelle prévision est généralement la plus risquée : interpolation ou extrapolation ?</li>
<li value="6">Pourquoi une extrapolation très lointaine doit-elle être critiquée ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Comparer la valeur demandée à l'intervalle observé.</li><li>Interpolation : dedans ; extrapolation : dehors.</li><li>Plus on s'éloigne, plus l'incertitude augmente.</li></ul>
    <p><strong>Vigilance</strong></p><p>Un calcul possible n'est pas toujours une prévision pertinente.</p>

??? success "Corrigé de la série B"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(2022\)</span> est dans l'intervalle observé : <strong class="auto-resultat">interpolation</strong>.</li>
    <li value="2"><span class="arithmatex">\(2027\)</span> est hors de l'intervalle : <strong class="auto-resultat">extrapolation</strong>.</li>
    <li value="3"><span class="arithmatex">\(20\in[0;50]\)</span> : <strong class="auto-resultat">interpolation</strong>.</li>
    <li value="4"><span class="arithmatex">\(80\notin[0;50]\)</span> : <strong class="auto-resultat">extrapolation</strong>.</li>
    <li value="5">La plus risquée est <strong class="auto-resultat">l'extrapolation</strong>.</li>
    <li value="6">Le modèle peut ne plus être valable loin des données : <strong class="auto-resultat">prudence</strong>.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Toujours situer la valeur demandée par rapport aux valeurs observées.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> L'extrapolation n'est pas interdite, mais elle doit être interprétée avec réserve.</div>

## Série C — Ajustement par deux points

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Déterminer rapidement une équation de droite.
</div>

<ol class="auto-questions">
<li value="1">Une droite passe par <span class="arithmatex">\(A(0;12)\)</span> et <span class="arithmatex">\(B(4;20)\)</span>. Calculer son coefficient directeur.</li>
<li value="2">Avec ces deux points, donner l'équation réduite de la droite.</li>
<li value="3">Utiliser cette droite pour prévoir <span class="arithmatex">\(y\)</span> lorsque <span class="arithmatex">\(x=6\)</span>.</li>
<li value="4">La prévision pour <span class="arithmatex">\(x=6\)</span> est-elle une extrapolation si les données vont de <span class="arithmatex">\(0\)</span> à <span class="arithmatex">\(4\)</span> ?</li>
<li value="5">Une droite d'ajustement passe-t-elle toujours par tous les points du nuage ?</li>
<li value="6">Une droite d'ajustement doit-elle passer près du point moyen ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Coefficient directeur : <span class="arithmatex">\(\frac{y_B-y_A}{x_B-x_A}\)</span>.</li><li>Si <span class="arithmatex">\(A(0;12)\)</span>, alors <span class="arithmatex">\(b=12\)</span>.</li><li>Relier le calcul à la zone observée.</li></ul>
    <p><strong>Vigilance</strong></p><p>Ne pas confondre ajustement affine et interpolation exacte de tous les points.</p>

??? success "Corrigé de la série C"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(a=\)</span><wbr><span class="arithmatex">\(\frac{20-12}{4-0}=\)</span><wbr><span class="arithmatex">\(\frac{8}{4}=\)</span><wbr><span class="arithmatex">\(\boxed{2}\)</span>.</li>
    <li value="2">Comme <span class="arithmatex">\(b=12\)</span>, l'équation est <span class="arithmatex">\(\boxed{y=2x+12}\)</span>.</li>
    <li value="3"><span class="arithmatex">\(y=2\times6+12=\boxed{24}\)</span>.</li>
    <li value="4">Oui, <span class="arithmatex">\(6&gt;4\)</span> : <strong class="auto-resultat">extrapolation</strong>.</li>
    <li value="5">Non, elle passe seulement <strong class="auto-resultat">au plus près</strong> du nuage.</li>
    <li value="6">Oui, elle doit être cohérente avec <strong class="auto-resultat">le point moyen</strong>.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Une droite d'ajustement <span class="arithmatex">\(y=ax+b\)</span> se lit comme un modèle de tendance.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> L'ajustement au juge est visuel ; il doit rester cohérent avec le nuage.</div>

## Série D — Réponses courtes : type épreuve

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Donner le résultat, sans justification.
</div>

<ol class="auto-questions">
<li value="1">Donner le coefficient directeur de la droite <span class="arithmatex">\(y=3x-4\)</span>.</li>
<li value="2">Pour <span class="arithmatex">\(y=3x-4\)</span> et <span class="arithmatex">\(x=5\)</span>, calculer <span class="arithmatex">\(y\)</span>.</li>
<li value="3">Comment nomme-t-on une prévision hors de la plage de données observée ?</li>
<li value="4">La droite <span class="arithmatex">\(y=2x+3\)</span> passe par le point moyen <span class="arithmatex">\(G(4;\overline y)\)</span>. Calculer <span class="arithmatex">\(\overline y\)</span>.</li>
<li value="5">Donner les racines de <span class="arithmatex">\(-2(x-1)(x+6)\)</span>.</li>
<li value="6"><span class="arithmatex">\((u(n))\)</span> est géométrique de raison <span class="arithmatex">\(2\)</span> et <span class="arithmatex">\(u(0)=3\)</span>. Calculer <span class="arithmatex">\(u(5)\)</span>.</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><p>Numéroter les réponses. Si une question bloque, poursuivre puis y revenir.</p>
    <p><strong>Vigilance</strong></p><p>Seul le résultat est retenu. Relire signes, unités et nature de la réponse.</p>

??? success "Corrigé de la série D"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{3}\)</span></li>
    <li value="2"><span class="arithmatex">\(\boxed{y=11}\)</span></li>
    <li value="3">Une extrapolation.</li>
    <li value="4"><span class="arithmatex">\(\boxed{\overline y=11}\)</span></li>
    <li value="5"><span class="arithmatex">\(\boxed{1}\)</span> et <span class="arithmatex">\(\boxed{-6}\)</span> (retour N07)</li>
    <li value="6"><span class="arithmatex">\(\boxed{96}\)</span> (retour N09)</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Cette reprise de rédaction est formative ; elle ne change pas la réussite aux automatismes.</div>

---

*Ces questions reprennent le diaporama d'automatismes N16 utilisé en classe. Licence CC BY-NC-SA 4.0 : réutilisation libre en classe, en citant la source.*
