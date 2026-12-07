---
title: "Automatismes Première STMG – Variables aléatoires, espérance et simulation : exercices corrigés et entraînement interactif"
description: "24 questions d'automatismes de Première STMG (variables aléatoires, espérance et simulation), sans calculatrice, en 4 séries chronométrées, avec corrigés détaillés et entraînement interactif."
---

# Automatismes N19 — Variables aléatoires, espérance et simulation

24 questions **sans calculatrice**, réparties en 4 séries courtes à faire en quelques minutes. Chercher d'abord seul, puis ouvrir le corrigé.

<div class="auto-actions" markdown>
[⚡ Faire l'entraînement interactif](qcm-N19-variables-aleatoires-esperance.md){ .md-button .md-button--primary }
[📄 Diaporama PDF à projeter](AUTOMATISMES_N19_VARIABLES_ALEATOIRES_ESPERANCE_SIMULATION.pdf){ .md-button }
[📖 Revoir la notion](../notions/N19-variables-aleatoires-esperance.md){ .md-button }
</div>

## Série A — Réactivation : notions des chapitres précédents

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Notions des chapitres précédents. Écrire seulement le résultat demandé. Calculatrice interdite.
</div>

<div class="auto-figure"><img src="../figures/N19-variables-aleatoires-esperance-cc80fe116a.svg" alt="Figure de la série A" width="373"></div>

<ol class="auto-questions">
<li value="1"><span class="arithmatex">\(P(A)=0{,}3\)</span>, <span class="arithmatex">\(P_A(B)=0{,}6\)</span> et <span class="arithmatex">\(P_{\overline A}(B)=0{,}2\)</span>. Calculer <span class="arithmatex">\(P(B)\)</span>.</li>
<li value="2">Notes <span class="arithmatex">\(12\)</span> (coefficient <span class="arithmatex">\(3\)</span>) et <span class="arithmatex">\(8\)</span> (coefficient <span class="arithmatex">\(2\)</span>) : moyenne pondérée ?</li>
<li value="3">Résoudre <span class="arithmatex">\(3x-7=5x+1\)</span>.</li>
<li value="4">Figure 1 : donner l'image de <span class="arithmatex">\(1\)</span> et les antécédents de <span class="arithmatex">\(4\)</span>.</li>
<li value="5">Tableau : un client abonné est choisi ; probabilité qu'il soit satisfait ?</li>
<li value="6">Hausse de <span class="arithmatex">\(50\,\%\)</span> puis baisse de <span class="arithmatex">\(50\,\%\)</span> : taux global ?</li>
</ol>

??? success "Corrigé de la série A"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{0{,}32}\)</span> (N18 : arbre)</li>
    <li value="2"><span class="arithmatex">\(\boxed{10{,}4}\)</span> (moyenne pondérée)</li>
    <li value="3"><span class="arithmatex">\(\boxed{x=-4}\)</span> (N03 : équation du 1er degré)</li>
    <li value="4">image de <span class="arithmatex">\(1\)</span> : <span class="arithmatex">\(\boxed{4}\)</span> ; antécédents de <span class="arithmatex">\(4\)</span> : <span class="arithmatex">\(\boxed{1}\)</span> et <span class="arithmatex">\(\boxed{5}\)</span> (N04 : lecture)</li>
    <li value="5"><span class="arithmatex">\(\boxed{\tfrac34}\)</span> (probabilités)</li>
    <li value="6"><span class="arithmatex">\(\boxed{-25\,\%}\)</span> (évolutions successives)</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Q1 : <span class="arithmatex">\(0{,}18+0{,}14\)</span>. Q2 : <span class="arithmatex">\(\frac{36+16}{5}\)</span>. Q3 : <span class="arithmatex">\(-2x=8\)</span>. Q6 : <span class="arithmatex">\(1{,}5\times0{,}5=0{,}75\)</span>.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Q3 : <span class="arithmatex">\(3x-5x=-2x\)</span> et <span class="arithmatex">\(1+7=8\)</span>. Q4 : l'image est unique, il peut y avoir plusieurs antécédents.</div>

## Série B — N19 - Variables aléatoires, espérance et simulation

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Reconnaître une loi de Bernoulli et lire son paramètre.
</div>

