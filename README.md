# spendable-legal

The public Privacy Policy, Terms of Use and Support pages for the
**Spendable** iOS app, served with GitHub Pages.

| Page | URL | Used by |
|---|---|---|
| Privacy Policy | `/privacy/` | App Store Connect → App Privacy → Privacy Policy URL, and the in-app paywall |
| Terms of Use | `/terms/` | The in-app paywall, and the App Store description (Guideline 3.1.2(c)) |
| Support | `/support/` | App Store Connect → version page → Support URL |

These URLs are compiled into the app in `constants/legal.ts` — if a path
changes here, change it there too, in the same release. The paywall links to all
three before purchase, and a dead link is itself grounds for rejection.
