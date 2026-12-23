# smalltoolworks-site

Static website for **SmallToolWorks**. Pure HTML + CSS + a small amount of
vanilla JavaScript. No build step and no npm. `/go/<app>` is a Cloudflare
Pages Function: it sends each visitor to the App Store product page for their
own country, so the link is not hard-coded to one storefront.

## Deploying to Cloudflare Pages

This folder maps 1:1 onto the repository root. Upload its contents so that
`index.html` sits at the top level of the repo.

In Cloudflare Pages the project should be:

| Setting | Value |
|---|---|
| Framework preset | None |
| Build command | *(leave empty)* |
| Build output directory | `.` |
| Production branch | `main` |

Then:

```
git commit -am "Update site" && git push
```

Cloudflare Pages redeploys automatically. Nothing to run manually afterwards.

## Paths

All internal links are root-relative (`/products/omnipdf/`), and the CSS/JS are
loaded from `/assets/`. This means the site works unchanged when deployed from
the repository root at the apex domain. It will **not** work if you preview it
from a subdirectory on a local file server — use a local static server rooted at
this folder instead:

```bash
cd smalltoolworks-site
python3 -m http.server 8000
# then open http://localhost:8000
```

## Structure

```
index.html                Home
products/index.html       All apps
products/omnipdf/         OmniPDF
products/seeclear/        SeeClear
products/sizefixer/       SizeFixer
products/nativeid/        NativeID
support/index.html        Support
privacy/index.html        Privacy policy index
privacy/omnipdf/          OmniPDF privacy policy
privacy/seeclear/         SeeClear privacy policy
privacy/sizefixer/        SizeFixer privacy policy
privacy/nativeid/         NativeID privacy policy
about/index.html          About
404.html                  Not found page
assets/css/styles.css     All styling (single file, design tokens at the top)
assets/js/site.js         Mobile nav toggle only
assets/images/favicon.svg Favicon
robots.txt
sitemap.xml
```

Static files only; app icons are optimized local assets. Zero dependencies.

## Verification — 6 October 2026

- Parsed all 86 HTML files: structure and internal links/assets/anchors passed.
- All 85 public content pages have canonical, SEO and Open Graph metadata,
  reciprocal language alternatives and sitemap entries.
- Checked 24 localized pages at 375 px across Simplified Chinese, Traditional
  Chinese, Japanese and Spanish: no visible text/control horizontal overflow
  or failed images in the inspected pages.
- Checked Spanish product index at 820 px and Chinese home at desktop size.
- Clicked language switch on NativeID: Chinese to Japanese preserves the route.
- Japanese mobile menu opens and closes with Escape.

These are static and local browser checks, not a deployed Cloudflare audit or
independent native-speaker review. App Store storefront routing remains
controlled by Apple.

## Product content — updated 11 October 2026

OmniPDF is positioned as batch PDF processing and reusable multi-step workflows,
with a complete toolkit and optional inspection. Processing and previews are
available in the app; exporting or sharing processed results requires in-app
purchase. Plans in current code include export credits, monthly, yearly and
lifetime access. Do not advertise an all-free or ad-supported model.

Sources: OmniPDF README, HomeView/HomeIntent, SubscriptionStore and the
10 October 2026 App Store metadata under AppStoreMetadata. Prices are not
hard-coded on the website. All five language versions, related cards, support,
About and privacy copy follow this model.

Country-aware `/go/<app>` Cloudflare Pages Functions are intentional and
approved. The site has no database or user accounts. Availability still depends
on each app and the visitor's App Store account; do not promise worldwide access.
Website privacy copy describes the country-based redirect.

Support and privacy share `rtx3070757@gmail.com`. Real product screenshots will
be added when supplied; no invented screenshots or empty placeholders are used.

## Consistency check

Because each app has its own privacy policy, the same facts must be stated the
same way in six places: the shipped app, the App Store listing, the ASC privacy
answers, `PrivacyInfo.xcprivacy`, the app's own privacy policy page here, and
what this site claims.

Specific claims made across the site, to keep aligned:

- **SeeClear** — red-green and blue-yellow color naming is always free; not a
  medical device; on-device processing.
- **SizeFixer** — redaction uses on-device detection; no image or face data
  uploaded; on-device processing.
