# themcventuregroup.com

The public website of **MC Venture Group LLC**, built to meet Apple's requirements for an Apple Developer Program organization account and for App Store listings.

Plain HTML and CSS: no build step, no scripts, no external fonts. GitHub Pages serves it straight from the `main` branch.

## Pages

| Page | URL | Use it for |
| --- | --- | --- |
| Home | https://themcventuregroup.com/ | Developer enrollment website, App Store Connect **Marketing URL** |
| Support | https://themcventuregroup.com/support/ | App Store Connect **Support URL** (required) |
| Privacy Policy | https://themcventuregroup.com/privacy/ | App Store Connect **Privacy Policy URL** (required), and the in-app privacy link |
| Terms of Use | https://themcventuregroup.com/terms/ | Optional link in the app and store description |

## What Apple asks for, and where this site covers it

| Apple requirement | Source | Covered by |
| --- | --- | --- |
| Organization website is "publicly available and functional", its domain is "associated with your organization", and it is not a social page, registrar page or a site with "minimal content" | [Program enrollment help](https://developer.apple.com/help/account/membership/program-enrollment/) | Home page names MC Venture Group LLC, its work, its promises to players and its contact details |
| Work email on the organization's domain | Same page | ben@themcventuregroup.com (Zoho mail on this domain) |
| Support URL that leads to "actual contact information" and "an easy way to contact you" | [App information reference](https://developer.apple.com/help/app-store-connect/reference/app-information/app-information), [Guideline 1.5](https://developer.apple.com/app-store/review/guidelines/#developer-information) | Support page |
| Privacy policy that says what data is collected, how, and every use; that third parties give equal protection; retention and deletion; how to revoke consent and request deletion | [Guideline 5.1.1(i)](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage) | Privacy Policy, sections 3 to 9 |
| Account deletion inside the app, if the app has accounts | Guideline 5.1.1(v) | Privacy Policy section 8 and Support FAQ (the app must also offer it) |
| License agreement | [Custom license agreement help](https://developer.apple.com/help/app-store-connect/manage-app-information/provide-a-custom-license-agreement) | Apple's standard EULA applies by default; Terms of Use point to it |

## Hosting and DNS

GitHub Pages serves this repo at the custom domain in `CNAME`. The domain's DNS is on Cloudflare. Email runs on Zoho, so leave the MX and TXT records alone.

Add these records in Cloudflare (**DNS > Records**), each with the proxy turned **off** (grey cloud, "DNS only") so GitHub can issue the HTTPS certificate:

| Type | Name | Content |
| --- | --- | --- |
| A | `@` | 185.199.108.153 |
| A | `@` | 185.199.109.153 |
| A | `@` | 185.199.110.153 |
| A | `@` | 185.199.111.153 |
| AAAA | `@` | 2606:50c0:8000::153 |
| AAAA | `@` | 2606:50c0:8001::153 |
| AAAA | `@` | 2606:50c0:8002::153 |
| AAAA | `@` | 2606:50c0:8003::153 |
| CNAME | `www` | gh0stmahn-ai.github.io |

Then in the repo's **Settings > Pages**, wait for the DNS check to pass and tick **Enforce HTTPS**. To guard the domain against takeover, also verify it under your GitHub account's **Settings > Pages > Add a domain** (it gives one TXT record to add in Cloudflare).

Make sure no Cloudflare Access policy covers this domain: Apple's reviewers must reach the site without signing in.

## Editing

Each page is one HTML file (`index.html`, `support/index.html`, `privacy/index.html`, `terms/index.html`) sharing `assets/site.css`. Edit, commit, push to `main`, and GitHub Pages publishes within a minute or two. When you change the Privacy Policy or Terms, update the "Effective and last updated" date at the top of that page and the dates in `sitemap.xml`.

## Before the first app goes to review

- [ ] Add the app to the home page once its name is final (the site does not name it yet on purpose).
- [ ] Check the Privacy Policy against what the shipping app really does. It is written for the planned features (optional Apple or Google sign-in, cloud saves, in-app purchases, AdMob ads behind the tracking prompt, analytics, crash reports, age range check). Remove anything the app does not do and add anything it does.
- [ ] Make the App Store Connect **App Privacy** answers match the policy.
- [ ] Make sure the app has: a link to the Privacy Policy, **Restore Purchases**, **Delete account** (if accounts exist), personalized ads off for players known to be children, and a consent prompt for ads in the EEA, UK and Switzerland. The policy promises these.
- [ ] If the app shows AdMob ads, add `app-ads.txt` at the site root with the publisher line from AdMob, and set this site as the developer website on the store listing.
- [ ] For universal links, add `.well-known/apple-app-site-association` (the `.nojekyll` file is already here so GitHub Pages serves the `.well-known` folder).
- [ ] Have a lawyer review the Privacy Policy and Terms of Use, including the governing-law clause.
