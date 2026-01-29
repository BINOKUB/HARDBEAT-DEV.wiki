# Bienvenue sur le Wiki de HARDBEAT PRO

**Hardbeat Pro** est une workstation techno basée sur le navigateur (Browser-based DAW) spécialisée dans le style Hardgroove. Elle est construite entièrement en **Vanilla JavaScript (ES6)**, HTML5 et CSS3, sans aucune dépendance externe (No Framework).

##  Philosophie du Code
Le projet vise la performance et la basse latence.
- **Zéro Framework :** Pas de React, Vue ou Angular. Accès direct au DOM.
- **Web Audio API Native :** Pas de Tone.js ou Howler. Nous manipulons les oscillateurs bruts.
- **Séparation des responsabilités :** L'interface (UI) est découplée du moteur sonore (Audio).

##  Structure des Fichiers

| Fichier | Description |
| :--- | :--- |
| `index.html` | **Le Hub.** La page d'accueil (vitrine) avec les démos et les liens vers l'app. |
| `HARDBEAT-PRO.html` | **L'Application.** Le cœur du système. C'est ici que tourne le séquenceur. |
| `manual.html` | **La Documentation.** Le manuel utilisateur complet (Handbook) pour les musiciens. |
| `css/styles.css` | (Intégré ou séparé) Le style "Dark Techno", gestion des LEDs et grilles CSS. |
| `js/audio.js` | **Le Moteur Sonore.** Gestion du contexte Audio, Oscillateurs, FX, Distorsion. |
| `js/logic.js` | **Le Séquenceur.** Boucle temporelle (`setTimeout`), gestion des arrays, UI updates. |
| `js/presets.js` | **La Base de Données.** Contient les objets JSON des morceaux (Factory Presets). |
| `js/storage.js` | **Le Système de Sauvegarde.** Gère le `localStorage` pour sauver/charger les sessions utilisateur. |
| `js/recorder.js` | **L'Export.** Capture le flux Master pour générer des fichiers .WAV. |
| `generators/*.html` | Outils internes pour générer le code des presets (Accents, Polyrythmie). |

## 🛠 Installation pour les Devs

1. Clonez le repo.
2. Ouvrez `HARDBEAT-PRO.html` dans un navigateur moderne (Chrome/Brave recommandés pour l'AudioContext).
3. **Important :** Pour des raisons de sécurité CORS (notamment pour l'export), il est recommandé de faire tourner l'app via un serveur local (Live Server sur VS Code ou Python SimpleHTTPServer), bien que l'app fonctionne en local file://.
