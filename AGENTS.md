# Akasha OS CoreELEC — Development Guidelines

- Suit le [Kit Standards Projet (KSP)](https://github.com/jeremiejt38/KSP) : `main` stable, branches
  courtes (`feature/*`, `fix/*`, `docs/*`, `chore/*`, `refactor/*`, `test/*`), Conventional Commits,
  Release Please pour les versions annotées `vX.Y.Z`.
- Ce repo est actuellement **en attente d'un plan de portage détaillé** (voir `README.md`). Ne pas
  démarrer de développement effectif (structure de build CoreELEC, patchs de skin, addons) avant que
  ce plan soit fourni et validé.
- Identité produit partagée avec [`jeremiejt38/akasha-os`](https://github.com/jeremiejt38/akasha-os)
  (LibreELEC, projet de référence) : skin Arctic Horizon 2, branding Akasha, config Kodi, addons
  (Plex/Jellyfin/YouTube Music), logique CEC — à revalider pour l'écosystème CoreELEC/Amlogic une fois
  le portage démarré.
- Jamais de secrets, d'IP ou de mots de passe de device en dur dans le repo (public).