- **NativeID** — prepares photos to size and layout requirements only; does not
  create, issue, reproduce or modify identity documents.
- **OmniPDF** — batch processing and reusable workflows; local document
  processing; exports/sharing unlocked by in-app purchase; no in-app ads.

## Adding a page

1. Create the folder and `index.html` (using `/products/xyz/` style paths so
   there is always an `index.html` — that is what makes trailing-slash URLs work
   on Cloudflare Pages).
2. Copy the `<head>` block from a similar page: `<title>`, meta description,
   canonical, Open Graph, favicon link, stylesheet.
3. Add the entry to `sitemap.xml`.
4. Link it from the footer of every page, which currently lists all products,
   About, Support and Privacy.

## Design tokens

All colours, spacing, radii, shadows and the font stack live as CSS custom
properties at the top of `assets/css/styles.css`. To restyle the site, change
those variables — you should not need to touch individual components.

Dark mode is intentionally not shipped. The brief calls for a light, neutral,
Apple-platform feel; adding a dark theme is a separate job and would need its own
pass over contrast in both themes.
## Expandable catalogue

Products are grouped by task, without a fixed public app count. RentLog,
LumaChoice, StillTap and CareerShot have product pages and direct links to their
published GitHub policies. All listed apps use verified Apple listing IDs.
Lucky Color Calendar (ColorAlmanac in URLs and code) has a product page and a
hosted privacy policy and, since 2 December 2026, a verified App Store listing
(`/go/coloralmanac`). The catalogue excludes
FileReady and the Beijing residency app as requested. Planned ad-supported photo utility and ID-photo variants are
not presented as released apps; add their final names, policies and listings
when ready.

## App Store link regions

On 6 October 2026, seven China mainland listing URLs were verified to resolve
to their matching app IDs. Regionless and US links redirected to China Today
from the current network. The site uses explicit CN listing URLs for those apps.
RentLog returns 404 in CN; its US link is labelled and its regional limitation
is disclosed. Storefront routing and installation depend on Apple and account region.

## Languages

English stays at `/`; Simplified Chinese at `/zh-cn/`, Traditional Chinese at
`/zh-tw/`, Japanese at `/ja/`, and Spanish at `/es/`. Each language has all
public content routes, with translated static HTML, shared local assets,
same-page language links, canonical URLs and reciprocal hreflang metadata.
Sitemap includes every localized page and its language alternatives. No
translation script, external service or build step is required in production.

All eight app policies are hosted in full under `/privacy/<app>/` and the
localized privacy routes. Existing published translations are preserved, with
current storage, analytics and purchase clarifications for the first four apps.
NativeID and RentLog have no published Japanese policy; those routes explicitly
show the complete English text. Original GitHub URLs remain reference links. Storefront choices are explicit and independent of language;
US and China mainland links are labelled on localized product pages.

When adding an app, add its product page to every supported language, update
the cards, support and privacy links, and add reciprocal language links and
sitemap entries. Never advertise a fixed total number of apps.

Privacy-source imports must match the complete language heading exactly. Do not
select Simplified Chinese with a substring such as `中文`, because that also
matches `繁體中文`. Check reader-facing text and metadata for script mixing,
while preserving the native labels in the language selector.

## PressPDFly — 12 October 2026

Product and full privacy pages exist in all five website languages. The product
uses current single-export and lifetime purchases, not the alternate free/ad
metadata. Source: PressPDFly Store.swift, Analytics and current metadata folder.
Public Apple lookup for App ID 6819921721 returned no listing; the local ASC
plan records PREPARE_FOR_SUBMISSION. Website cards therefore say coming soon
and link to product details, with no download button until availability is
confirmed. Add the App Store route and button after release.

## JoinSplit PDF — 14 October 2026

Added product, support and privacy entries in all five website languages. Uses the current merge/split/organize features and successful-export credit model, with on-device files and optional saved task copies. The app is marked Coming soon until released; no public download button is shown yet. Country-aware routing /go/joinsplitpdf is configured with verified ASC app ID 6821798461 for launch.

Approved iPhone and actual iPad screenshot artwork is provided as local optimized WebP assets. Privacy copy reflects JoinSplit PDF’s EU Aptabase usage analytics, without advertising attribution. The older .workbuddy rich-page generator predates these additions; do not run it across the current site without migrating current content.

