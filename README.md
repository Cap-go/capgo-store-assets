# Capgo store assets

App Store and Google Play screenshots and marketing images for the Capgo app.
They live here so cloning [Cap-go/capgo.app](https://github.com/Cap-go/capgo.app)
stays light.

capgo.app links this repository as a git submodule at `fastlane/store-assets`.
A normal clone does not download it. To fetch it:

```sh
git submodule update --init --depth 1 fastlane/store-assets
```

## Layout

- `screenshots/en-US/`: App Store screenshots (fastlane `deliver`).
- `metadata/android/en-US/images/`: Google Play screenshots, icon and feature graphic (fastlane `supply`).
- `app-store-assets/`: product page and search creatives.
- `marketing/`: README banner, social card, Stripe plan images and the CLI encryption diagram.

## Updating

1. In capgo.app, run `bun scripts/generate-app-store-screenshots.ts`. It writes into `fastlane/store-assets/`.
2. Commit and push the changes in `fastlane/store-assets` (this repository).
3. Commit the updated submodule pointer in capgo.app.

Use fictional data only. This repository is public.
