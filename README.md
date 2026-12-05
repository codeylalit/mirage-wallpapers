# Mirage Wallpapers

Wallpapers for the Mirage launcher. The app downloads them on demand, so they don't add to the app's size.

- `wallpapers.json`: the list the app reads. Paths are relative to `baseUrl`.
- `full/`: full-size wallpapers, 1440×3200 WebP, with a small Mirage logo.
- `thumbs/`: 360×800 WebP previews for the picker.

## Sources

Every photo is public domain or CC0, so no credit is required. Sources are listed here anyway.

| Wallpaper | License | Author | Original |
|---|---|---|---|
| Dune Ripples | Public domain | Great Sand Dunes National Park and Preserve | [source](https://commons.wikimedia.org/wiki/File:Milky_Way_over_Dune_Ripples_(51834877328).jpg) |
| Comet Dunes | Public domain | Great Sand Dunes National Park and Preserve | [source](https://commons.wikimedia.org/wiki/File:Comet-Tsuchinshan-ATLAS_over_Dune_Summits_(54071774439).jpg) |
| Galactic Ridge | Public domain | Great Sand Dunes National Park and Preserve | [source](https://commons.wikimedia.org/wiki/File:Milky_Way_over_a_Dune_Ridge_(53908885943).jpg) |
| White Sands | CC0 | Doug Gates mcgrue | [source](https://commons.wikimedia.org/wiki/File:Sunset_in_White_Sands_National_Monument_(Unsplash).jpg) |
| Desert Skies | CC0 | Jared Evans chromogenic | [source](https://commons.wikimedia.org/wiki/File:Desert_Skies_(Unsplash).jpg) |
| Fiery Sunset | Public domain | NPS Photo | [source](https://commons.wikimedia.org/wiki/File:Fiery_Sunset_(fc23769a-155d-451f-6730-d0c4f7a8fd04).JPG) |
| Aurora | Public domain | Denali National Park and Preserve | [source](https://commons.wikimedia.org/wiki/File:Aurora_Borealis_Over_Mount_Fellows_(7957742884).jpg) |
| Stone Arch | Public domain | Arches National Park | [source](https://commons.wikimedia.org/wiki/File:Milky_Way_over_Turret_Arch_(9642135158).jpg) |
| Joshua Night | Public domain | Joshua Tree National Park | [source](https://commons.wikimedia.org/wiki/File:Joshua_tree_at_Night_(53433006777).jpg) |
| Desert Galaxy | Public domain | Joshua Tree National Park | [source](https://commons.wikimedia.org/wiki/File:Milky_Way_through_a_Joshua_Tree_(36773577222).jpg) |
| Cholla Glow | Public domain | Joshua Tree National Park | [source](https://commons.wikimedia.org/wiki/File:Teddy_Bear_Cholla_and_the_Milky_Way_(53433933301).jpg) |
| Venus Rising | Public domain | Great Sand Dunes National Park and Preserve | [source](https://commons.wikimedia.org/wiki/File:Venus_Over_Dunes_(39916414910).jpg) |

## Adding a wallpaper

1. Use only public-domain or CC0 images. Unsplash, Pexels and Pixabay licenses don't allow redistribution in wallpaper apps.
2. Put the full image in `full/<id>.webp` and the preview in `thumbs/<id>.webp`.
3. Add an entry to `wallpapers.json`.
4. Push to `main`. jsDelivr caches files for up to 12 hours; purge with
   `https://purge.jsdelivr.net/gh/codeylalit/mirage-wallpapers@main/wallpapers.json`.