## JoinSplit PDF — 16 October 2026

Updated all five languages from Coming soon to Available now on home, product list and product detail pages. Product pages now offer an App Store download button through the existing country-aware /go/joinsplitpdf route (App ID 6821798461).

## SeeClear — version 1.49 preparation, 17 October 2026

Updated the five localized product, support and privacy pages for the non-renewing
1-Day Pass. It grants all Pro features for 24 hours from the verified purchase time;
restore does not restart the period. Pricing is taken from the app, not hard-coded.
Version-scoped wording does not claim that 1.49 has already shipped.

Replaced the migrated policy plus supplements with one current policy per language.
Calibration types/results/settings are excluded from analytics. Disclosed SDK metadata,
seconds, technical friction events, Apple attribution, retention and local storage.
Version 1.49 contains no AdMob SDK or third-party ads; advertising is deferred to version 1.50.
Source of truth: Eyen/SeeClear-Privacy-Policy.md and Eyen/docs/analytics-policy.md.
The existing app-ads.txt and all other app pages were preserved. These are local
preparation changes, not proof of deployment or App Store release.

## PixDim — 18 October 2026

Added product and full privacy pages in all five site languages, iPhone/iPad screenshot galleries, home/catalogue cards, support entries and localized footer links. PixDim is marked Coming soon; no public download button is shown. ASC app ID: 6822711253.

Images are processed locally; limited Aptabase EU analytics are disclosed in the privacy policy. Editing and preview are free; export uses a consumable single-result purchase or a non-consumable lifetime purchase. Prices are displayed in the app. Privacy disclosures cover permissions, local purchase records and result fingerprints, retention, Apple payments and support email. The existing developer support address is reused: rtx3070757@gmail.com. Terms use Apple’s standard EULA.

Prepared locally only; deployment and live URL availability must be verified separately.

## PixDim analytics — 18 October 2026

PixDim now integrates Aptabase EU for fixed operation and purchase outcome events. Updated all five PixDim privacy policies, product summaries and privacy index entries to disclose the SDK metadata, daily pseudonymous region derivation, retention and absence of a dedicated opt-out switch. No images, names, paths, image settings or transaction IDs are sent. No advertising SDK or attribution is added. Existing compact galleries and unrelated app content are preserved.

## MerchPic — 23 October 2026

Added product, support and privacy entries in all five website languages. MerchPic prepares real product photos on the device for Amazon, Shopify, Etsy, eBay, TikTok Shop, and a general preset, then exports JPEG sets. Photos are not uploaded. The current app has no account, no ads, and no in-app purchase. It is marked Coming soon; no public download button is shown because there is no verified App Store listing yet. Presets are described as preparation checks, not marketplace approval. Support uses rtx3070757@gmail.com. No screenshot gallery is included.

## PixDim — available 23 October 2026

Public Apple lookup for App ID 6822711253 returned the US listing PixDim: Resize & Compress. Updated all five languages from Coming soon to available on the home cards, product list and product pages. Product pages link to the country-aware /go/pixdim route. The China mainland lookup returned no listing, so visitors reported in mainland China are sent to the US listing; installation still depends on the Apple Account region.

## JobPacket — added 25 October 2026

JobPacket is a field-service job record for iPhone and iPad: photos by stage,
work performed, parts, issues, customer sign-off, then a frozen packet version
and a client PDF. It is listed as coming soon; there is no App Store listing
yet, so the page has no store button.

Facts that must stay identical across the app, the App Store listing, the ASC
privacy answers, `PrivacyInfo.xcprivacy`, the privacy page here and Support:

- Records, photos, audio, signatures and PDFs are stored on the device. No
  account, no cloud photo storage, no advertising, no tracking.
- The first two finalized Job Packets are free; Pro is a monthly/yearly
  subscription or a lifetime purchase handled by the App Store.
- Limited analytics go to Aptabase in the EU region (the key starts with
  `A-EU-`): fixed event categories and small count buckets only. No customer
  names, addresses, photo content, captions, notes, signatures or free text.
- Speech recognition and the optional writing help run on the device.
- Location is optional and only reaches the PDF when "Include location in
  report" is enabled.

Pages: `products/jobpacket/` and `privacy/jobpacket/` exist in English plus the
four localized trees. Support section anchor: `/support/#jobpacket`.