<ol class="auto-questions">
<li value="1">Un client achète ou n'achète pas un produit. Peut-on modéliser par une Bernoulli ?</li>
<li value="2">Si <span class="arithmatex">\(p=0{,}7\)</span>, donner <span class="arithmatex">\(P(X=1)\)</span>.</li>
<li value="3">Si <span class="arithmatex">\(p=0{,}7\)</span>, donner <span class="arithmatex">\(P(X=0)\)</span>.</li>
<li value="4">Pour une Bernoulli de paramètre <span class="arithmatex">\(p\)</span>, donner <span class="arithmatex">\(E(X)\)</span>.</li>
<li value="5">Dans <span class="arithmatex">\(X=1\)</span> si succès, <span class="arithmatex">\(X=0\)</span> sinon, que représente <span class="arithmatex">\(1-X\)</span> ?</li>
<li value="6">Sur <span class="arithmatex">\(100\)</span> essais avec <span class="arithmatex">\(p=0{,}7\)</span>, combien de succès attend-on en moyenne ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Bernoulli : deux issues, succès ou échec.</li><li>On code souvent succès par <span class="arithmatex">\(1\)</span>, échec par <span class="arithmatex">\(0\)</span>.</li><li>L'espérance d'une Bernoulli est son paramètre.</li></ul>
    <p><strong>Vigilance</strong></p><p>Le mot succès désigne l'événement étudié, pas forcément une réussite commerciale.</p>

??? success "Corrigé de la série B"

    <ol class="auto-corrige">
    <li value="1">Oui : deux issues possibles, donc <strong class="auto-resultat">modèle de Bernoulli possible</strong>.</li>
    <li value="2"><span class="arithmatex">\(P(X=1)=p=\boxed{0{,}7}\)</span>.</li>
    <li value="3"><span class="arithmatex">\(P(X=0)=1-p=\boxed{0{,}3}\)</span>.</li>
    <li value="4"><span class="arithmatex">\(E(X)=\boxed{p}\)</span>.</li>
    <li value="5"><span class="arithmatex">\(1-X\)</span> vaut <span class="arithmatex">\(1\)</span> en cas d'échec : il code <strong class="auto-resultat">l'échec</strong>.</li>
    <li value="6"><span class="arithmatex">\(100\times0{,}7=\)</span><wbr><span class="arithmatex">\(\boxed{70}\)</span> succès en moyenne.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Une Bernoulli se lit avec <span class="arithmatex">\(X=1\)</span> ou <span class="arithmatex">\(X=0\)</span>. Sur <span class="arithmatex">\(n\)</span> essais, le nombre moyen de succès vaut <span class="arithmatex">\(np\)</span>.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Ne pas écrire <span class="arithmatex">\(P(X=0)=p\)</span> : c'est <span class="arithmatex">\(1-p\)</span>.</div>

## Série C — N19 - Variables aléatoires, espérance et simulation

<p class="auto-meta">⏱ 7 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Lire une simulation et interpréter une fréquence observée.
</div>

<ol class="auto-questions">
<li value="1">Une simulation de <span class="arithmatex">\(200\)</span> clients donne <span class="arithmatex">\(118\)</span> achats. Calculer la fréquence observée.</li>
<li value="2">Comparer cette fréquence à <span class="arithmatex">\(p=0{,}6\)</span>.</li>
<li value="3">La fréquence <span class="arithmatex">\(0{,}59\)</span> appartient-elle à l'intervalle <span class="arithmatex">\([0{,}55;0{,}65]\)</span> ?</li>
<li value="4">Dans un programme, que signifie l'instruction : <span class="arithmatex">\(\texttt{alea()&lt;0.6}\)</span> ?</li>
<li value="5">Un succès rapporte <span class="arithmatex">\(4\)</span> euros et un échec coûte <span class="arithmatex">\(1\)</span> euro. Avec <span class="arithmatex">\(p=0{,}6\)</span>, calculer le gain moyen.</li>
<li value="6">Dire pourquoi deux simulations de même taille ne donnent pas toujours la même fréquence.</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Fréquence observée : effectif / total.</li><li>Une simulation donne une valeur observée, pas une certitude.</li><li>Pour une moyenne de gains, pondérer par les probabilités.</li></ul>
    <p><strong>Vigilance</strong></p><p>Ne pas conclure qu'un modèle est faux dès qu'une fréquence n'est pas exactement égale à <span class="arithmatex">\(p\)</span>.</p>

