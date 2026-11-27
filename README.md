# Sentinelles du Sahel — contrôle à distance

- `etat.json` : état lu par le jeu (maintenance, mises à jour, annonces). Modifié depuis le panneau.
- Panneau de commande : https://chamssat.github.io/sentinelles-controle/
- Les APK du jeu sont dans les *Releases* de ce dépôt.

## Dépannage

- **« Liste indisponible (Failed to fetch) »** : le projet Supabase gratuit se met en pause après une semaine
  sans activité, et son adresse disparaît du DNS (le navigateur dit « Failed to fetch »). Les données sont
  conservées. Ouvrir https://supabase.com/dashboard/project/vfodwtswrjixxcyknggr, cliquer **Restore project**,
  attendre une minute, puis recharger le panneau.
- **« Code du panneau refusé »** : le code secret a changé. Le code actuel est dans
  `~/.config/sentinelles-du-sahel/code_panneau.txt` (machine du développeur).
