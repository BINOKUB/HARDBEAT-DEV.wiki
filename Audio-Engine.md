# Moteur Audio (`audio.js`)

Le moteur repose sur l'API Web Audio native. Il est conçu pour le son "Rumble" et "Industrial".

## 1. Chaîne de Signal (Signal Path)
Chaque voix (Kick, Snare, Synths) suit ce cheminement :
`Source (Osc/Buffer) -> Filtre -> VCA (Envelope) -> FX Send -> Master Bus`

## 2. Le "Hardgroove" Sound Design
Le son caractéristique vient de deux traitements spécifiques :

### A. La Distorsion (WaveShaper)
Chaque synthé passe dans une courbe de distorsion personnalisée.
```javascript
function createDistortionCurve(amount) {
    // Courbe mathématique sigmoïde pour saturer le signal
}
B. Le "Rumble" (Synth 3)
Le Synth 3 (Extension) est configuré pour gérer les basses fréquences (20Hz - 100Hz) avec une distorsion élevée et un filtre passe-bas résonant, créant l'effet de grondement typique de la techno.

3. Gestion des Accents (V8)
La fonction playSynthNote reçoit un argument isAccent.
Si true :

Gain Boost : Le volume est multiplié par globalAccentBoost (x1.4 par défaut).

Filter Opening : La fréquence de coupure (Cutoff) est multipliée par 1.5, rendant le son plus brillant et agressif.

4. Export WAV (recorder.js)
L'enregistrement se fait via un ScriptProcessorNode (ou AudioWorklet dans le futur) branché sur le masterGain.

Capture en temps réel.

Encodage WAV 16-bit PCM (Header RIFF standard).

Téléchargement direct via Blob URL.
