---
title: "Automatismes Première STMG – Épreuves indépendantes de Bernoulli et arbres : exercices corrigés et entraînement interactif"
description: "23 questions d'automatismes de Première STMG (épreuves indépendantes de Bernoulli et arbres), sans calculatrice, en 4 séries chronométrées, avec corrigés détaillés et entraînement interactif."
---

# Automatismes N18 — Épreuves indépendantes de Bernoulli et arbres

23 questions **sans calculatrice**, réparties en 4 séries courtes à faire en quelques minutes. Chercher d'abord seul, puis ouvrir le corrigé.

<div class="auto-actions" markdown>
[⚡ Faire l'entraînement interactif](qcm-N18-bernoulli-arbres.md){ .md-button .md-button--primary }
[📄 Diaporama PDF à projeter](AUTOMATISMES_N18_EPREUVES_INDEPENDANTES_BERNOULLI_ARBRES.pdf){ .md-button }
[📖 Revoir la notion](../notions/N18-bernoulli-arbres.md){ .md-button }
</div>

## Série A — Reconnaître une épreuve de Bernoulli

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Identifier succès, échec et probabilité du succès.
</div>

<ol class="auto-questions">
<li value="1">Un client répond oui ou non à une offre. Est-ce une épreuve de Bernoulli ?</li>
<li value="2">Si la probabilité de succès est <span class="arithmatex">\(0{,}35\)</span>, quelle est la probabilité d'échec ?</li>
<li value="3">Si <span class="arithmatex">\(p=0{,}4\)</span>, calculer la probabilité de deux succès successifs indépendants.</li>
<li value="4">Si <span class="arithmatex">\(p=0{,}4\)</span>, calculer la probabilité de deux échecs successifs.</li>
<li value="5">Si <span class="arithmatex">\(p=0{,}4\)</span>, calculer la probabilité du chemin succès puis échec.</li>
<li value="6">Dans un arbre de <span class="arithmatex">\(3\)</span> épreuves, combien y a-t-il de niveaux de tirage ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Bernoulli : deux issues seulement.</li><li>Succès de probabilité <span class="arithmatex">\(p\)</span>, échec de probabilité <span class="arithmatex">\(1-p\)</span>.</li><li>Indépendance : on multiplie les probabilités.</li></ul>
    <p><strong>Vigilance</strong></p><p>Le succès n'est pas forcément un résultat positif dans le contexte : c'est l'événement choisi.</p>

??? success "Corrigé de la série A"

    <ol class="auto-corrige">
    <li value="1">Oui : deux issues, oui/non. <strong class="auto-resultat">Bernoulli</strong>.</li>
    <li value="2"><span class="arithmatex">\(1-0{,}35=\boxed{0{,}65}\)</span>.</li>
    <li value="3"><span class="arithmatex">\(0{,}4\times0{,}4=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}16}\)</span>.</li>
    <li value="4"><span class="arithmatex">\(0{,}6\times0{,}6=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}36}\)</span>.</li>
    <li value="5"><span class="arithmatex">\(0{,}4\times0{,}6=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}24}\)</span>.</li>
    <li value="6">Il y a <span class="arithmatex">\(\boxed{3}\)</span> niveaux de tirage.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Une répétition indépendante de Bernoulli répète la même expérience à deux issues.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Toujours écrire clairement ce qui est appelé succès.</div>

## Série B — Calculer des chemins d'arbre

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Multiplier les probabilités d'un chemin.
</div>

<ol class="auto-questions">
<li value="1">On répète <span class="arithmatex">\(3\)</span> fois une épreuve avec <span class="arithmatex">\(p=0{,}3\)</span>. Calculer <span class="arithmatex">\(P(SSS)\)</span>.</li>
<li value="2">Calculer <span class="arithmatex">\(P(SSE)\)</span>.</li>
<li value="3">Calculer <span class="arithmatex">\(P(SES)\)</span>.</li>
<li value="4">Comparer <span class="arithmatex">\(P(SSE)\)</span> et <span class="arithmatex">\(P(SES)\)</span>.</li>
<li value="5">Combien de chemins donnent exactement deux succès en <span class="arithmatex">\(3\)</span> épreuves ?</li>
<li value="6">En déduire la probabilité d'obtenir exactement deux succès.</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Un chemin se multiplie.</li><li>L'ordre change le chemin, mais pas forcément la probabilité.</li><li>Exactement deux succès : compter les positions de l'échec.</li></ul>
    <p><strong>Vigilance</strong></p><p>Ne pas oublier de compter tous les chemins favorables.</p>

