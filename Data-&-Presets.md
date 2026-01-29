# Structure des Données (JSON)

Les morceaux (Presets) sont stockés dans `presets.js` sous forme d'objets JSON.

## Format d'un Preset (V5 Spec)

```javascript
"NOM_DU_PRESET": {
    name: "Nom Affiché",
    masterLength: 64,  // Toujours 64 pour la V12
    bpm: 138,
    trackLengths: [16, 16, 3, 16, 16], // Polyrythmie par piste
    
    drums: {
        seq: [ ... ],    // Tableaux de positions (Steps)
        accents: [ ... ] // Tableaux d'accents
    },
    
    synths: {
        seq2: [ ... ], // Positions Synth 2
        seq3: [ ... ]  // Positions Synth 3
    },
    
    // Tableaux de 64 valeurs (Hz)
    freqs2: [440, 313, ...], 
    freqs3: [50, 50, ...],

    // Tableaux de booléens ou index pour les accents fantômes
    accents2: [ ... ],
    accents3: [ ... ]
}
Générateurs
Écrire ces tableaux à la main est fastidieux et sujet aux erreurs (décalage d'index).
Nous utilisons des outils HTML locaux (generator.html) pour convertir une saisie "Humaine" (1-16) en données "Machine" (Array 0-63).

Règle d'Or des Index
Interface Humaine : 1 à 64.

Moteur JavaScript : 0 à 63.
(Le générateur effectue automatiquement la soustraction -1).