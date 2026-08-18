# Akasha OS — CoreELEC (Amlogic)

> Portage d'Akasha OS pour les box Amlogic (S905X3, S905X4, ...) sous CoreELEC.

## Statut

**Repo initialisé, en attente du plan de portage détaillé.**

Ce repo accueillera le portage de la distribution [`akasha-os`](https://github.com/jeremiejt38/akasha-os)
(LibreELEC, Raspberry Pi/x86/Rockchip) vers CoreELEC, pour les box Amlogic. LibreELEC et CoreELEC sont
deux écosystèmes de build distincts (structure de projet, DTB, process de patch différents), d'où un
repo séparé plutôt qu'une branche du repo principal.

Chaque repo garde son propre pipeline GitHub Actions, mais partage la même identité produit que
`akasha-os` : skin Arctic Horizon 2, branding Akasha, config Kodi, liste d'addons (Plex/Jellyfin/YouTube
Music), logique CEC.

## Prochaines étapes

En attente d'un plan de portage détaillé (matrice de devices ciblés, roadmap par phases). Voir
[`jeremiejt38/akasha-os`](https://github.com/jeremiejt38/akasha-os) pour le projet de référence
(LibreELEC) et sa documentation (`docs/`).

## Développement

Ce repo suit le [Kit Standards Projet (KSP)](https://github.com/jeremiejt38/KSP) : Conventional
Commits, branches courtes, Release Please pour les versions, `main` stable.
