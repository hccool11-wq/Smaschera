# 🎵 Audio pour l'Easter Egg Sofiane

Le clic sur la photo de Sofiane déclenche un **zoom Gigachad** + un son.
Pour que le son fonctionne, il te faut un fichier `gigachad.mp3` dans ce dossier.

## Pourquoi pas un lien distant ?

Les hébergeurs de memes (myinstants.com, voicy, quicksounds…) bloquent
le **hotlinking** : quand le navigateur essaye de charger leur MP3
depuis `file://` ou un autre domaine, ils renvoient une erreur 403.
→ Le seul moyen fiable = héberger le fichier localement.

## Comment obtenir le fichier

### Option A — myinstants (manuel, ~10s)

1. Va sur [myinstants.com — Can you feel my heart Gigachad](https://www.myinstants.com/en/instant/can-you-feel-my-heart-gigachad-54290/)
2. Clic droit sur le bouton de lecture → **Inspecter**
3. Copie l'URL du `.mp3` (bouton *Download* visible)
4. Renomme le fichier téléchargé en `gigachad.mp3` et place-le dans ce dossier

### Option B — Pixabay (libre de droits)

1. [pixabay.com/music/search/gigachad](https://pixabay.com/music/search/gigachad/) → choisis une version
2. Télécharge, renomme en `gigachad.mp3`, place-le ici

### Option C — yt-dlp (si tu as la ligne de commande)

```bash
yt-dlp -x --audio-format mp3 -o gigachad.mp3 \
  "https://www.youtube.com/watch?v=wbsLVwBwN-s"
```

## Vérifier

Une fois le fichier en place, recharge `index.html` dans ton navigateur
et clique sur la photo de Sofiane. Si ça ne joue pas, ouvre la console
du navigateur (F12) : le message d'erreur est loggé en clair.

## Alternative

Si tu ne veux pas de son, laisse ce dossier vide — l'animation Gigachad
+ la bulle meme continueront de fonctionner, seul le son sera absent
(et une ligne dans la console console.log, sans erreur visible).
