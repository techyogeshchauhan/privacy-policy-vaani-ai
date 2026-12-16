# privacy-policy-vaani-ai

The privacy policy and help & support website for **Vaani AI**, a speaking aid
developed and managed by Ved Trust Foundation.

| Page | File |
|---|---|
| Home | `index.html` |
| Privacy policy | `privacy.html` |
| Help & support, including how to delete your data | `support.html` |

Once GitHub Pages is turned on for this repository, the pages are published at
https://techyogeshchauhan.github.io/privacy-policy-vaani-ai/.

## Updating the pages

The HTML pages are generated from the app's own text, so the website and the
app always say the same thing. Do not edit `index.html`, `privacy.html`,
`support.html` or `favicon.svg` by hand. The logo in the page header and
`favicon.svg` come from the app's `lib/core/brand/vaani_logo.dart`.

1. In the Vaani AI app repository, change `lib/core/legal/legal_content.dart`.
2. From the app repository, run:

   ```
   dart run tool/build_legal_pages.dart ../privacy-policy-vaani-ai
   ```

3. Commit and push the changed pages here.

`styles.css` is edited here directly. It follows the app's light theme. The
PNG icons (`favicon-32.png` for older browsers, `apple-touch-icon.png` for
phones' home screens) are images of the same logo; replace them if the logo
changes.

Contact: contact@vedtrust.org
