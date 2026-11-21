# Questarr store for ZimaOS

Third-party [ZimaOS](https://www.zimaos.com) app store for [Questarr](https://github.com/Doezer/Questarr),
the self-hosted video game manager inspired by the *Arr apps.

## Add the store to ZimaOS

Import this source link in the ZimaOS app store:

```
https://cdn.jsdelivr.net/gh/Doezer/questarr-zimaos-store@gh-pages/store.json
```

Then open the store, pick **Questarr** and install it. The web interface is on port 5000; the first account
created becomes the administrator.

## Maintaining

- The app source is `Apps/Questarr/docker-compose.yml`. On each Questarr release, update the image tag and
  `x-casaos.version` (and `update_at`).
- Pushing to `main` builds the store with the official
  [`IceWhaleTech/build-appstore-action`](https://github.com/IceWhaleTech/build-appstore-action) and publishes
  `dist/` to the `gh-pages` branch. Pull requests only validate the build.
- The same app is also proposed to the official ZimaOS store.
