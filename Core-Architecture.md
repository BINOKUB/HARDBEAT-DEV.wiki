# Architecture du Séquenceur (`logic.js`)

Le fichier `logic.js` est le chef d'orchestre. Il ne produit aucun son, il envoie des ordres.

## 1. La Boucle Principale (The Loop)
Nous n'utilisons pas `requestAnimationFrame` pour le timing musical, mais une boucle auto-corrigée basée sur `setTimeout` pour gérer le Swing.

```javascript
function runMasterClock() {
    // Calcul de la durée du pas en fonction du BPM et du Swing
    // ...
    triggerDrums();       // Envoie les triggers Drums
    triggerSynths(step);  // Envoie les triggers Synths (Fréquences)
    updatePlayheads();    // Met à jour l'interface graphique
    // ...
    masterTimer = setTimeout(runMasterClock, currentStepDuration);
}

2. Gestion de la Polyrythmie (V12)
Hardbeat Pro utilise des compteurs indépendants (cursors) pour chaque piste.

Global Master Step (0-63) : Sert de référence absolue pour les Synths.

Track Cursors [0,0,0,0,0] : Chaque instrument Drum possède son propre index de lecture qui boucle selon sa trackLength (définie par l'utilisateur, ex: 3, 5, 12, 16).