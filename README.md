# Mirage Wallpapers

Wallpapers for the Mirage launcher. The app downloads them on demand, so they don't add to the app's size.

- `wallpapers.json`: the list the app reads. Paths are relative to `baseUrl`.
- `full/`: full-size wallpapers, 1440×3200 WebP.
- `thumbs/`: 360×800 WebP previews for the picker.

## Adding a wallpaper

1. Put the full image in `full/<id>.webp` and the preview in `thumbs/<id>.webp`.
2. Add an entry to `wallpapers.json`.
3. Push to `main`. jsDelivr caches files for up to 12 hours; purge with
   `https://purge.jsdelivr.net/gh/codeylalit/mirage-wallpapers@main/wallpapers.json`.