## PressPDFly — available 26 October 2026

Public Apple lookup for App ID 6819921721 returned the US listing
PressPDFly: PDF Compressor, version 1.01, released 25 October 2026.
Updated all five languages from Coming soon to available on the home cards,
product list and product pages. Product pages link to the country-aware
/go/presspdfly route. The China mainland lookup returned no listing, so
visitors reported in mainland China are sent to the US listing; installation
still depends on the Apple Account region.

## Portuguese (Brazil) — partial, added 26 October 2026

`/pt-br/products/jobpacket/` and `/pt-br/privacy/jobpacket/` are translated so the
pt-BR App Store listing can point at a Portuguese privacy policy. The rest of the
site has no Portuguese pages yet, so the pt-BR pages link back to English
products, support and about pages, and other languages' pages do not show a
Portuguese link. Extend app by app when translations are ready: add the page, the
`hreflang="pt-BR"` alternate and the `Português` language-bar entry.

## ScanVela — added 18 November 2026

ScanVela turns photos, scans and long screenshots into tidy PDFs: camera scan with automatic edge detection, photo/PDF import, page organizing with 1/2/4-up layouts, on-device book page flattening (CoreML), export as PDF / per-page images / one long stitched image, and target-size compression. Free tier: scanning, arranging and 200 DPI export with no watermark and no page limits — PDF export is never charged per page. Pro adds 300 DPI print-grade export and password-protected PDFs, unlocked with a single Pro export (consumable credit) or a one-time lifetime purchase; no subscription. Prices are shown in the app.

Privacy facts: everything happens on device; no account, no advertising, no analytics, no tracking; PrivacyInfo.xcprivacy declares no collected data types. Purchases run through Apple (StoreKit 2); unused export credits are stored in the device Keychain and survive reinstall. Support: rtx3070757@gmail.com.

Marked Coming soon: ASC app ID 6835025776 exists with state MISSING_METADATA and no public App Store listing, so pages show no download button. The country-aware /go/scanvela route is configured with that ASC app ID for launch. Product and privacy pages exist in all five site languages plus pt-BR product/privacy pages. Home cards, catalogue cards, support entries, privacy index, footers on all pages, sitemap and reciprocal hreflang were updated. While adding the entries, the malformed jobpacket hreflang URLs in the sitemap (missing slash after the domain) were repaired. Facts source: ScanVela source code (PurchaseStore.swift, CreditWallet.swift, PrivacyInfo.xcprivacy, project.pbxproj) and ASC records.

## JobPacket — available 28 November 2026

Public Apple lookup for App ID 6811745343 returned the US listing
**JobPacket: Quotes & Invoices**, version 1.0, released 25 November 2026, free
with in-app purchase, category Utilities. The store name now covers quotes and
invoices, so all six site languages were rewritten rather than just flipped from
Coming soon: the product pages describe quoting on site, documenting the work,
invoices and part payments with a PDF receipt for each, the photo report with
frozen versions, search of earlier visits, and backup / job-file handover.

Free tier and Pro wording follows the listing, not the earlier placeholder:
recording work, completing jobs, previewing documents, recording payments and
sharing individual payment receipts are free; Pro unlocks exporting, sharing and
printing quote, work report and invoice PDFs, and previously exported PDFs remain
available after Pro expires. Weekly, monthly and yearly subscriptions plus a
one-time lifetime purchase exist; monthly and yearly offer a 7-day trial to
eligible customers. The old "first two finalized Job Packets are free" card copy
was removed everywhere because it no longer matches the app.

Store routing: only the US territory is available in ASC
(`appAvailabilityV2` reports `USA` available and `CANNOT_SELL` elsewhere, and the
iTunes lookup returns a result only for `country=us`). `/go/jobpacket` therefore
uses `usOnly: true` in `functions/go/store.js`, which sends every visitor to the
single US listing instead of a per-country path that would 404. Each product page
carries a one-line note that the launch listing is on the United States store.

Privacy pages needed no content change: `privacy/jobpacket/` was already updated
on 11 November 2026 for quotes, invoices, payment and refund records and the
diagnostics categories. Only the privacy-index summaries were widened to mention
quotes, invoices and receipts.