??? success "Corrigé de la série C"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\dfrac{118}{200}=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}59}\)</span>.</li>
    <li value="2"><span class="arithmatex">\(0{,}59\)</span> est proche de <span class="arithmatex">\(0{,}6\)</span> : écart <span class="arithmatex">\(\boxed{0{,}01}\)</span>.</li>
    <li value="3">Oui, <span class="arithmatex">\(0{,}55\leqslant0{,}59\leqslant0{,}65\)</span> : <strong class="auto-resultat">oui</strong>.</li>
    <li value="4">L'instruction teste si le tirage aléatoire est inférieur à <span class="arithmatex">\(0{,}6\)</span> : succès avec probabilité <span class="arithmatex">\(\boxed{0{,}6}\)</span>.</li>
    <li value="5"><span class="arithmatex">\(4\times0{,}6+(-1)\times0{,}4=\)</span><wbr><span class="arithmatex">\(2{,}4-0{,}4=\)</span><wbr><span class="arithmatex">\(\boxed{2}\)</span> euros.</li>
    <li value="6">À cause de la <strong class="auto-resultat">fluctuation d'échantillonnage</strong>.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> La fréquence observée varie d'une simulation à l'autre. L'espérance décrit un comportement moyen.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Une simulation ne remplace pas le calcul de probabilité, elle l'illustre.</div>

## Série D — Réponses courtes : type épreuve

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Donner le résultat, sans justification.
</div>

<ol class="auto-questions">
<li value="1"><span class="arithmatex">\(X\)</span> ne prend que <span class="arithmatex">\(1,2,3\)</span>, avec <span class="arithmatex">\(P(X=1)=0{,}25\)</span> et <span class="arithmatex">\(P(X=2)=0{,}45\)</span>. Calculer <span class="arithmatex">\(P(X=3)\)</span>.</li>
<li value="2"><span class="arithmatex">\(X\)</span> suit une loi de Bernoulli de paramètre <span class="arithmatex">\(0{,}4\)</span>. Calculer <span class="arithmatex">\(E(X)\)</span>.</li>
<li value="3"><span class="arithmatex">\(X\)</span> vaut <span class="arithmatex">\(0;5;10\)</span> avec probabilités <span class="arithmatex">\(0{,}2;0{,}6;0{,}2\)</span>. Calculer <span class="arithmatex">\(E(X)\)</span>.</li>
<li value="4">On observe <span class="arithmatex">\(31\)</span> succès en <span class="arithmatex">\(50\)</span> essais. Calculer la fréquence des succès.</li>
<li value="5">Termes <span class="arithmatex">\(7\,;10\,;13\,;16\)</span> : donner le modèle et la raison.</li>
<li value="6"><span class="arithmatex">\(f'(x)&gt;0\)</span> sur <span class="arithmatex">\(]-\infty;2[\)</span> et <span class="arithmatex">\(f'(x)&lt;0\)</span> sur <span class="arithmatex">\(]2;+\infty[\)</span>. Quel extremum <span class="arithmatex">\(f\)</span> admet-elle en <span class="arithmatex">\(2\)</span> ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><p>Numéroter les réponses. Si une question bloque, poursuivre puis y revenir.</p>
    <p><strong>Vigilance</strong></p><p>Seul le résultat est retenu. Relire signes, unités et nature de la réponse.</p>

??? success "Corrigé de la série D"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{0{,}30}\)</span></li>
    <li value="2"><span class="arithmatex">\(\boxed{E(X)=0{,}4}\)</span></li>
    <li value="3"><span class="arithmatex">\(\boxed{E(X)=5}\)</span></li>
    <li value="4"><span class="arithmatex">\(\boxed{0{,}62}\)</span></li>
    <li value="5">arithmétique, raison <span class="arithmatex">\(\boxed{3}\)</span> (retour N09)</li>
    <li value="6"><span class="arithmatex">\(\boxed{\text{un maximum}}\)</span> (retour N13)</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Cette reprise de rédaction est formative ; elle ne change pas la réussite aux automatismes.</div>

---

*Ces questions reprennent le diaporama d'automatismes N19 utilisé en classe. Licence CC BY-NC-SA 4.0 : réutilisation libre en classe, en citant la source.*
