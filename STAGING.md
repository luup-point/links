# Staging festival links

Only deploy the staging directory to the dedicated site. Leave the GitHub Pages CNAME and the production download pages unchanged.

```sh
firebase deploy --project luup-staging-d0765 --only hosting:luup-staging-links
```

Use https://luup-staging-links.web.app directly. Firebase manages DNS and HTTPS.
Check both files in /.well-known/ over HTTPS on this Firebase hostname. Each must return 200 and application/json without redirects. Compare the full SHA-256 list in assetlinks.json with the staging Play app signing certificates before testing. Include the current classical, post-quantum and previous classical certificates. Exclude the upload key. Use the iOS staging application identifier from the signed profile.

Open a shared /festival/<event-id> link from Messages on a device with LUUP Staging installed. Without the app, the fallback explains tester access. After installation, tap the link again.