While updating, the sitemap's jobpacket entries were repaired: 40 `hreflang`
URLs were missing the slash after the locale (`/zh-cnproducts/…`) and 50 more in
the ScanVela block repeated the locale (`/zh-cn/zh-cn/…`). Lastmod for the twelve
JobPacket URLs is 2026-11-28.

## ColorAlmanac — added 28 November 2026

幸运色历 / ColorAlmanac is a new SmallToolWorks app for iPhone and iPad, in
development and not submitted. It is marked Coming soon with no download button;
product and privacy pages exist in all five site languages
(`products/coloralmanac/`, `privacy/coloralmanac/`), with home and catalogue
cards, a support entry (`/support/#coloralmanac`), a privacy-index entry, footer
links on every page, reciprocal hreflang and sitemap entries. There is no
`/go/coloralmanac` route and no ASC app ID yet — add both at launch.

Product facts come from `DESIGN.md` and the app source: one personal color method
active at a time (Five Elements from the birth date by default, sun sign,
birthstone, Thai weekday colors, or the double-hour color), a future-moment
lookup (three hours ahead, 08:00 tomorrow, or any date and clock time), a 2–7 day
comparison and a month view, and a camera/photo finder that reports one tier of
the user's own method. Editing the profile is always free; the continuous
almanac, month view and finder need a valid trial or Pro. `PremiumAccess.swift`
records a three-day trial from first launch in the Keychain, so reinstalling does
not restart it; Pro is monthly, yearly or lifetime via StoreKit 2.

Privacy facts, from `AlmanacAnalytics.swift`, `AlmanacStore.swift` and
`PurchaseStore.swift`: preferences (birth date, method, language) live in
UserDefaults and never leave the device; camera only while the finder is open;
photos arrive through the system picker; reminders are local notifications; no
location, microphone or contacts; Aptabase EU key `A-EU-…` receives thirteen
fixed events with enumerated properties and no birth date, colors, photos or
free text; analytics start with the app and there is no in-app analytics switch,
which the policy states plainly. The policy is dated 2026-11-28 and says it
describes the app as prepared for release.

Icon: `assets/images/coloralmanac.png` is the 1024 px AppIcon resized to 256 px,
matching the other product icons. The hero icon strip on the home page lists
every product, so ColorAlmanac was added there too, after StillTap in the
wellbeing group, in all five languages.

Product copy, 28 November 2026 (second pass): the first draft read like a
feature inventory. It was replaced with the card-first description supplied by
the owner — one card a day with its code and reasoning, five methods, the
calendar for looking ahead, the camera for reading colors nearby, a reminder at
a chosen time, then on-device work with the 72-hour trial and the three purchase
options. `72 hours` is stated instead of `3 days` because that is the wording the
owner uses; the code still records 72 hours from first launch. The dry method
table and the separate visual-style section were dropped.

## MerchPic, ScanVela, ColorAlmanac — available 2 December 2026

Public Apple lookup (US storefront) returned all three listings, so the last
Coming soon markers on the site were removed:

| App | App ID | Store name (US) | Version | First released |
|---|---|---|---|---|
| MerchPic | 6809814397 | MerchPic: Product Photo Editor | 1.02 | 8 November 2026 |
| ScanVela | 6835025776 | ScanVela: Photos to PDF | 1.0 | 1 December 2026 |
| ColorAlmanac | 6838607319 | Lucky Color Calendar | 1.0 | 30 November 2026 |

Site changes, applied by `../tools/flip_live_20261202.py`:

- Home and catalogue cards: the Coming soon eyebrow was removed in all five
  languages (25 cards), matching how every other live app is shown.
- Product pages (16: the three apps in five languages plus pt-BR ScanVela): the
  eyebrow now reads Available now / 现已上线 / 現已推出 / 配信中 / Ya disponible /
  Já disponível, and a primary App Store button was added as the first action in
  the hero row, linking to the country-aware `/go/<app>` route.
- ColorAlmanac: the sentence saying the page was published ahead of release was
  removed in all five languages.
- `functions/go/store.js`: `merchpic` and `coloralmanac` were added and
  `scanvela` now carries its US listing path. The China mainland lookup returns
  no listing for any of the three, so visitors reported in mainland China are
  sent to the US listing, like PixDim and PressPDFly; installation still depends
  on the Apple Account region.
