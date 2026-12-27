# Changelog

Assets served at `https://healthdatasafe.github.io/assets-demo/` (GitHub Pages from `main`),
referenced by `demo.datasafe.dev` service-info → `assets.definitions`. The `version` field in
`apps/list.json` is the cache-buster consumers key on.

## 2026-12-27.2

- `apps/list.json`: `bridge-ehr-patient-access` permissions follow the bridge's `config/permissions.json` at data-model
  4.101.1 (healthdatasafe/bridge-ehr-patient-access#38): 5 more streams at `contribute` (196 → 201), none removed
  (`body-blood-histamine`, `body-blood-rbc-fatty-acids-omega-3-total`, `body-blood-rbc-fatty-acids-omega-6-total`,
  `body-blood-serum-cholesterol-ldl-small-dense`, `body-blood-serum-vitamin-e`). The next bridge release refuses a
  connect whose access lacks one of them; the running one accepts the wider access.

## 2026-12-27.1

- `smart/ehr-apps.json`: new entry `inferno-prac-patient` (persona `ehr-practitioner`, demo only), the FHIR probe's
  practitioner app registered with `patient/` scopes only: its launched sessions are restricted to the launched patient
  (plan 133 E4a, probe family `prac`). The launch URL is a loopback placeholder: the probe never follows it.

## 2026-12-24.1

- `smart/ehr-apps.json`: new entry `inferno-g10-ehr` (persona `ehr-practitioner`, demo only), the ONC g10 EHR
  Practitioner App test client (plan 133 E4a). `POST /_hds/launch` signs a practitioner launch only for a client listed
  with that persona.

## 2026-12-21.3

- `apps/list.json`: new entry `fhir-share` ("Share FHIR data", plan 133 Part D v2), category `sharing` (hds-webapp lists
  it in its own "Sharing" section of "+"). Permission `contribute` on `health-links` only; the hook opens
  `https://demo-fhir-share.datasafe.dev/make/#endpoint=${apiEndpoint}&return=${returnUrl}` (fragment, no `initiate`:
  static app). Descriptions and consent text in en, fr, de, es, it, pt-BR.

## 2026-12-21.2

- `smart/ehr-apps.json`: the Inferno client's `launchUrl` is the SMART kit v1.0.3 suite route
  `/custom/smart_stu2_2/launch` (was `/custom/smart/launch`, which the kit does not wait on). Inferno SMART EHR launch
  28/28 on demo with it.

## 2026-12-21.1

- New `smart/ehr-apps.json`: the SMART apps a patient can open from HDS with an EHR launch (plan 133 Part E slice E1).
  The FHIR facade's `POST /_hds/launch` signs a launch only for a `clientId` listed here with `persona: patient`.
  One entry, the Inferno SMART EHR launch test client `inferno-ehr-patient` (demo only, launch URL on the test rig).
  Fields: `clientId`, `persona`, `name`, `launchUrl`, `region`; `version` is the cache-buster.

## 2026-12-18.1

- `apps/list.json`: `bridge-ehr-patient-access` permissions follow the bridge's `config/permissions.json` at data-model
  4.95.0 (bridge 0.11.1, healthdatasafe/bridge-ehr-patient-access#28): 50 more streams at `contribute` (146 → 196),
  none removed (the 4.91.0 lab result theme streams, the residual coded streams, the lab items of 4.85.0 to 4.95.0).
  The bridge 0.11.1 refuses a connect whose access lacks one of them, and a reconnect widens an older grant from here.

## 2026-12-10.2

- `apps/list.json`: `bridge-marquette-nfppro` follows the importer's v0.2 (bridge-cycles-files `9dd566c`, data-model
  4.85.0): `statusStreamId` `sync-status-marquette-nfppro` (the leaf 4.85.0 added), a `fertility-monitor-reading`
  permission at `manage` (the Clearblue monitor reading), and the consent text names the Clearblue readings.

## 2026-12-10.1

- `apps/list.json`: new file importer `bridge-marquette-nfppro` ("Marquette NFP Pro"): imports the app's CSV chart
  export, opened embedded at `https://demo-bridge-cycles-files.datasafe.dev/marquette` (bridge-cycles-files `1c2892e`).
  Permissions at `manage`: the `app-marquette-nfppro` tree (raw days, raw cycles, day notes) and the eleven items the
  adapter writes. Placeholder icon (a plain "M") until a real one is supplied. No `statusStreamId`: the data model has
  no `sync-status-*` leaf for it yet.

## 2026-12-09.2

- `apps/list.json`: `bridge-ehr-patient-access`'s `lastSync` declares `"countsField": "counts"`, so hds-webapp shows the
  records imported per family on the connector's card ("128 lab results · 14 vaccinations", and what could not be
  placed on its own line; plan 133 #10). Needs the hds-webapp release that reads `countsField`; an older webapp ignores
  the key.

## 2026-12-09.1

- `apps/list.json`: new connector `bridge-ehr-patient-access` ("Patient portal", plan 133): imports her health records
  from her patient portal over SMART on FHIR, on `https://demo-bridge-ehr.datasafe.dev` (0.5.2). `statusStreamId`
  `sync-status-ehr-patient-access` (data-model 4.80.0); 146 permissions at `contribute`, generated from the pack by the
  bridge (`config/permissions.json`, never hand-listed); hooks `initiate`, `resync`, `disconnect` and the `lastSync`
  API. The card shows the state only: counts per family need hds-webapp work (plan 133 #10).

## 2026-12-07.1

- `apps/list.json`: Cycle Intelligence has its own domain. `cycle-intelligence` opens
  `https://dev.cycleintelligence.com/app/` (the github.io address redirects there), and both `cycle-intelligence` and
  `cycle-intelligence-monitor` list `origins: ["https://dev.cycleintelligence.com"]`, so the sign-in page can name
  them as verified. Manifests unchanged (healthdatasafe.github.io/tbouchard-cycle-intelligence/).

## 2026-12-02.1

- `apps/list.json`: the `bridge-cyclefeminin` entry is named "Cyclefeminin" (was lowercase "cyclefeminin") in its
  `name`, `description` and `consentMessage`, as the consent and "Welcome back" screens show it. Ids unchanged.

## 2026-11-27.1

- `legal/manifest.json`: `privacy`, `health-processing` and `research` gain `es`, `it` and `pt-BR` in `title` and
  `statement`, so the account app's sign-up page and Privacy & Consents tab no longer show these three lines in
  English for those languages. Translated from the English (cross-checked with the French); no official translation
  exists yet. `url` stays EN/FR (no pages in those languages). Demo only: the website's manifest waits for the DPO.

## 2026-11-17.1

- `legal/manifest.json`: `documents.privacy` gains the optional `sections: { "hosting": "hosting" }`, a stable key
  mapped to the fragment id of the Privacy Policy's hosting-location section, the same on every language's page
  (`<a id="hosting">` on §3). Additive, `formatVersion` stays 1; a consumer links to `url#hosting` when it is
  present, else to the page top. Mirrors the website's `public/legal/manifest.json` (`_plans/BUGS.md`
  B-2026-10-27-29).

## 2026-11-06.1

- `apps/list.json` new `partnerApps` entry **`app-hds-support`** (the HDS support console, `grant: access`): a name
  and description, no `urls`, so the account app's sign-in and consent screens say "HDS Support Console" instead of
  the raw appId, and it never shows in a patient's Partner apps. (`_plans/BUGS.md` B-2026-11-02-17)

## 2026-11-05.1

- `apps/list.json` `partnerApps` **vouch for the implementers' manifests** (data-model APP-DESCRIPTION.md):
  Cycle Intelligence gains `manifest` (its `hds-app-manifest.json`); DysNet gains `manifest`
  (`dev.dysnet.org/publisher/hds-app.json`) and `counterparty` `{ username: dysnet-registry, host: demo.datasafe.dev }`,
  the account its invites come from, so only that account's relationships show as DysNet.
- New entry **`cycle-intelligence-monitor`** (the practitioner app, `grant: access`): name, description and icon
  copied from its manifest, no `urls`, so it vouches on the practitioner's consent screen and Connected apps
  without appearing in a patient's Partner apps.

## 2026-10-28.1

- `apps/list.json` **bridge-cyclefeminin and bridge-femm grant the streams bridge-cycles-files
  writes**: `app-cyclefeminin` + its 5 sub-streams (was `cyclefeminin-custom*`), `app-femm` + its 3
  sub-streams (was `bridge-femm*`). The importer stopped at "Preview changes" with `Stream provisioning
  failed … app-cyclefeminin`: its access had no right on its own stream tree. Item grants aligned too:
  Cyclefeminin `symptom-pain-pelvic` replaces `symptom-gastrointestinal-cramps` (the adapter's item
  since data-model 3.2.0); FEMM no longer asks for `fertility-cycles-average-length` / `-period`, which
  it does not write. `lastSync.streamId` follows the base streams. (`_plans/BUGS.md` B-2026-10-26-5)
- `apps/list.json` connector entries may carry **`deviceName`** (the device the connector reads, used
  to label the values it writes) and **`deviceItems`** (item keys the device measures; absent means
  every value the connector writes). bridge-mira: `Mira`, the five urine-hormone items.
- `apps/list.json` new top-level **`partnerApps`** list: apps the person uses in their own window
  with their own sign-in, listed so the HDS app can show a card and recognise the connection. They are
  not connectors (no hook, no permissions), so they live outside `apps`, which every reader treats as
  connectors. Entry: `id`, `appCode` (what the partner's grant carries), `grant` (`access`: an app
  access named `appCode`; `cmc`: a CMC relationship with `clientData.cmc.appCode === appCode`), `name`,
  `description`, `icon` (as for `apps`), `category`, `provider`, `urls` per client platform (`web`,
  `ios`, `android`; a platform absent from `urls` shows no card, there is no default), optional
  `embedFrom` (origins the partner's site lets frame it). Listed: Cycle Intelligence, DysNet (staging
  registry `dev.dysnet.org`, the one serving the demo platform).

## 2026-09-28.1

- `apps/list.json`: **bridge-femm and bridge-ryb icons** are now 128px PNG base64 data URIs
  (`type: "base64"`), rasterized from their previous SVG tiles, which were `type: "url"` SVG data URLs.
  app-web-user-account (upstream v0.5.0+, deployed 2026-09-25) accepts only absolute http(s) `url` icons
  and raster `base64` images (SVG is script-capable), so both apps showed no icon on the consent screen.
  (`_plans/BUGS.md` B-2026-09-25-4)

## 2026-06-12.1

- `apps/list.json`: **bridge-healthkit icon** — replaced the ❤️ emoji placeholder
  with the Apple Health app icon (128px PNG, base64 data URI, sourced from
  Wikimedia Commons `Icon_-_Apple_Health.png`).

## 2026-06-01.2

- `apps/list.json`: **removed `bridge-ryb`** entry. RYB adapter is not yet
  feature-complete (mucus, cervix, photos, custom_lines, and rule-engine
  outputs are deferred under plan 68). Exposing it in the user-facing
  catalog before those mappings ship would surface an incomplete import
  to end users. Will re-add once plan 68 closes the deferred mappings.
- Kept the bridge-femm icon fix from 2026-06-01.1 (broken base64 → inline SVG).

## 2026-06-01.1

- `apps/list.json`: added **`bridge-ryb`** (Read Your Body) — 4th app entry, hook points to
  `https://demo-bridge-cycles-files.datasafe.dev/ryb`. 10 permissions (5 RYB streams + 5
  shared item streams: BBT, sexual activity, OPK, pregnancy, cycle start). EN + FR copy.
- `apps/list.json` bridge-femm `icon`: replaced the inline base64 (which had become
  malformed — truncated mid-stream and rendering blank in the app catalog) with an
  inline SVG data URL: a square purple (#7c7eb0) tile with "FEMM" in white serif. Vector,
  self-contained, ~552 bytes (vs ~3 KB broken JPEG) (plan 68).

## 2026-05-29.2

- `apps/list.json` bridge-mira `lastSync` descriptor: added **`faultyField: "faulty"`** so
  hds-webapp can surface a "bridge unavailable/faulty" state when the bridge reports its
  upstream integration as faulty (plan 66).

## 2026-05-29.1

- `apps/list.json` bridge-mira: added **`needsReauthField: "needsReauth"`** to the `lastSync`
  descriptor; fixed the `resync.initiate` hook to send `body.returnUrl` + `openUrlField` so the
  reconnect flow reaches `/mira/resync`. Bumped `version` (plan 66).
