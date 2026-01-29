Hardbeat Pro utilise des compteurs indépendants (cursors) pour chaque piste.

Global Master Step (0-63) : Sert de référence absolue pour les Synths.

Track Cursors [0,0,0,0,0] : Chaque instrument Drum possède son propre index de lecture qui boucle selon sa trackLength (définie par l'utilisateur, ex: 3, 5, 12, 16).

3. Communication avec l'Audio
L'interface communique avec le moteur audio via des fonctions exposées globalement sur l'objet window.

window.playKick(isAccent)

window.playSynthStep(step, freq, synthId, isActive, isAccent)

4. Gestion des Accents (V12)
Les accents sont gérés via deux tableaux parallèles :

window.drumSequences (Booléen : Note On/Off)

window.drumAccents (Booléen : Accent On/Off)

Pour les synthés, les accents sont "invisibles" (pas d'UI) mais stockés dans window.synthAccents.