- Sitemap `lastmod` for the sixteen product URLs is 2026-12-02. Home and
  catalogue URLs carry no lastmod, as before.

Nothing else on the pages was rewritten. Product copy already matched the
listings: MerchPic describes the single-product or lifetime unlock with no
subscription (the 23 October entry above saying "no in-app purchase" predates
that model), ScanVela's free 200 DPI tier and Pro credit/lifetime unlock, and
ColorAlmanac's 72-hour trial with monthly, yearly or one-time purchase.

Naming note: the US store name of ColorAlmanac is **Lucky Color Calendar**; the
site used the product name ColorAlmanac (幸运色历) until the rename below. The ASC
record in `~/upasc/projects/ColorAlmanac/app.json` still says
PREPARE_FOR_SUBMISSION and ScanVela's says MISSING_METADATA; both are stale.

Validation: the 26 changed HTML files are tag-balanced; 1,089 internal links on
those pages resolve; the sitemap parses as XML; `storeUrl` was checked for cn,
us, de and tw.

## ColorAlmanac renamed to its store name — 3 December 2026

The visible app name on the site now matches the App Store listing in each site
language. The URLs did not change: `/products/coloralmanac/`,
`/privacy/coloralmanac/`, `/support/#coloralmanac`, `/go/coloralmanac`, the icon
`assets/images/coloralmanac.png` and the `coloralmanac` key in
`functions/go/store.js` are all unchanged, so the links in the App Store
listing and in the app keep working.

| Site language | App Store name used | Previously shown |
|---|---|---|
| en | Lucky Color Calendar | ColorAlmanac |
| zh-cn | 幸运色日历 | 幸运色历 ColorAlmanac / 幸运色历 |
| zh-tw | 幸運色日曆 | 幸運色曆 ColorAlmanac / 幸運色曆 |
| ja | ラッキーカラーカレンダー | ColorAlmanac |
| es | Colores de la suerte al día | ColorAlmanac |
| pt-br (footers) | Calendário de Cores da Sorte | ColorAlmanac |

Store names come from the public Apple lookup for App ID 6838607319 in the us,
jp, tw, es and br storefronts. The zh-Hans name is not exposed by lookup because
the China mainland storefront has no listing; 幸运色日历 is taken from the
zh-Hans description in the ASC metadata export.

Scope: every case-sensitive `ColorAlmanac` in text nodes, `alt`, `aria-label`,
`title` and meta tags, across 180 pages (product, privacy, support, about, home,
catalogue and footers). In Japanese, the space between the Latin name and a
particle was dropped. Scripts: `../tools/rename_coloralmanac_20261203.py` and
`../tools/rename_coloralmanac_fixups_20261203.py`.

Pre-release wording removed at the same time, in all five languages:

- Support page: "Until it is on the App Store, use this address …" and its
  translations now simply give the support address.
- Privacy policy: "This policy describes the app as prepared for release …"
  now says it describes the released app. The policy date is 2026-12-03, and
  the ten ColorAlmanac sitemap URLs carry that lastmod.

Validation: 180 changed HTML pages are tag-balanced; 6,224 internal links on
them resolve; no page still contains ColorAlmanac or a pre-release sentence.


## ClipMB — added 17 December 2026

ClipMB is a video compressor for iPhone and iPad: choose a target size and let
the app hit it. Added product and full privacy pages in all six site languages
(`products/clipmb/`, `privacy/clipmb/`), the 256 px icon
`assets/images/clipmb.png` (the 1024 px AppIcon resized), the home icon strip,
a new Video section in the catalogue (`products/index.html#video`, five
languages) with a matching category chip, the support section
(`/support/#clipmb`, six languages) and a privacy-index entry.

Facts come from the app source (`CompressionModels.swift`,
`ExportEntitlementStore.swift`, `StoreManager.swift`,
`VideoCompressionEngine.swift`, `ClipAnalytics.swift`) and the bundled policy
(`ClipMBPrivacy.txt`, `ClipMBPrivacyZH.txt`). Compression runs on device.
Presets cover 10, 16, 25 and 50 MB limits plus custom targets from 1 to
2000 MB; H.264 or HEVC, MP4 or MOV, optional audio removal, a two-pass encoder,
HDR to SDR conversion and an up-front resolution/size estimate. One single
H.264 video with a target up to 50 MB is free; a one-time One Batch Pass
unlocks the current batch (re-exportable until the tasks are removed or the app
restarts) and Lifetime Pro unlocks batch compression, custom targets up to
2000 MB, HEVC and unlimited exports. Limited Aptabase EU analytics use fixed
event names; no video, file names, paths, compression settings or error text.
Prices are not hard-coded.

