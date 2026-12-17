# Staging festival links

Only deploy the staging directory to the dedicated site. Leave the GitHub Pages CNAME and the production download pages unchanged.

```sh
firebase deploy --project luup-staging-d0765 --only hosting:luup-staging-links
```

Point staging-links.luuppoint.com at luup-staging-links.web.app using a CNAME.
Check both files in /.well-known/ over HTTPS on the custom domain. Each must return 200 and application/json without redirects. Compare the Android digest with the staging Play app signing certificate before testing. Use the iOS staging application identifier from the signed profile.

Open a shared /festival/<event-id> link from Messages on a device with LUUP Staging installed. Without the app, the fallback explains tester access. After installation, tap the link again.