??? success "Corrigé de la série B"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(P(SSS)=\)</span><wbr><span class="arithmatex">\(0{,}3^3=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}027}\)</span>.</li>
    <li value="2"><span class="arithmatex">\(P(SSE)=\)</span><wbr><span class="arithmatex">\(0{,}3\times0{,}3\times0{,}7=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}063}\)</span>.</li>
    <li value="3"><span class="arithmatex">\(P(SES)=\)</span><wbr><span class="arithmatex">\(0{,}3\times0{,}7\times0{,}3=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}063}\)</span>.</li>
    <li value="4">Elles sont <strong class="auto-resultat">égales</strong>.</li>
    <li value="5">Il y a <span class="arithmatex">\(\boxed{3}\)</span> chemins : <span class="arithmatex">\(SSE, SES, ESS\)</span>.</li>
    <li value="6">Donc <span class="arithmatex">\(P=\)</span><wbr><span class="arithmatex">\(3\times0{,}063=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}189}\)</span>.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Pour « exactement », compter les chemins favorables puis additionner leurs probabilités.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Les chemins <span class="arithmatex">\(SSE\)</span> et <span class="arithmatex">\(SES\)</span> sont différents, même si leurs probabilités sont égales.</div>

## Série C — Au moins un succès

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Utiliser le complémentaire quand c'est plus rapide.
</div>

<ol class="auto-questions">
<li value="1">Pour <span class="arithmatex">\(2\)</span> épreuves indépendantes avec <span class="arithmatex">\(p=0{,}4\)</span>, quelle est la probabilité d'aucun succès ?</li>
<li value="2">En déduire la probabilité d'au moins un succès.</li>
<li value="3">Pour <span class="arithmatex">\(3\)</span> épreuves avec <span class="arithmatex">\(p=0{,}5\)</span>, calculer la probabilité d'aucun succès.</li>
<li value="4">En déduire la probabilité d'au moins un succès.</li>
<li value="5">Pour <span class="arithmatex">\(4\)</span> épreuves avec <span class="arithmatex">\(p=0{,}25\)</span>, écrire la probabilité d'aucun succès sous forme de puissance.</li>
<li value="6">Que signifie « au moins un » ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><ul><li>Au moins un succès est le contraire de aucun succès.</li><li>Aucun succès : uniquement des échecs.</li><li>Le complémentaire se calcule avec <span class="arithmatex">\(1-\cdots\)</span>.</li></ul>
    <p><strong>Vigilance</strong></p><p>« Au moins un » ne signifie pas « exactement un ».</p>

??? success "Corrigé de la série C"

    <ol class="auto-corrige">
    <li value="1">Aucun succès : <span class="arithmatex">\(0{,}6^2=\boxed{0{,}36}\)</span>.</li>
    <li value="2">Au moins un succès : <span class="arithmatex">\(1-0{,}36=\boxed{0{,}64}\)</span>.</li>
    <li value="3">Aucun succès : <span class="arithmatex">\(0{,}5^3=\boxed{0{,}125}\)</span>.</li>
    <li value="4">Au moins un succès : <span class="arithmatex">\(1-0{,}125=\)</span><wbr><span class="arithmatex">\(\boxed{0{,}875}\)</span>.</li>
    <li value="5">Aucun succès : <span class="arithmatex">\(\boxed{0{,}75^4}\)</span>.</li>
    <li value="6">« Au moins un » signifie <strong class="auto-resultat">un ou plusieurs</strong>.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Pour « au moins un », calculer souvent <span class="arithmatex">\(1-P(\text{aucun})\)</span>.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Le complémentaire de « au moins un succès » est « aucun succès ».</div>

## Série D — Réponses courtes : type épreuve

<p class="auto-meta">⏱ 6 min · Calculatrice interdite</p>

<div class="auto-consigne" markdown>
**Consigne.** Donner le résultat, sans justification.
</div>

<ol class="auto-questions">
<li value="1">Combien d'issues distingue-t-on dans une épreuve de Bernoulli ?</li>
<li value="2">La probabilité de succès vaut <span class="arithmatex">\(0{,}2\)</span>. Donner celle de l'échec.</li>
<li value="3">Deux essais indépendants réussissent chacun avec probabilité <span class="arithmatex">\(0{,}5\)</span>. Calculer la probabilité de deux succès.</li>
<li value="4">Donner l'événement contraire de « au moins un succès ».</li>
<li value="5">Quelle opération utilise-t-on sur les branches d'un chemin d'arbre pour obtenir sa probabilité ?</li>
</ol>

??? tip "Coup de pouce"

    <p><strong>Conseils</strong></p><p>Numéroter les réponses. Si une question bloque, poursuivre puis y revenir.</p>
    <p><strong>Vigilance</strong></p><p>Seul le résultat est retenu. Relire signes, unités et nature de la réponse.</p>

??? success "Corrigé de la série D"

    <ol class="auto-corrige">
    <li value="1"><span class="arithmatex">\(\boxed{2}\)</span></li>
    <li value="2"><span class="arithmatex">\(\boxed{0{,}8}\)</span></li>
    <li value="3"><span class="arithmatex">\(\boxed{0{,}25}\)</span></li>
    <li value="4">Aucun succès.</li>
    <li value="5">La multiplication.</li>
    </ol>
    <div class="auto-methode"><strong>Méthode.</strong> Après la série : expliquer une réponse en une phrase, avec un vocabulaire précis.</div>
    <div class="auto-vigilance"><strong>Vigilance.</strong> Cette reprise de rédaction est formative ; elle ne change pas la réussite aux automatismes.</div>

---

*Ces questions reprennent le diaporama d'automatismes N18 utilisé en classe. Licence CC BY-NC-SA 4.0 : réutilisation libre en classe, en citant la source.*
