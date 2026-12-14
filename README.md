# QCC real site (qccbakedoperations.github.io)

One GitHub Pages user-site repo: qccbakedoperations/qccbakedoperations.github.io, branch main, root folder.

| Path on the site | App | Files here |
|---|---|---|
| https://qccbakedoperations.github.io/ | QCC Apps home page (hub, REAL) | index.html, manifest.json, sw.js, icon-192.png, icon-512.png |
| https://qccbakedoperations.github.io/core/ | QCC Core staff list (REAL) | core/* |
| https://qccbakedoperations.github.io/vouchers/ | QCC Vouchers (REAL) | vouchers/* |

Backends (Google Apps Script):
- Core: https://script.google.com/macros/s/AKfycbxQUw9BD_jSmG05yiZOvmHrknQkf_J4_GRNAdpzFObQS4Wnz46HPVMzefnl2mCnUVY/exec
- Vouchers: https://script.google.com/macros/s/AKfycbx-aaV8vp5znYboQ6N3vo6mxIfCQzo6B226FLZo1zP7UiBW4z9d5uRapmB8St-rM03Bdg/exec

Login is shared between the three pages through localStorage key qcc_session (v2, env real),
because they are on the same site. Log in once and the others open without asking again.

.nojekyll stops GitHub Pages from running Jekyll on the files.

## Upload
1. Upload everything in this folder (including .nojekyll, core/ and vouchers/) to the repo root.
2. Repo Settings -> Pages: deploy from branch main, folder / (root).
3. Wait for the Pages build, then open the three links above and check the ID pad appears.

## Rebuild from source
- hub: cd /workspace/hub && node src/build.js (real links are in src/config.json, set with src/set-real-url.js)
- Core: cd /workspace/core && node src/build.js (real Core link in src/real-api-url.txt)
- Vouchers: cd /workspace/voucher && node src/build.js (real voucher link in src/real-api-url.txt, real Core link in src/real-core-url.txt)
Then copy the files again as above.