Marked Coming soon: there is no public App Store listing yet (ASC App ID
6847898074 is recorded in the dashboard data), so the pages have no download
button and there is no `/go/clipmb` route yet — add both at launch.

Two pre-existing omissions were fixed while adding the entry: the home app
grid was missing VoidmarkPDF and VoidPix cards (the earlier script skipped them
after adding the icon-strip links), and the sitemap's ten localized VoidPix URLs
carried the wrong `hreflang` alternates (the locale prefix repeated inside the
alternate paths). The catalogue category nav also gained the missing Video and
Field work chips.

Validation: all 33 new or changed HTML pages are tag-balanced; internal links
on them resolve (except the intentional `/go/*` Cloudflare
Functions); the sitemap parses as XML with 216 URLs, and every ClipMB and
VoidPix entry now has the complete six-language alternate set.

## InkPDFly — added 23 December 2026

InkPDFly is a local PDF signing and form-filling app for iPhone and iPad. Added product and full privacy pages in all six site languages (`products/inkpdfly/`, `privacy/inkpdfly/`), the 256 px icon `assets/images/inkpdfly.png` (from `Design/InkPDFly-Logo.png`), the home icon strip and home card, a card in the catalogue's Documents section, the support section (`/support/#inkpdfly`, six languages) and a privacy-index entry. The home grid and privacy index now list 19 apps.

Facts come from the app source at `/Users/zhangzhentao/InkPDFly`: `AppConfig.swift` (App Store ID 6849729114; products `com.chzh.InkPDFly.export.single` and `.pro.lifetime`), `EntitlementManager.swift`, `PDFExportEngine.swift`, `PDFDocumentSession.swift`, `StampCutoutProcessor.swift`, `DraftRecord.swift`, `TempCacheManager.swift`, `SignatureLibraryStore.swift`, `AnalyticsService.swift`, `PrivacyInfo.xcprivacy` and the acceptance record in `docs/验收记录.md`.

- Drawing, stamp cutout, PDF reading and flattened export run on device; no account, no ads, no subscription. PDFs, signatures, stamps and photos are not uploaded.
- The first single-document export is free, whatever its length. After that, one "single export" credit (consumable; covers a batch exported together) or a one-time Lifetime Pro unlocks exporting. Re-sharing or re-saving the same result costs nothing. Prices are shown in the app.
- Marked Coming soon: the public Apple lookup returned no listing for App ID 6849729114 (us and cn, 2026-12-23). There is no `/go/inkpdfly` route yet — add the route in `functions/go/store.js` and the App Store button at launch, following the ClipMB pattern.
- Localized marketing screenshots were supplied only for en-US and zh-Hans. Those five iPhone screenshots are resized to 720 px wide WebP (`assets/images/inkpdfly/en/`, `assets/images/inkpdfly/zh-Hans/`) and shown in a gallery on the English and Simplified Chinese product pages only; the other four languages have no gallery yet. The gallery needs the `.inkpdfly-gallery` rules appended to `assets/css/styles.css`, so those two pages load `styles.css?v=20261223-inkpdfly`.
- Privacy copy follows the app: camera and the system photo picker are used only for signature/stamp cutout; drafts live in Application Support, are excluded from backups and do not store PDF passwords; Aptabase EU analytics use fixed event names without PDF content, file names, paths, typed text, dates or images.

Scripts: `../build-inkpdfly-pages.py`, `../build-inkpdfly-index.py`. Validation: all 33 new or changed HTML files are tag-balanced; internal links on them resolve (except the intentional `/go/*` Cloudflare Functions); the sitemap parses as XML with 228 URLs and all twelve InkPDFly entries carry the six-language alternate set plus x-default.

Note observed while checking, not introduced here: at a 390 px viewport the six-language bar and page content overflow horizontally on product pages, the same as on the existing ClipMB pages; not changed in this pass.
