# Tradeloft — legal documents

Public hosting for Tradeloft's Privacy Policy, Terms of Service and Child
Safety Standards. These are the URLs referenced from the Google Play Console.

| Document | URL |
|---|---|
| Privacy Policy | https://theyonaz.github.io/cardonomer-legal/privacy.html |
| Terms of Service | https://theyonaz.github.io/cardonomer-legal/terms.html |
| Child Safety Standards | https://theyonaz.github.io/cardonomer-legal/child-safety.html |

## Why this is a separate repository

Google Play will not accept a Data safety declaration without a reachable
privacy policy URL. Hosting these pages here rather than in the application
means the URLs stay live independently of whether the app itself is deployed —
and GitHub Pages is only available on public repositories for free accounts,
while the application source is private.

## Do not edit these files by hand

`privacy.html` and `terms.html` are **generated** from
`react-app/src/legal/legalContent.js` in the main Tradeloft repository, which
is the single source of truth. The text a user reads inside the app and the text
published here must be identical, because Play compares a Data safety
declaration against the policy it is written from.

To change the privacy policy or the terms:

1. Edit `legalContent.js` in the app repository, and bump `VERSION` there and
   `CURRENT_POLICY_VERSION` in `server/legal/policy.js` together.
2. Re-run the page generator from a checkout of the app repository:

   ```
   node scripts/generate-legal-pages.mjs /path/to/cardonomer-legal
   ```

3. Commit the regenerated HTML here.

`child-safety.html` originates here and has no in-app counterpart.

## Not lawyer-reviewed

These documents were drafted from the application's actual data flows rather
than from a template, so they describe what the code really does. They have not
been reviewed by counsel.
