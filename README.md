# Global Restitution Alliance

**Open-source litigation infrastructure for historical justice, reparations, and restitution.**

Global Restitution Alliance (GRA) maintains ready-to-use campaign frameworks across 899 repositories - giving communities, counsel, and partner organizations a structured starting point for research, evidence organization, and claims development.

## Current Status

- **GRA litigation framework parity** rolled out across Latin America, Africa, Asia, Pacific, Domestic Victims, African American Reparations, and Turtle Island regional workspaces.
- **Verifiable public-source backbone**: hashed public captures, provenance sidecars, intake logs, and review-gated citation indexes (`PENDING_LEGAL_REVIEW`; no `VERIFIED` without local hashed artifact + human sign-off).
- **Integrity by default**: SHA-256 manifests, CI verification workflows, and standardized scaffold structure in every campaign.
- **Built for handoff**: frameworks are designed for qualified counsel/organizations to authenticate evidence, validate jurisdiction-specific claims, and file.

---

## 1. Repository Overview

| Region | Repositories | Description |
|--------|--------------|-------------|
| **Turtle Island (Indigenous Nations)** | 597 | BIA-recognized tribes across 12 regions: Alaska (228), Pacific (103), Western (53), Northwest (45), Eastern (37), Midwest (36), Southwest (25), Southern Plains (24), Eastern Oklahoma (20), Great Plains (16), Rocky Mountain (9), Navajo (1) |
| **Turtle Island (US State &amp; DC Masters)** | 50 | State/district-level master frameworks (`turtle-island-us-<st>-master-litigation`; 49 states + DC, Hawaii tracked under Polynesia) |
| **Turtle Island (Self-Determination — CA &amp; US)** | 9 | 7 Canadian (`turtle-island-ca-*`, incl. 2026-12-30 province-prefix finalizations) + 2 US (`haudenosaunee-akwesasne`, `lakota-nation`) |
| **Latin America (Historical)** | 34 | All 33 sovereign nations + Puerto Rico (US territory) |
| **Latin America &amp; Caribbean (Self-Determination)** | 3 | Wa'omoni (Kalinago), Karukera, Madinina (Cuba-baseline scaffolds, 2026-12-28) |
| **South America (Self-Determination)** | 3 | Mapuche (AR, CL, ES; Cuba-baseline scaffolds, 2026-12-28) |
| **Africa (Historical)** | 54 | All 54 AU member states (ISO 3166-1 Alpha-2 mapped) |
| **Africa (Self-Determination)** | 12 | Cabinda, Ambazonia, Western Sahara, Imuhagh, Chagos, Azawad, Biafra (2026-12-28) |
| **Asia (Historical)** | 48 | 48 jurisdiction repositories (including Middle East/GCC) |
| **Asia (Self-Determination)** | 19 | East Turkestan, Southern Mongolia, Tibet, Palestine, Rohingya, Kashmir, Nagalim, Kurds, Balochistan, Chin/Kachin/Kawthoolei/Shan (2026-12-28) |
| **Europe (Self-Determination)** | 11 | Sámi (FI/NO/RU/SE), Ireland, Malta, Scotland, Chechnya, Circassia, Dagestan, Tatarstan (2026-12-28) |
| **Pacific Islands** | 18 | 14 sovereign nations + 4 US territories (Guam, USVI, American Samoa, CNMI) |
| **Polynesia** | 2 | Hawaiʻi (`moana-polynesia-us-hi-hawaii-master-litigation`) + Māʻohi Nui (`moana-polynesia-fr-maohi-nui-master-litigation`); `moana` retained as the native Polynesian term |
| **New Guinea &amp; West Papua — Colonial Masters** | 5 | Netherlands (`pacific-nl-west-papua-master-litigation`), Japan (`pacific-jp-west-papua-master-litigation`), Australia/Britain (`pacific-au-west-papua-master-litigation`), Germany (`pacific-de-new-guinea-master-litigation`), Portugal/Spain (`pacific-pt-new-guinea-master-litigation`) |
| **Bougainville (self-determining)** | 1 | Independent polity-in-waiting (2019 referendum); `pacific-pg-bougainville-master-litigation` |
| **Pacific (Self-Determination)** | 3 | Kanaky (`pacific-fr-kanaky-master-litigation`), South Moluccas (`pacific-id-...`, `pacific-nl-...`) |
| **African American Reparations** | 10 | Descendants of enslaved Africans in the US: master framework + 9 targeted filings (7 states, 2 corporate actors) |
| **Domestic Victims** | 4 | Japanese American internees, nuclear downwinders, Guantanamo detainees, extraordinary rendition victims |
| **Current Events (West Papua)** | 10 | Arms-transfer and unrest investigations across 10 Pacific repositories |
| **North America (Self-Determination &amp; Current Event)** | 3 | Kalaallit Nunaat (DK, US; 2026-12-28) + Middletown, Iowa lead azide detonation |
| **Operations &amp; Meta** | 3 | Organization profile, meta-repo registry, torrent mirroring |

**Total: 899 repositories** (`hist`: 820 | `curr`: 76 | `ops`: 3)

### Repository Contents

Each repository contains a complete litigation scaffold (44+ files):

```
+-- README.md                          # Overview and case summary
+-- MANIFESTO.md                       # Legal and moral framework
+-- GOVERNANCE.md                      # Governance structure
+-- LICENSE.md                         # Open-source license
+-- Master_Armory_Manifest.md          # Evidence inventory
+-- Expansion_and_Audit_Log.md         # Audit trail
+-- Master_Chain_of_Custody_Log.md     # Evidence custody
+-- VERIFICATION_KEYS/                 # SHA-256 verification
|   \-- sha256_manifest.txt
+-- 00_Master_Knowledge_Base/          # Crosswalk matrices & dashboards
+-- 01_Pleadings_and_Complaints/       # Federal/ICJ complaint templates
+-- 02_Discovery_and_Evidentiary/      # Primary sources (BIA RG 75, NARA, Treaties)
+-- 03_Motions_and_Briefs/
+-- 04_International_Tribunals/
+-- 05_Strategic_Doctrines_and_Red_Team/
+-- 06_Trial_and_Appellate_Prep/
+-- 07_Enforcement_and_Restitution/
\-- 99_Archives_and_Manifests/
```

---

## 2. Active Continental Theaters & Master Litigation Repositories

Each jurisdiction below expands to show all repositories in that continental theater.

### Turtle Island (Indigenous Nations) — 656 Repositories (597 BIA + 50 US State/DC + 9 Self-Determination)

#### Alaska (228)
<details>
<summary><strong>View All 228 Alaska Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Agdaagux Tribe of King Cove | Alaska | `turtle-island-us-ak-agdaagux-tribe-of-king-cove-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Akiachak Native Community | Alaska | `turtle-island-us-ak-akiachak-native-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Akiak Native Community | Alaska | `turtle-island-us-ak-akiak-native-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Alatna Village | Alaska | `turtle-island-us-ak-alatna-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Aleut Community of St Paul Island See Pr | Alaska | `turtle-island-us-ak-aleut-community-of-st-paul-island-see-pr-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Algaaciq Native Village St Marys | Alaska | `turtle-island-us-ak-algaaciq-native-village-st-marys-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Allakaket Village | Alaska | `turtle-island-us-ak-allakaket-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Alutiiq Tribe of Old Harbor | Alaska | `turtle-island-us-ak-alutiiq-tribe-of-old-harbor-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Angoon Community Association | Alaska | `turtle-island-us-ak-angoon-community-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Anvik Village | Alaska | `turtle-island-us-ak-anvik-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Arctic Village See Native Village of Ven | Alaska | `turtle-island-us-ak-arctic-village-see-native-village-of-ven-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Asacarsarmiut Tribe | Alaska | `turtle-island-us-ak-asacarsarmiut-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Beaver Village | Alaska | `turtle-island-us-ak-beaver-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Birch Creek Tribe | Alaska | `turtle-island-us-ak-birch-creek-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Central Council of the Tlingit Haida Ind | Alaska | `turtle-island-us-ak-central-council-of-the-tlingit-haida-ind-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chalkyitsik Village | Alaska | `turtle-island-us-ak-chalkyitsik-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cheesh Na Tribe | Alaska | `turtle-island-us-ak-cheesh-na-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chevak Native Village | Alaska | `turtle-island-us-ak-chevak-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chickaloon Native Village | Alaska | `turtle-island-us-ak-chickaloon-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chignik Bay Tribal Council | Alaska | `turtle-island-us-ak-chignik-bay-tribal-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chignik Lake Village | Alaska | `turtle-island-us-ak-chignik-lake-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chilkat Indian Village Klukwan | Alaska | `turtle-island-us-ak-chilkat-indian-village-klukwan-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chilkoot Indian Association Haines | Alaska | `turtle-island-us-ak-chilkoot-indian-association-haines-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chinik Eskimo Community Golovin | Alaska | `turtle-island-us-ak-chinik-eskimo-community-golovin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chuloonawick Native Village | Alaska | `turtle-island-us-ak-chuloonawick-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Circle Native Community | Alaska | `turtle-island-us-ak-circle-native-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Craig Tribal Association | Alaska | `turtle-island-us-ak-craig-tribal-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Curyung Tribal Council | Alaska | `turtle-island-us-ak-curyung-tribal-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Douglas Indian Association | Alaska | `turtle-island-us-ak-douglas-indian-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Egegik Village | Alaska | `turtle-island-us-ak-egegik-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Eklutna Native Village | Alaska | `turtle-island-us-ak-eklutna-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Emmonak Village | Alaska | `turtle-island-us-ak-emmonak-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Evansville Village Aka Bettles Field | Alaska | `turtle-island-us-ak-evansville-village-aka-bettles-field-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Gulkana Village Council | Alaska | `turtle-island-us-ak-gulkana-village-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Healy Lake Village | Alaska | `turtle-island-us-ak-healy-lake-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Holy Cross Tribe | Alaska | `turtle-island-us-ak-holy-cross-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hoonah Indian Association | Alaska | `turtle-island-us-ak-hoonah-indian-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hughes Village | Alaska | `turtle-island-us-ak-hughes-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Huslia Village | Alaska | `turtle-island-us-ak-huslia-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hydaburg Cooperative Association | Alaska | `turtle-island-us-ak-hydaburg-cooperative-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Igiugig Village | Alaska | `turtle-island-us-ak-igiugig-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Inupiat Community of the Arctic Slope | Alaska | `turtle-island-us-ak-inupiat-community-of-the-arctic-slope-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Iqugmiut Traditional Council | Alaska | `turtle-island-us-ak-iqugmiut-traditional-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ivanof Bay Tribe | Alaska | `turtle-island-us-ak-ivanof-bay-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kaguyak Village | Alaska | `turtle-island-us-ak-kaguyak-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kaktovik Village Aka Barter Island | Alaska | `turtle-island-us-ak-kaktovik-village-aka-barter-island-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kasigluk Traditional Elders Council | Alaska | `turtle-island-us-ak-kasigluk-traditional-elders-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kenaitze Indian Tribe | Alaska | `turtle-island-us-ak-kenaitze-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ketchikan Indian Community | Alaska | `turtle-island-us-ak-ketchikan-indian-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| King Island Native Community | Alaska | `turtle-island-us-ak-king-island-native-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| King Salmon Tribe | Alaska | `turtle-island-us-ak-king-salmon-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Klawock Cooperative Association | Alaska | `turtle-island-us-ak-klawock-cooperative-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Knik Tribe | Alaska | `turtle-island-us-ak-knik-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kokhanok Village | Alaska | `turtle-island-us-ak-kokhanok-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Koyukuk Native Village | Alaska | `turtle-island-us-ak-koyukuk-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Levelock Village | Alaska | `turtle-island-us-ak-levelock-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lime Village | Alaska | `turtle-island-us-ak-lime-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Louden Tribe Previously Listed As Galena | Alaska | `turtle-island-us-ak-louden-tribe-previously-listed-as-galena-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Manley Hot Springs Village | Alaska | `turtle-island-us-ak-manley-hot-springs-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Manokotak Village | Alaska | `turtle-island-us-ak-manokotak-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mcgrath Native Village | Alaska | `turtle-island-us-ak-mcgrath-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mentasta Traditional Council | Alaska | `turtle-island-us-ak-mentasta-traditional-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Naknek Native Village | Alaska | `turtle-island-us-ak-naknek-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Afognak | Alaska | `turtle-island-us-ak-native-village-of-afognak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Akutan | Alaska | `turtle-island-us-ak-native-village-of-akutan-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Aleknagik | Alaska | `turtle-island-us-ak-native-village-of-aleknagik-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Ambler | Alaska | `turtle-island-us-ak-native-village-of-ambler-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Atka | Alaska | `turtle-island-us-ak-native-village-of-atka-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Atqasuk | Alaska | `turtle-island-us-ak-native-village-of-atqasuk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Barrow Inupiat Traditi | Alaska | `turtle-island-us-ak-native-village-of-barrow-inupiat-traditi-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Belkofski | Alaska | `turtle-island-us-ak-native-village-of-belkofski-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Brevig Mission | Alaska | `turtle-island-us-ak-native-village-of-brevig-mission-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Buckland | Alaska | `turtle-island-us-ak-native-village-of-buckland-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Cantwell | Alaska | `turtle-island-us-ak-native-village-of-cantwell-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Chenega | Alaska | `turtle-island-us-ak-native-village-of-chenega-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Chignik Lagoon | Alaska | `turtle-island-us-ak-native-village-of-chignik-lagoon-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Chitina | Alaska | `turtle-island-us-ak-native-village-of-chitina-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Chuathbaluk Russian Mi | Alaska | `turtle-island-us-ak-native-village-of-chuathbaluk-russian-mi-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Council | Alaska | `turtle-island-us-ak-native-village-of-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Deering | Alaska | `turtle-island-us-ak-native-village-of-deering-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Diomede Aka Inalik | Alaska | `turtle-island-us-ak-native-village-of-diomede-aka-inalik-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Eagle | Alaska | `turtle-island-us-ak-native-village-of-eagle-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Eek | Alaska | `turtle-island-us-ak-native-village-of-eek-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Ekuk | Alaska | `turtle-island-us-ak-native-village-of-ekuk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Ekwok | Alaska | `turtle-island-us-ak-native-village-of-ekwok-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Elim | Alaska | `turtle-island-us-ak-native-village-of-elim-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Eyak Cordova | Alaska | `turtle-island-us-ak-native-village-of-eyak-cordova-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of False Pass | Alaska | `turtle-island-us-ak-native-village-of-false-pass-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Fort Yukon | Alaska | `turtle-island-us-ak-native-village-of-fort-yukon-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Gakona | Alaska | `turtle-island-us-ak-native-village-of-gakona-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Gambell | Alaska | `turtle-island-us-ak-native-village-of-gambell-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Georgetown | Alaska | `turtle-island-us-ak-native-village-of-georgetown-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Goodnews Bay | Alaska | `turtle-island-us-ak-native-village-of-goodnews-bay-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Hamilton | Alaska | `turtle-island-us-ak-native-village-of-hamilton-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Hooper Bay | Alaska | `turtle-island-us-ak-native-village-of-hooper-bay-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kanatak | Alaska | `turtle-island-us-ak-native-village-of-kanatak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Karluk | Alaska | `turtle-island-us-ak-native-village-of-karluk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kiana | Alaska | `turtle-island-us-ak-native-village-of-kiana-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kipnuk | Alaska | `turtle-island-us-ak-native-village-of-kipnuk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kivalina | Alaska | `turtle-island-us-ak-native-village-of-kivalina-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kluti Kaah Aka Copper | Alaska | `turtle-island-us-ak-native-village-of-kluti-kaah-aka-copper--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kobuk | Alaska | `turtle-island-us-ak-native-village-of-kobuk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kongiganak | Alaska | `turtle-island-us-ak-native-village-of-kongiganak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kotzebue | Alaska | `turtle-island-us-ak-native-village-of-kotzebue-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Koyuk | Alaska | `turtle-island-us-ak-native-village-of-koyuk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kwigillingok | Alaska | `turtle-island-us-ak-native-village-of-kwigillingok-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Kwinhagak Aka Quinhaga | Alaska | `turtle-island-us-ak-native-village-of-kwinhagak-aka-quinhaga-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Larsen Bay | Alaska | `turtle-island-us-ak-native-village-of-larsen-bay-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Marshall Aka Fortuna L | Alaska | `turtle-island-us-ak-native-village-of-marshall-aka-fortuna-l-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Marys Igloo | Alaska | `turtle-island-us-ak-native-village-of-marys-igloo-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Mekoryuk | Alaska | `turtle-island-us-ak-native-village-of-mekoryuk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Minto | Alaska | `turtle-island-us-ak-native-village-of-minto-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Nanwalek Aka English B | Alaska | `turtle-island-us-ak-native-village-of-nanwalek-aka-english-b-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Napaimute | Alaska | `turtle-island-us-ak-native-village-of-napaimute-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Napakiak | Alaska | `turtle-island-us-ak-native-village-of-napakiak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Napaskiak | Alaska | `turtle-island-us-ak-native-village-of-napaskiak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Nelson Lagoon | Alaska | `turtle-island-us-ak-native-village-of-nelson-lagoon-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Nightmute | Alaska | `turtle-island-us-ak-native-village-of-nightmute-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Nikolski | Alaska | `turtle-island-us-ak-native-village-of-nikolski-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Noatak | Alaska | `turtle-island-us-ak-native-village-of-noatak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Nuiqsut Aka Nooiksut | Alaska | `turtle-island-us-ak-native-village-of-nuiqsut-aka-nooiksut-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Nunam Iqua | Alaska | `turtle-island-us-ak-native-village-of-nunam-iqua-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Nunapitchuk | Alaska | `turtle-island-us-ak-native-village-of-nunapitchuk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Ouzinkie | Alaska | `turtle-island-us-ak-native-village-of-ouzinkie-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Paimiut | Alaska | `turtle-island-us-ak-native-village-of-paimiut-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Perryville | Alaska | `turtle-island-us-ak-native-village-of-perryville-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Pilot Point | Alaska | `turtle-island-us-ak-native-village-of-pilot-point-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Point Hope | Alaska | `turtle-island-us-ak-native-village-of-point-hope-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Point Lay | Alaska | `turtle-island-us-ak-native-village-of-point-lay-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Port Graham | Alaska | `turtle-island-us-ak-native-village-of-port-graham-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Port Heiden | Alaska | `turtle-island-us-ak-native-village-of-port-heiden-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Port Lions | Alaska | `turtle-island-us-ak-native-village-of-port-lions-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Ruby | Alaska | `turtle-island-us-ak-native-village-of-ruby-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Saint Michael | Alaska | `turtle-island-us-ak-native-village-of-saint-michael-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Savoonga | Alaska | `turtle-island-us-ak-native-village-of-savoonga-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Scammon Bay | Alaska | `turtle-island-us-ak-native-village-of-scammon-bay-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Selawik | Alaska | `turtle-island-us-ak-native-village-of-selawik-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Shaktoolik | Alaska | `turtle-island-us-ak-native-village-of-shaktoolik-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Shishmaref | Alaska | `turtle-island-us-ak-native-village-of-shishmaref-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Shungnak | Alaska | `turtle-island-us-ak-native-village-of-shungnak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of South Naknek Previousl | Alaska | `turtle-island-us-ak-native-village-of-south-naknek-previousl-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Stevens | Alaska | `turtle-island-us-ak-native-village-of-stevens-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Tanacross | Alaska | `turtle-island-us-ak-native-village-of-tanacross-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Tanana | Alaska | `turtle-island-us-ak-native-village-of-tanana-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Tatitlek | Alaska | `turtle-island-us-ak-native-village-of-tatitlek-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Tazlina | Alaska | `turtle-island-us-ak-native-village-of-tazlina-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Teller | Alaska | `turtle-island-us-ak-native-village-of-teller-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Tetlin | Alaska | `turtle-island-us-ak-native-village-of-tetlin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Tuntutuliak | Alaska | `turtle-island-us-ak-native-village-of-tuntutuliak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Tununak | Alaska | `turtle-island-us-ak-native-village-of-tununak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Tyonek | Alaska | `turtle-island-us-ak-native-village-of-tyonek-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Unalakleet | Alaska | `turtle-island-us-ak-native-village-of-unalakleet-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Unga | Alaska | `turtle-island-us-ak-native-village-of-unga-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Venetie Tribal Governm | Alaska | `turtle-island-us-ak-native-village-of-venetie-tribal-governm-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of Wales | Alaska | `turtle-island-us-ak-native-village-of-wales-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Native Village of White Mountain | Alaska | `turtle-island-us-ak-native-village-of-white-mountain-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nenana Native Association | Alaska | `turtle-island-us-ak-nenana-native-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| New Koliganek Village Council | Alaska | `turtle-island-us-ak-new-koliganek-village-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| New Stuyahok Village | Alaska | `turtle-island-us-ak-new-stuyahok-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Newhalen Village | Alaska | `turtle-island-us-ak-newhalen-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Newtok Village | Alaska | `turtle-island-us-ak-newtok-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nikolai Village | Alaska | `turtle-island-us-ak-nikolai-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ninilchik Village | Alaska | `turtle-island-us-ak-ninilchik-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nome Eskimo Community | Alaska | `turtle-island-us-ak-nome-eskimo-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nondalton Tribe Previously Listed As Non | Alaska | `turtle-island-us-ak-nondalton-tribe-previously-listed-as-non-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Noorvik Native Community | Alaska | `turtle-island-us-ak-noorvik-native-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Northway Village | Alaska | `turtle-island-us-ak-northway-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nulato Village | Alaska | `turtle-island-us-ak-nulato-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nunakauyarmiut Tribe | Alaska | `turtle-island-us-ak-nunakauyarmiut-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Organized Village of Grayling Aka Holika | Alaska | `turtle-island-us-ak-organized-village-of-grayling-aka-holika-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Organized Village of Kake | Alaska | `turtle-island-us-ak-organized-village-of-kake-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Organized Village of Kasaan | Alaska | `turtle-island-us-ak-organized-village-of-kasaan-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Organized Village of Kwethluk | Alaska | `turtle-island-us-ak-organized-village-of-kwethluk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Organized Village of Saxman | Alaska | `turtle-island-us-ak-organized-village-of-saxman-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Orutsararmiut Traditional Native Council | Alaska | `turtle-island-us-ak-orutsararmiut-traditional-native-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Oscarville Traditional Village | Alaska | `turtle-island-us-ak-oscarville-traditional-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pauloff Harbor Village | Alaska | `turtle-island-us-ak-pauloff-harbor-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pedro Bay Village | Alaska | `turtle-island-us-ak-pedro-bay-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Petersburg Indian Association | Alaska | `turtle-island-us-ak-petersburg-indian-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pilot Station Traditional Village | Alaska | `turtle-island-us-ak-pilot-station-traditional-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pitkas Point Traditional Council | Alaska | `turtle-island-us-ak-pitkas-point-traditional-council-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Platinum Traditional Village | Alaska | `turtle-island-us-ak-platinum-traditional-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Portage Creek Village Aka Ohgsenakale | Alaska | `turtle-island-us-ak-portage-creek-village-aka-ohgsenakale-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Qagan Tayagungin Tribe of Sand Point | Alaska | `turtle-island-us-ak-qagan-tayagungin-tribe-of-sand-point-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Qawalangin Tribe of Unalaska | Alaska | `turtle-island-us-ak-qawalangin-tribe-of-unalaska-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Rampart Village | Alaska | `turtle-island-us-ak-rampart-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Salamatof Tribe | Alaska | `turtle-island-us-ak-salamatof-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Seldovia Village Tribe | Alaska | `turtle-island-us-ak-seldovia-village-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Shageluk Native Village | Alaska | `turtle-island-us-ak-shageluk-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sitka Tribe of Alaska | Alaska | `turtle-island-us-ak-sitka-tribe-of-alaska-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Skagway Village | Alaska | `turtle-island-us-ak-skagway-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| St George Island See Pribilof Islands Al | Alaska | `turtle-island-us-ak-st-george-island-see-pribilof-islands-al-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Stebbins Community Association | Alaska | `turtle-island-us-ak-stebbins-community-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sunaq Tribe of Kodiak | Alaska | `turtle-island-us-ak-sunaq-tribe-of-kodiak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Takotna Village | Alaska | `turtle-island-us-ak-takotna-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tangirnaq Native Village | Alaska | `turtle-island-us-ak-tangirnaq-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Telida Village | Alaska | `turtle-island-us-ak-telida-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Traditional Village of Togiak | Alaska | `turtle-island-us-ak-traditional-village-of-togiak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tuluksak Native Community | Alaska | `turtle-island-us-ak-tuluksak-native-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Twin Hills Village | Alaska | `turtle-island-us-ak-twin-hills-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ugashik Village | Alaska | `turtle-island-us-ak-ugashik-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Umkumiut Native Village | Alaska | `turtle-island-us-ak-umkumiut-native-village-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Alakanuk | Alaska | `turtle-island-us-ak-village-of-alakanuk-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Anaktuvuk Pass | Alaska | `turtle-island-us-ak-village-of-anaktuvuk-pass-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Aniak | Alaska | `turtle-island-us-ak-village-of-aniak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Atmautluak | Alaska | `turtle-island-us-ak-village-of-atmautluak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Bill Moores Slough | Alaska | `turtle-island-us-ak-village-of-bill-moores-slough-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Chefornak | Alaska | `turtle-island-us-ak-village-of-chefornak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Clarks Point | Alaska | `turtle-island-us-ak-village-of-clarks-point-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Crooked Creek | Alaska | `turtle-island-us-ak-village-of-crooked-creek-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Dot Lake | Alaska | `turtle-island-us-ak-village-of-dot-lake-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Iliamna | Alaska | `turtle-island-us-ak-village-of-iliamna-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Kalskag | Alaska | `turtle-island-us-ak-village-of-kalskag-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Kaltag | Alaska | `turtle-island-us-ak-village-of-kaltag-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Kotlik | Alaska | `turtle-island-us-ak-village-of-kotlik-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Lower Kalskag | Alaska | `turtle-island-us-ak-village-of-lower-kalskag-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Ohogamiut | Alaska | `turtle-island-us-ak-village-of-ohogamiut-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Red Devil | Alaska | `turtle-island-us-ak-village-of-red-devil-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Sleetmute | Alaska | `turtle-island-us-ak-village-of-sleetmute-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Solomon | Alaska | `turtle-island-us-ak-village-of-solomon-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Stony River | Alaska | `turtle-island-us-ak-village-of-stony-river-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Venetie See Native Village Of | Alaska | `turtle-island-us-ak-village-of-venetie-see-native-village-of-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Village of Wainwright | Alaska | `turtle-island-us-ak-village-of-wainwright-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Wrangell Cooperative Association | Alaska | `turtle-island-us-ak-wrangell-cooperative-association-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yakutat Tlingit Tribe | Alaska | `turtle-island-us-ak-yakutat-tlingit-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yupiit of Andreafski | Alaska | `turtle-island-us-ak-yupiit-of-andreafski-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Native Village of Akhiok | Alaska | `turtle-island-us-native-village-of-akhiok-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Pribilof Islands Aleut Communities of St | Alaska | `turtle-island-us-pribilof-islands-aleut-communities-of-st-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Eastern (37)
<details>
<summary><strong>View All 37 Eastern Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Poarch Band of Creek Indians | Eastern | `turtle-island-us-al-poarch-band-of-creek-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mashantucket Pequot Indian Tribe | Eastern | `turtle-island-us-ct-mashantucket-pequot-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mohegan Tribe of Indians of Connecticut | Eastern | `turtle-island-us-ct-mohegan-tribe-of-indians-of-connecticut-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Miccosukee Tribe of Indians | Eastern | `turtle-island-us-fl-miccosukee-tribe-of-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Seminole Tribe of Florida | Eastern | `turtle-island-us-fl-seminole-tribe-of-florida-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chitimacha Tribe of Louisiana | Eastern | `turtle-island-us-la-chitimacha-tribe-of-louisiana-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Coushatta Tribe of Louisiana | Eastern | `turtle-island-us-la-coushatta-tribe-of-louisiana-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Jena Band of Choctaw Indians | Eastern | `turtle-island-us-la-jena-band-of-choctaw-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tunica Biloxi Indian Tribe | Eastern | `turtle-island-us-la-tunica-biloxi-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mashpee Wampanoag Tribe | Eastern | `turtle-island-us-ma-mashpee-wampanoag-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Wampanoag Tribe of Gay Head Aquinnah | Eastern | `turtle-island-us-ma-wampanoag-tribe-of-gay-head-aquinnah-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Houlton Band of Maliseet Indians | Eastern | `turtle-island-us-me-houlton-band-of-maliseet-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mikmaq Nation Previously Listed As Aroos | Eastern | `turtle-island-us-me-mikmaq-nation-previously-listed-as-aroos-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Passamaquoddy Tribe | Eastern | `turtle-island-us-me-passamaquoddy-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Passamaquoddy Tribe Indian Township | Eastern | `turtle-island-us-me-passamaquoddy-tribe-indian-township-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Passamaquoddy Tribe Pleasant Point | Eastern | `turtle-island-us-me-passamaquoddy-tribe-pleasant-point-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Penobscot Nation | Eastern | `turtle-island-us-me-penobscot-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mississippi Band of Choctaw Indians | Eastern | `turtle-island-us-ms-mississippi-band-of-choctaw-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Eastern Band of Cherokee Indians | Eastern | `turtle-island-us-nc-eastern-band-of-cherokee-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lumbee Tribe of North Carolina | Eastern | `turtle-island-us-nc-lumbee-tribe-of-north-carolina-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cayuga Nation | Eastern | `turtle-island-us-ny-cayuga-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Oneida Indian Nation | Eastern | `turtle-island-us-ny-oneida-indian-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Onondaga Nation | Eastern | `turtle-island-us-ny-onondaga-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Saint Regis Mohawk Tribe | Eastern | `turtle-island-us-ny-saint-regis-mohawk-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Seneca Nation of Indians | Eastern | `turtle-island-us-ny-seneca-nation-of-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Shinnecock Indian Nation | Eastern | `turtle-island-us-ny-shinnecock-indian-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tonawanda Band of Seneca | Eastern | `turtle-island-us-ny-tonawanda-band-of-seneca-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tuscarora Nation | Eastern | `turtle-island-us-ny-tuscarora-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Narragansett Indian Tribe | Eastern | `turtle-island-us-ri-narragansett-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Catawba Indian Nation | Eastern | `turtle-island-us-sc-catawba-indian-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chickahominy Indian Tribe | Eastern | `turtle-island-us-va-chickahominy-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chickahominy Indian Tribeeastern Divisio | Eastern | `turtle-island-us-va-chickahominy-indian-tribeeastern-divisio-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Monacan Indian Nation | Eastern | `turtle-island-us-va-monacan-indian-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nansemond Indian Nation | Eastern | `turtle-island-us-va-nansemond-indian-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pamunkey Indian Tribe | Eastern | `turtle-island-us-va-pamunkey-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Rappahannock Tribe Inc | Eastern | `turtle-island-us-va-rappahannock-tribe-inc-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Upper Mattaponi Tribe | Eastern | `turtle-island-us-va-upper-mattaponi-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Eastern Oklahoma (20)
<details>
<summary><strong>View All 20 Eastern Oklahoma Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Eastern Shawnee Tribe of Oklahoma | Eastern Oklahoma | `turtle-island-us-mo-eastern-shawnee-tribe-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Alabama Quassarte Tribal Town | Eastern Oklahoma | `turtle-island-us-ok-alabama-quassarte-tribal-town-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cherokee Nation | Eastern Oklahoma | `turtle-island-us-ok-cherokee-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Delaware Tribe of Indians | Eastern Oklahoma | `turtle-island-us-ok-delaware-tribe-of-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kialegee Tribal Town | Eastern Oklahoma | `turtle-island-us-ok-kialegee-tribal-town-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Miami Tribe of Oklahoma | Eastern Oklahoma | `turtle-island-us-ok-miami-tribe-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Modoc Nation | Eastern Oklahoma | `turtle-island-us-ok-modoc-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ottawa Tribe of Oklahoma | Eastern Oklahoma | `turtle-island-us-ok-ottawa-tribe-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Peoria Tribe of Indians of Oklahoma | Eastern Oklahoma | `turtle-island-us-ok-peoria-tribe-of-indians-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Quapaw Nation | Eastern Oklahoma | `turtle-island-us-ok-quapaw-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Seneca Cayuga Nation | Eastern Oklahoma | `turtle-island-us-ok-seneca-cayuga-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Shawnee Tribe | Eastern Oklahoma | `turtle-island-us-ok-shawnee-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| The Chickasaw Nation | Eastern Oklahoma | `turtle-island-us-ok-the-chickasaw-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| The Choctaw Nation of Oklahoma | Eastern Oklahoma | `turtle-island-us-ok-the-choctaw-nation-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| The Muscogee Creek Nation | Eastern Oklahoma | `turtle-island-us-ok-the-muscogee-creek-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| The Osage Nation | Eastern Oklahoma | `turtle-island-us-ok-the-osage-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| The Seminole Nation of Oklahoma | Eastern Oklahoma | `turtle-island-us-ok-the-seminole-nation-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Thlopthlocco Tribal Town | Eastern Oklahoma | `turtle-island-us-ok-thlopthlocco-tribal-town-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| United Keetoowah Band of Cherokee Indian | Eastern Oklahoma | `turtle-island-us-ok-united-keetoowah-band-of-cherokee-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Wyandotte Nation | Eastern Oklahoma | `turtle-island-us-ok-wyandotte-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Great Plains (16)
<details>
<summary><strong>View All 16 Great Plains Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Spirit Lake Tribe North Dakota | Great Plains | `turtle-island-us-nd-spirit-lake-tribe-north-dakota-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Standing Rock Sioux Tribe of North South | Great Plains | `turtle-island-us-nd-standing-rock-sioux-tribe-of-north-south-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Three Affiliated Tribes of the Fort Bert | Great Plains | `turtle-island-us-nd-three-affiliated-tribes-of-the-fort-bert-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Turtle Mountain Band of Chippewa Indians | Great Plains | `turtle-island-us-nd-turtle-mountain-band-of-chippewa-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Omaha Tribe of Nebraska | Great Plains | `turtle-island-us-ne-omaha-tribe-of-nebraska-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ponca Tribe of Nebraska | Great Plains | `turtle-island-us-ne-ponca-tribe-of-nebraska-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Santee Sioux Nation Nebraska | Great Plains | `turtle-island-us-ne-santee-sioux-nation-nebraska-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Winnebago Tribe of Nebraska | Great Plains | `turtle-island-us-ne-winnebago-tribe-of-nebraska-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cheyenne River Sioux Tribe of the Cheyen | Great Plains | `turtle-island-us-sd-cheyenne-river-sioux-tribe-of-the-cheyen-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Crow Creek Sioux Tribe of the Crow Creek | Great Plains | `turtle-island-us-sd-crow-creek-sioux-tribe-of-the-crow-creek-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Flandreau Santee Sioux Tribe of South Da | Great Plains | `turtle-island-us-sd-flandreau-santee-sioux-tribe-of-south-da-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lower Brule Sioux Tribe of the Lower Bru | Great Plains | `turtle-island-us-sd-lower-brule-sioux-tribe-of-the-lower-bru-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Oglala Sioux Tribe | Great Plains | `turtle-island-us-sd-oglala-sioux-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Rosebud Sioux Tribe of the Rosebud India | Great Plains | `turtle-island-us-sd-rosebud-sioux-tribe-of-the-rosebud-india-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sisseton Wahpeton Oyate of the Lake Trav | Great Plains | `turtle-island-us-sd-sisseton-wahpeton-oyate-of-the-lake-trav-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yankton Sioux Tribe of South Dakota | Great Plains | `turtle-island-us-sd-yankton-sioux-tribe-of-south-dakota-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Midwest (36)
<details>
<summary><strong>View All 36 Midwest Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Sac Fox Tribe of the Mississippi in Iowa | Midwest | `turtle-island-us-ia-sac-fox-tribe-of-the-mississippi-in-iowa-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Bay Mills Indian Community Michigan | Midwest | `turtle-island-us-mi-bay-mills-indian-community-michigan-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Grand Traverse Band of Ottawa and Chippe | Midwest | `turtle-island-us-mi-grand-traverse-band-of-ottawa-and-chippe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hannahville Indian Community Michigan | Midwest | `turtle-island-us-mi-hannahville-indian-community-michigan-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Keweenaw Bay Indian Community Michigan | Midwest | `turtle-island-us-mi-keweenaw-bay-indian-community-michigan-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lac Vieux Desert Band of Lake Superior C | Midwest | `turtle-island-us-mi-lac-vieux-desert-band-of-lake-superior-c-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Little River Band of Ottawa Indians Mich | Midwest | `turtle-island-us-mi-little-river-band-of-ottawa-indians-mich-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Little Traverse Bay Bands of Odawa India | Midwest | `turtle-island-us-mi-little-traverse-bay-bands-of-odawa-india-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Match E Be Nash She Wish Band of Pottawa | Midwest | `turtle-island-us-mi-match-e-be-nash-she-wish-band-of-pottawa-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nottawaseppi Huron Band of the Potawatom | Midwest | `turtle-island-us-mi-nottawaseppi-huron-band-of-the-potawatom-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pokagon Band of Potawatomi Indians Michi | Midwest | `turtle-island-us-mi-pokagon-band-of-potawatomi-indians-michi-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Saginaw Chippewa Indian Tribe of Michiga | Midwest | `turtle-island-us-mi-saginaw-chippewa-indian-tribe-of-michiga-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sault Ste Marie Tribe of Chippewa Indian | Midwest | `turtle-island-us-mi-sault-ste-marie-tribe-of-chippewa-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lower Sioux Indian Community in the Stat | Midwest | `turtle-island-us-mn-lower-sioux-indian-community-in-the-stat-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Minnesota Chippewa Tribe Minnesota Bois | Midwest | `turtle-island-us-mn-minnesota-chippewa-tribe-minnesota-bois--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Minnesota Chippewa Tribe Minnesota Fond | Midwest | `turtle-island-us-mn-minnesota-chippewa-tribe-minnesota-fond--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Minnesota Chippewa Tribe Minnesota Grand | Midwest | `turtle-island-us-mn-minnesota-chippewa-tribe-minnesota-grand-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Minnesota Chippewa Tribe Minnesota Leech | Midwest | `turtle-island-us-mn-minnesota-chippewa-tribe-minnesota-leech-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Minnesota Chippewa Tribe Minnesota Mille | Midwest | `turtle-island-us-mn-minnesota-chippewa-tribe-minnesota-mille-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Minnesota Chippewa Tribe Minnesota Six C | Midwest | `turtle-island-us-mn-minnesota-chippewa-tribe-minnesota-six-c-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Minnesota Chippewa Tribe Minnesota White | Midwest | `turtle-island-us-mn-minnesota-chippewa-tribe-minnesota-white-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Prairie Island Indian Community in the S | Midwest | `turtle-island-us-mn-prairie-island-indian-community-in-the-s-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Red Lake Band of Chippewa Indians Minnes | Midwest | `turtle-island-us-mn-red-lake-band-of-chippewa-indians-minnes-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Shakopee Mdewakanton Sioux Community Of | Midwest | `turtle-island-us-mn-shakopee-mdewakanton-sioux-community-of--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Upper Sioux Community Minnesota | Midwest | `turtle-island-us-mn-upper-sioux-community-minnesota-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Bad River Band of the Lake Superior Trib | Midwest | `turtle-island-us-wi-bad-river-band-of-the-lake-superior-trib-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Forest County Potawatomi Community Wisco | Midwest | `turtle-island-us-wi-forest-county-potawatomi-community-wisco-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ho Chunk Nation of Wisconsin | Midwest | `turtle-island-us-wi-ho-chunk-nation-of-wisconsin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lac Courte Oreilles Band of Lake Superio | Midwest | `turtle-island-us-wi-lac-courte-oreilles-band-of-lake-superio-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lac Du Flambeau Band of Lake Superior Ch | Midwest | `turtle-island-us-wi-lac-du-flambeau-band-of-lake-superior-ch-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Menominee Indian Tribe of Wisconsin | Midwest | `turtle-island-us-wi-menominee-indian-tribe-of-wisconsin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Oneida Nation | Midwest | `turtle-island-us-wi-oneida-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Red Cliff Band of Lake Superior Chippewa | Midwest | `turtle-island-us-wi-red-cliff-band-of-lake-superior-chippewa-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sokaogon Chippewa Community Wisconsin | Midwest | `turtle-island-us-wi-sokaogon-chippewa-community-wisconsin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| St Croix Chippewa Indians of Wisconsin | Midwest | `turtle-island-us-wi-st-croix-chippewa-indians-of-wisconsin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Stockbridge Munsee Community Wisconsin | Midwest | `turtle-island-us-wi-stockbridge-munsee-community-wisconsin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Navajo (1)
<details>
<summary><strong>View All 1 Navajo Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Navajo Nation Arizona New Mexico Utah | Navajo | `turtle-island-us-az-navajo-nation-arizona-new-mexico-utah-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Northwest (45)
<details>
<summary><strong>View All 45 Northwest Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Metlakatla Indian Community Annette Isla | Northwest | `turtle-island-us-ak-metlakatla-indian-community-annette-isla-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Coeur Dalene Tribe | Northwest | `turtle-island-us-id-coeur-dalene-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kootenai Tribe of Idaho | Northwest | `turtle-island-us-id-kootenai-tribe-of-idaho-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nez Perce Tribe | Northwest | `turtle-island-us-id-nez-perce-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Shoshone Bannock Tribes of the Fort Hall | Northwest | `turtle-island-us-id-shoshone-bannock-tribes-of-the-fort-hall-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Salish and Kootenai Tribes | Northwest | `turtle-island-us-mt-confederated-salish-and-kootenai-tribes--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Burns Paiute Tribe | Northwest | `turtle-island-us-or-burns-paiute-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes of Siletz Indians Of | Northwest | `turtle-island-us-or-confederated-tribes-of-siletz-indians-of-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes of the Coos Lower Um | Northwest | `turtle-island-us-or-confederated-tribes-of-the-coos-lower-um-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes of the Grand Ronde C | Northwest | `turtle-island-us-or-confederated-tribes-of-the-grand-ronde-c-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes of the Umatilla Indi | Northwest | `turtle-island-us-or-confederated-tribes-of-the-umatilla-indi-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes of the Warm Springs | Northwest | `turtle-island-us-or-confederated-tribes-of-the-warm-springs--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Coquille Indian Tribe | Northwest | `turtle-island-us-or-coquille-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cow Creek Band of Umpqua Tribe of Indian | Northwest | `turtle-island-us-or-cow-creek-band-of-umpqua-tribe-of-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Klamath Tribes | Northwest | `turtle-island-us-or-klamath-tribes-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Northwestern Band of the Shoshone Nation | Northwest | `turtle-island-us-ut-northwestern-band-of-the-shoshone-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes and Bands of the Yak | Northwest | `turtle-island-us-wa-confederated-tribes-and-bands-of-the-yak-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes of the Chehalis Rese | Northwest | `turtle-island-us-wa-confederated-tribes-of-the-chehalis-rese-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes of the Colville Rese | Northwest | `turtle-island-us-wa-confederated-tribes-of-the-colville-rese-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cowlitz Indian Tribe | Northwest | `turtle-island-us-wa-cowlitz-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hoh Indian Tribe | Northwest | `turtle-island-us-wa-hoh-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Jamestown Sklallam Tribe | Northwest | `turtle-island-us-wa-jamestown-sklallam-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kalispel Indian Community of the Kalispe | Northwest | `turtle-island-us-wa-kalispel-indian-community-of-the-kalispe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lower Elwha Tribal Community | Northwest | `turtle-island-us-wa-lower-elwha-tribal-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lummi Tribe of the Lummi Reservation | Northwest | `turtle-island-us-wa-lummi-tribe-of-the-lummi-reservation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Makah Indian Tribe of the Makah Indian R | Northwest | `turtle-island-us-wa-makah-indian-tribe-of-the-makah-indian-r-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Muckleshoot Indian Tribe | Northwest | `turtle-island-us-wa-muckleshoot-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nisqually Indian Tribe | Northwest | `turtle-island-us-wa-nisqually-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Nooksack Indian Tribe | Northwest | `turtle-island-us-wa-nooksack-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Port Gamble Sklallam Tribe | Northwest | `turtle-island-us-wa-port-gamble-sklallam-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Puyallup Tribe of the Puyallup Reservati | Northwest | `turtle-island-us-wa-puyallup-tribe-of-the-puyallup-reservati-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Quileute Tribe of the Quileute Reservati | Northwest | `turtle-island-us-wa-quileute-tribe-of-the-quileute-reservati-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Quinault Indian Nation | Northwest | `turtle-island-us-wa-quinault-indian-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Samish Indian Nation | Northwest | `turtle-island-us-wa-samish-indian-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sauk Suiattle Indian Tribe | Northwest | `turtle-island-us-wa-sauk-suiattle-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Shoalwater Bay Indian Tribe of the Shoal | Northwest | `turtle-island-us-wa-shoalwater-bay-indian-tribe-of-the-shoal-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Skokomish Indian Tribe | Northwest | `turtle-island-us-wa-skokomish-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Snoqualmie Indian Tribe | Northwest | `turtle-island-us-wa-snoqualmie-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Spokane Tribe of the Spokane Reservation | Northwest | `turtle-island-us-wa-spokane-tribe-of-the-spokane-reservation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Squaxin Island Tribe of the Squaxin Isla | Northwest | `turtle-island-us-wa-squaxin-island-tribe-of-the-squaxin-isla-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Stillaguamish Tribe of Indians of Washin | Northwest | `turtle-island-us-wa-stillaguamish-tribe-of-indians-of-washin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Suquamish Indian Tribe of the Port Madis | Northwest | `turtle-island-us-wa-suquamish-indian-tribe-of-the-port-madis-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Swinomish Indian Tribal Community | Northwest | `turtle-island-us-wa-swinomish-indian-tribal-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tulalip Tribes of Washington | Northwest | `turtle-island-us-wa-tulalip-tribes-of-washington-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Upper Skagit Indian Tribe | Northwest | `turtle-island-us-wa-upper-skagit-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Pacific (103)
<details>
<summary><strong>View All 103 Pacific Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Agua Caliente Band of Cahuilla Indians O | Pacific | `turtle-island-us-ca-agua-caliente-band-of-cahuilla-indians-o-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Alturas Indian Rancheria California | Pacific | `turtle-island-us-ca-alturas-indian-rancheria-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Augustine Band of Cahuilla Indians Calif | Pacific | `turtle-island-us-ca-augustine-band-of-cahuilla-indians-calif-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Bear River Band of the Rohnerville Ranch | Pacific | `turtle-island-us-ca-bear-river-band-of-the-rohnerville-ranch-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Berry Creek Rancheria of Maidu Indians O | Pacific | `turtle-island-us-ca-berry-creek-rancheria-of-maidu-indians-o-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Big Lagoon Rancheria California | Pacific | `turtle-island-us-ca-big-lagoon-rancheria-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Big Pine Paiute Tribe of the Owens Valle | Pacific | `turtle-island-us-ca-big-pine-paiute-tribe-of-the-owens-valle-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Big Sandy Rancheria of Western Mono Indi | Pacific | `turtle-island-us-ca-big-sandy-rancheria-of-western-mono-indi-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Big Valley Band of Pomo Indians of the B | Pacific | `turtle-island-us-ca-big-valley-band-of-pomo-indians-of-the-b-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Bishop Paiute Tribe | Pacific | `turtle-island-us-ca-bishop-paiute-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Blue Lake Rancheria California | Pacific | `turtle-island-us-ca-blue-lake-rancheria-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Bridgeport Indian Colony | Pacific | `turtle-island-us-ca-bridgeport-indian-colony-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Buena Vista Rancheria of Me Wuk Indians | Pacific | `turtle-island-us-ca-buena-vista-rancheria-of-me-wuk-indians--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cabazon Band of Cahuilla Indians Previou | Pacific | `turtle-island-us-ca-cabazon-band-of-cahuilla-indians-previou-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cachil Dehe Band of Wintun Indians of Th | Pacific | `turtle-island-us-ca-cachil-dehe-band-of-wintun-indians-of-th-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cahto Tribe of the Laytonville Rancheria | Pacific | `turtle-island-us-ca-cahto-tribe-of-the-laytonville-rancheria-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cahuilla Band of Indians | Pacific | `turtle-island-us-ca-cahuilla-band-of-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| California Valley Miwok Tribe California | Pacific | `turtle-island-us-ca-california-valley-miwok-tribe-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Campo Band of Diegueno Mission Indians O | Pacific | `turtle-island-us-ca-campo-band-of-diegueno-mission-indians-o-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Capitan Grande Band of Diegueno Mission | Pacific | `turtle-island-us-ca-capitan-grande-band-of-diegueno-mission--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cedarville Rancheria California | Pacific | `turtle-island-us-ca-cedarville-rancheria-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cher Ae Heights Indian Community of The | Pacific | `turtle-island-us-ca-cher-ae-heights-indian-community-of-the--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chicken Ranch Rancheria of Me Wuk Indian | Pacific | `turtle-island-us-ca-chicken-ranch-rancheria-of-me-wuk-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cloverdale Rancheria of Pomo Indians Of | Pacific | `turtle-island-us-ca-cloverdale-rancheria-of-pomo-indians-of--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cold Springs Rancheria of Mono Indians O | Pacific | `turtle-island-us-ca-cold-springs-rancheria-of-mono-indians-o-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Coyote Valley Band of Pomo Indians of Ca | Pacific | `turtle-island-us-ca-coyote-valley-band-of-pomo-indians-of-ca-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Dry Creek Rancheria Band of Pomo Indians | Pacific | `turtle-island-us-ca-dry-creek-rancheria-band-of-pomo-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Elem Indian Colony of Pomo Indians of Th | Pacific | `turtle-island-us-ca-elem-indian-colony-of-pomo-indians-of-th-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Elk Valley Rancheria California | Pacific | `turtle-island-us-ca-elk-valley-rancheria-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Enterprise Rancheria of Maidu Indians Of | Pacific | `turtle-island-us-ca-enterprise-rancheria-of-maidu-indians-of-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ewiiaapaayp Band of Kumeyaay Indians Pre | Pacific | `turtle-island-us-ca-ewiiaapaayp-band-of-kumeyaay-indians-pre-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Federated Indians of Graton Rancheria Ca | Pacific | `turtle-island-us-ca-federated-indians-of-graton-rancheria-ca-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Fort Bidwell Indian Community of the For | Pacific | `turtle-island-us-ca-fort-bidwell-indian-community-of-the-for-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Fort Independence Indian Community of Pa | Pacific | `turtle-island-us-ca-fort-independence-indian-community-of-pa-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Greenville Rancheria | Pacific | `turtle-island-us-ca-greenville-rancheria-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Grindstone Indian Rancheria of Wintun Wa | Pacific | `turtle-island-us-ca-grindstone-indian-rancheria-of-wintun-wa-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Guidiville Rancheria of California | Pacific | `turtle-island-us-ca-guidiville-rancheria-of-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Habematolel Pomo of Upper Lake Californi | Pacific | `turtle-island-us-ca-habematolel-pomo-of-upper-lake-californi-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hoopa Valley Tribe California | Pacific | `turtle-island-us-ca-hoopa-valley-tribe-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hopland Band of Pomo Indians California | Pacific | `turtle-island-us-ca-hopland-band-of-pomo-indians-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Iipay Nation of Santa Ysabel California | Pacific | `turtle-island-us-ca-iipay-nation-of-santa-ysabel-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Inaja Band of Diegueno Mission Indians O | Pacific | `turtle-island-us-ca-inaja-band-of-diegueno-mission-indians-o-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ione Band of Miwok Indians of California | Pacific | `turtle-island-us-ca-ione-band-of-miwok-indians-of-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Jackson Band of Miwuk Indians | Pacific | `turtle-island-us-ca-jackson-band-of-miwuk-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Jamul Indian Village of California | Pacific | `turtle-island-us-ca-jamul-indian-village-of-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Karuk Tribe | Pacific | `turtle-island-us-ca-karuk-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kashia Band of Pomo Indians of the Stewa | Pacific | `turtle-island-us-ca-kashia-band-of-pomo-indians-of-the-stewa-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kletsel Dehe Wintun Nation of the Cortin | Pacific | `turtle-island-us-ca-kletsel-dehe-wintun-nation-of-the-cortin-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Koi Nation of Northern California | Pacific | `turtle-island-us-ca-koi-nation-of-northern-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| La Jolla Band of Luiseno Indians Califor | Pacific | `turtle-island-us-ca-la-jolla-band-of-luiseno-indians-califor-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| La Posta Band of Diegueno Mission Indian | Pacific | `turtle-island-us-ca-la-posta-band-of-diegueno-mission-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lone Pine Paiute Shoshone Tribe | Pacific | `turtle-island-us-ca-lone-pine-paiute-shoshone-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Los Coyotes Band of Cahuilla and Cupeno | Pacific | `turtle-island-us-ca-los-coyotes-band-of-cahuilla-and-cupeno--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lytton Rancheria of California | Pacific | `turtle-island-us-ca-lytton-rancheria-of-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Manchester Band of Pomo Indians of the M | Pacific | `turtle-island-us-ca-manchester-band-of-pomo-indians-of-the-m-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Manzanita Band of Diegueno Mission India | Pacific | `turtle-island-us-ca-manzanita-band-of-diegueno-mission-india-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mechoopda Indian Tribe of Chico Rancheri | Pacific | `turtle-island-us-ca-mechoopda-indian-tribe-of-chico-rancheri-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mesa Grande Band of Diegueno Mission Ind | Pacific | `turtle-island-us-ca-mesa-grande-band-of-diegueno-mission-ind-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Middletown Rancheria of Pomo Indians Of | Pacific | `turtle-island-us-ca-middletown-rancheria-of-pomo-indians-of--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mooretown Rancheria of Maidu Indians Of | Pacific | `turtle-island-us-ca-mooretown-rancheria-of-maidu-indians-of--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Morongo Band of Mission Indians Californ | Pacific | `turtle-island-us-ca-morongo-band-of-mission-indians-californ-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Northfork Rancheria of Mono Indians of C | Pacific | `turtle-island-us-ca-northfork-rancheria-of-mono-indians-of-c-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pala Band of Mission Indians | Pacific | `turtle-island-us-ca-pala-band-of-mission-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Paskenta Band of Nomlaki Indians of Cali | Pacific | `turtle-island-us-ca-paskenta-band-of-nomlaki-indians-of-cali-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pauma Band of Luiseno Mission Indians Of | Pacific | `turtle-island-us-ca-pauma-band-of-luiseno-mission-indians-of-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pechanga Band of Indians Previously List | Pacific | `turtle-island-us-ca-pechanga-band-of-indians-previously-list-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Picayune Rancheria of Chukchansi Indians | Pacific | `turtle-island-us-ca-picayune-rancheria-of-chukchansi-indians-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pinoleville Pomo Nation California | Pacific | `turtle-island-us-ca-pinoleville-pomo-nation-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pit River Tribe California Includes Xl R | Pacific | `turtle-island-us-ca-pit-river-tribe-california-includes-xl-r-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Potter Valley Tribe California | Pacific | `turtle-island-us-ca-potter-valley-tribe-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pulikla Tribe of Yurok People Previously | Pacific | `turtle-island-us-ca-pulikla-tribe-of-yurok-people-previously-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Quartz Valley Indian Community of the Qu | Pacific | `turtle-island-us-ca-quartz-valley-indian-community-of-the-qu-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ramona Band of Cahuilla California | Pacific | `turtle-island-us-ca-ramona-band-of-cahuilla-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Redding Rancheria California | Pacific | `turtle-island-us-ca-redding-rancheria-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Redwood Valley Or Little River Band of P | Pacific | `turtle-island-us-ca-redwood-valley-or-little-river-band-of-p-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Rincon Band of Luiseno Indians Previousl | Pacific | `turtle-island-us-ca-rincon-band-of-luiseno-indians-previousl-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Robinson Rancheria | Pacific | `turtle-island-us-ca-robinson-rancheria-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Round Valley Indian Tribes Round Valley | Pacific | `turtle-island-us-ca-round-valley-indian-tribes-round-valley--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| San Pasqual Band of Diegueno Mission Ind | Pacific | `turtle-island-us-ca-san-pasqual-band-of-diegueno-mission-ind-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Santa Rosa Band of Cahuilla Indians Cali | Pacific | `turtle-island-us-ca-santa-rosa-band-of-cahuilla-indians-cali-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Santa Rosa Indian Community of the Santa | Pacific | `turtle-island-us-ca-santa-rosa-indian-community-of-the-santa-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Santa Ynez Band of Chumash Mission India | Pacific | `turtle-island-us-ca-santa-ynez-band-of-chumash-mission-india-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Scotts Valley Band of Pomo Indians of Ca | Pacific | `turtle-island-us-ca-scotts-valley-band-of-pomo-indians-of-ca-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sherwood Valley Rancheria of Pomo Indian | Pacific | `turtle-island-us-ca-sherwood-valley-rancheria-of-pomo-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Shingle Springs Band of Miwok Indians Sh | Pacific | `turtle-island-us-ca-shingle-springs-band-of-miwok-indians-sh-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Soboba Band of Luiseno Indians Californi | Pacific | `turtle-island-us-ca-soboba-band-of-luiseno-indians-californi-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Susanville Indian Rancheria California | Pacific | `turtle-island-us-ca-susanville-indian-rancheria-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sycuan Band of the Kumeyaay Nation | Pacific | `turtle-island-us-ca-sycuan-band-of-the-kumeyaay-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Table Mountain Rancheria | Pacific | `turtle-island-us-ca-table-mountain-rancheria-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tejon Indian Tribe | Pacific | `turtle-island-us-ca-tejon-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Timbisha Shoshone Tribe | Pacific | `turtle-island-us-ca-timbisha-shoshone-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tolowa Dee Ni Nation | Pacific | `turtle-island-us-ca-tolowa-dee-ni-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Torres Martinez Desert Cahuilla Indians | Pacific | `turtle-island-us-ca-torres-martinez-desert-cahuilla-indians--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tule River Indian Tribe of the Tule Rive | Pacific | `turtle-island-us-ca-tule-river-indian-tribe-of-the-tule-rive-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tuolumne Band of Me Wuk Indians of the T | Pacific | `turtle-island-us-ca-tuolumne-band-of-me-wuk-indians-of-the-t-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Twenty Nine Palms Band of Mission Indian | Pacific | `turtle-island-us-ca-twenty-nine-palms-band-of-mission-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| United Auburn Indian Community of the Au | Pacific | `turtle-island-us-ca-united-auburn-indian-community-of-the-au-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Utu Utu Gwaitu Paiute Tribe of the Bento | Pacific | `turtle-island-us-ca-utu-utu-gwaitu-paiute-tribe-of-the-bento-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Wilton Rancheria California | Pacific | `turtle-island-us-ca-wilton-rancheria-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Wiyot Tribe California | Pacific | `turtle-island-us-ca-wiyot-tribe-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yocha Dehe Wintun Nation California | Pacific | `turtle-island-us-ca-yocha-dehe-wintun-nation-california-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yuhaaviatam of San Manuel Nation Previou | Pacific | `turtle-island-us-ca-yuhaaviatam-of-san-manuel-nation-previou-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yurok Tribe of the Yurok Reservation Cal | Pacific | `turtle-island-us-ca-yurok-tribe-of-the-yurok-reservation-cal-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Rocky Mountain (9)
<details>
<summary><strong>View All 9 Rocky Mountain Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Assiniboine and Sioux Tribes of the Fort | Rocky Mountain | `turtle-island-us-mt-assiniboine-and-sioux-tribes-of-the-fort-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Blackfeet Tribe of the Blackfeet Indian | Rocky Mountain | `turtle-island-us-mt-blackfeet-tribe-of-the-blackfeet-indian--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chippewa Cree Indians of the Rocky Boys | Rocky Mountain | `turtle-island-us-mt-chippewa-cree-indians-of-the-rocky-boys--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Crow Tribe of Montana | Rocky Mountain | `turtle-island-us-mt-crow-tribe-of-montana-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Fort Belknap Indian Community of the For | Rocky Mountain | `turtle-island-us-mt-fort-belknap-indian-community-of-the-for-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Little Shell Tribe of Chippewa Indians O | Rocky Mountain | `turtle-island-us-mt-little-shell-tribe-of-chippewa-indians-o-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Northern Cheyenne Tribe of the Northern | Rocky Mountain | `turtle-island-us-mt-northern-cheyenne-tribe-of-the-northern--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Eastern Shoshone Tribe of the Wind River | Rocky Mountain | `turtle-island-us-wy-eastern-shoshone-tribe-of-the-wind-river-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Northern Arapaho Tribe of the Wind River | Rocky Mountain | `turtle-island-us-wy-northern-arapaho-tribe-of-the-wind-river-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Southern Plains (24)
<details>
<summary><strong>View All 24 Southern Plains Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Iowa Tribe of Kansas and Nebraska | Southern Plains | `turtle-island-us-ks-iowa-tribe-of-kansas-and-nebraska-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kickapoo Tribe of Indians of the Kickapo | Southern Plains | `turtle-island-us-ks-kickapoo-tribe-of-indians-of-the-kickapo-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Prairie Band Potawatomi Nation | Southern Plains | `turtle-island-us-ks-prairie-band-potawatomi-nation-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sac Fox Nation of Missouri in Kansas And | Southern Plains | `turtle-island-us-ks-sac-fox-nation-of-missouri-in-kansas-and-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Absentee Shawnee Tribe of Indians of Okl | Southern Plains | `turtle-island-us-ok-absentee-shawnee-tribe-of-indians-of-okl-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Apache Tribe of Oklahoma | Southern Plains | `turtle-island-us-ok-apache-tribe-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Caddo Nation of Oklahoma | Southern Plains | `turtle-island-us-ok-caddo-nation-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cheyenne and Arapaho Tribes Oklahoma | Southern Plains | `turtle-island-us-ok-cheyenne-and-arapaho-tribes-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Citizen Potawatomi Nation Oklahoma | Southern Plains | `turtle-island-us-ok-citizen-potawatomi-nation-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Comanche Nation Oklahoma | Southern Plains | `turtle-island-us-ok-comanche-nation-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Delaware Nation Oklahoma | Southern Plains | `turtle-island-us-ok-delaware-nation-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Fort Sillchiricahuawarm Springsapache Tr | Southern Plains | `turtle-island-us-ok-fort-sillchiricahuawarm-springsapache-tr-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Iowa Tribe of Oklahoma | Southern Plains | `turtle-island-us-ok-iowa-tribe-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kaw Nation Oklahoma | Southern Plains | `turtle-island-us-ok-kaw-nation-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kickapoo Tribe of Oklahoma | Southern Plains | `turtle-island-us-ok-kickapoo-tribe-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kiowa Tribe Previously Listed As Kiowa I | Southern Plains | `turtle-island-us-ok-kiowa-tribe-previously-listed-as-kiowa-i-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Otoe Missouria Tribe of Indians Oklahoma | Southern Plains | `turtle-island-us-ok-otoe-missouria-tribe-of-indians-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pawnee Nation of Oklahoma | Southern Plains | `turtle-island-us-ok-pawnee-nation-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ponca Tribe of Indians of Oklahoma | Southern Plains | `turtle-island-us-ok-ponca-tribe-of-indians-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Sac Fox Nation Oklahoma | Southern Plains | `turtle-island-us-ok-sac-fox-nation-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tonkawa Tribe of Indians of Oklahoma | Southern Plains | `turtle-island-us-ok-tonkawa-tribe-of-indians-of-oklahoma-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Wichita and Affiliated Tribes Wichita Ke | Southern Plains | `turtle-island-us-ok-wichita-and-affiliated-tribes-wichita-ke-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Alabama Coushatta Tribe of Texas | Southern Plains | `turtle-island-us-tx-alabama-coushatta-tribe-of-texas-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kickapoo Traditional Tribe of Texas | Southern Plains | `turtle-island-us-tx-kickapoo-traditional-tribe-of-texas-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Southwest (25)
<details>
<summary><strong>View All 25 Southwest Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Southern Ute Indian Tribe of the Souther | Southwest | `turtle-island-us-co-southern-ute-indian-tribe-of-the-souther-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ute Mountain Ute Tribe | Southwest | `turtle-island-us-co-ute-mountain-ute-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Jicarilla Apache Nation New Mexico | Southwest | `turtle-island-us-nm-jicarilla-apache-nation-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Mescalero Apache Tribe of the Mescalero | Southwest | `turtle-island-us-nm-mescalero-apache-tribe-of-the-mescalero--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ohkay Owingeh New Mexico | Southwest | `turtle-island-us-nm-ohkay-owingeh-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Acoma New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-acoma-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Cochiti New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-cochiti-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Isleta New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-isleta-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Jemez New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-jemez-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Laguna New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-laguna-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Nambe New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-nambe-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Picuris New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-picuris-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Pojoaque New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-pojoaque-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of San Felipe New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-san-felipe-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of San Ildefonso New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-san-ildefonso-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Sandia New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-sandia-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Santa Ana New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-santa-ana-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Santa Clara New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-santa-clara-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Taos New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-taos-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Tesuque New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-tesuque-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pueblo of Zia New Mexico | Southwest | `turtle-island-us-nm-pueblo-of-zia-new-mexico-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ramah Navajo Chapter of the Navajo Natio | Southwest | `turtle-island-us-nm-ramah-navajo-chapter-of-the-navajo-natio-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Santo Domingo Pueblo | Southwest | `turtle-island-us-nm-santo-domingo-pueblo-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Zuni Tribe of the Zuni Reservation New M | Southwest | `turtle-island-us-nm-zuni-tribe-of-the-zuni-reservation-new-m-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ysleta Del Sur Pueblo | Southwest | `turtle-island-us-tx-ysleta-del-sur-pueblo-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### Western (53)
<details>
<summary><strong>View All 53 Western Repositories</strong></summary>

| Tribe | Region | Repository | Pool | Key Issues |
|-------|--------|------------|------|------------|
| Ak Chin Indian Community | Western | `turtle-island-us-az-ak-chin-indian-community-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Cocopah Tribe of Arizona | Western | `turtle-island-us-az-cocopah-tribe-of-arizona-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Colorado River Indian Tribes of the Colo | Western | `turtle-island-us-az-colorado-river-indian-tribes-of-the-colo-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Fort Mcdowell Yavapai Nation Arizona | Western | `turtle-island-us-az-fort-mcdowell-yavapai-nation-arizona-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Gila River Indian Community of the Gila | Western | `turtle-island-us-az-gila-river-indian-community-of-the-gila--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Havasupai Tribe of the Havasupai Reserva | Western | `turtle-island-us-az-havasupai-tribe-of-the-havasupai-reserva-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hopi Tribe of Arizona | Western | `turtle-island-us-az-hopi-tribe-of-arizona-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Hualapai Indian Tribe of the Hualapai In | Western | `turtle-island-us-az-hualapai-indian-tribe-of-the-hualapai-in-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Kaibab Band of Paiute Indians of the Kai | Western | `turtle-island-us-az-kaibab-band-of-paiute-indians-of-the-kai-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pascua Yaqui Tribe of Arizona | Western | `turtle-island-us-az-pascua-yaqui-tribe-of-arizona-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Salt River Pima Maricopa Indian Communit | Western | `turtle-island-us-az-salt-river-pima-maricopa-indian-communit-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| San Carlos Apache Tribe of the San Carlo | Western | `turtle-island-us-az-san-carlos-apache-tribe-of-the-san-carlo-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| San Juan Southern Paiute Tribe of Arizon | Western | `turtle-island-us-az-san-juan-southern-paiute-tribe-of-arizon-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tohono Oodham Nation of Arizona | Western | `turtle-island-us-az-tohono-oodham-nation-of-arizona-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Tonto Apache Tribe of Arizona | Western | `turtle-island-us-az-tonto-apache-tribe-of-arizona-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| White Mountain Apache Tribe of the Fort | Western | `turtle-island-us-az-white-mountain-apache-tribe-of-the-fort--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yavapai Apache Nation of the Camp Verde | Western | `turtle-island-us-az-yavapai-apache-nation-of-the-camp-verde--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yavapai Prescott Indian Tribe | Western | `turtle-island-us-az-yavapai-prescott-indian-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Chemehuevi Indian Tribe of the Chemehuev | Western | `turtle-island-us-ca-chemehuevi-indian-tribe-of-the-chemehuev-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Fort Mojave Indian Tribe of Arizona Cali | Western | `turtle-island-us-ca-fort-mojave-indian-tribe-of-arizona-cali-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Quechan Tribe of the Fort Yuma Indian Re | Western | `turtle-island-us-ca-quechan-tribe-of-the-fort-yuma-indian-re-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Duckwater Shoshone Tribe Previously List | Western | `turtle-island-us-nv-duckwater-shoshone-tribe-previously-list-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ely Shoshone Tribe of Nevada | Western | `turtle-island-us-nv-ely-shoshone-tribe-of-nevada-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Fort Mcdermitt Paiute and Shoshone Tribe | Western | `turtle-island-us-nv-fort-mcdermitt-paiute-and-shoshone-tribe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Las Vegas Tribe of Paiute Indians of The | Western | `turtle-island-us-nv-las-vegas-tribe-of-paiute-indians-of-the-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Lovelock Paiute Tribe of the Lovelock In | Western | `turtle-island-us-nv-lovelock-paiute-tribe-of-the-lovelock-in-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Moapa Band of Paiute Indians of the Moap | Western | `turtle-island-us-nv-moapa-band-of-paiute-indians-of-the-moap-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Paiute Shoshone Tribe of the Fallon Rese | Western | `turtle-island-us-nv-paiute-shoshone-tribe-of-the-fallon-rese-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Pyramid Lake Paiute Tribe of the Pyramid | Western | `turtle-island-us-nv-pyramid-lake-paiute-tribe-of-the-pyramid-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Reno Sparks Indian Colony Nevada | Western | `turtle-island-us-nv-reno-sparks-indian-colony-nevada-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Shoshone Paiute Tribes of the Duck Valle | Western | `turtle-island-us-nv-shoshone-paiute-tribes-of-the-duck-valle-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Summit Lake Paiute Tribe of Nevada | Western | `turtle-island-us-nv-summit-lake-paiute-tribe-of-nevada-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Te Moak Tribe of Western Shoshone Indian | Western | `turtle-island-us-nv-te-moak-tribe-of-western-shoshone-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Walker River Paiute Tribe of the Walker | Western | `turtle-island-us-nv-walker-river-paiute-tribe-of-the-walker--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Washoe Tribe of Nevada California Carson | Western | `turtle-island-us-nv-washoe-tribe-of-nevada-california-carson-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Winnemucca Indian Colony of Nevada | Western | `turtle-island-us-nv-winnemucca-indian-colony-of-nevada-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yerington Paiute Tribe of the Yerington | Western | `turtle-island-us-nv-yerington-paiute-tribe-of-the-yerington--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Yomba Shoshone Tribe of the Yomba Reserv | Western | `turtle-island-us-nv-yomba-shoshone-tribe-of-the-yomba-reserv-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Paiute Indian Tribe of Utah Cedar Band O | Western | `turtle-island-us-paiute-indian-tribe-of-utah-cedar-band-o-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Paiute Indian Tribe of Utah Indian Peaks | Western | `turtle-island-us-paiute-indian-tribe-of-utah-indian-peaks-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Paiute Indian Tribe of Utah Kanosh Band | Western | `turtle-island-us-paiute-indian-tribe-of-utah-kanosh-band-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Paiute Indian Tribe of Utah Koosharem Ba | Western | `turtle-island-us-paiute-indian-tribe-of-utah-koosharem-ba-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Paiute Indian Tribe of Utah Shivwits Ban | Western | `turtle-island-us-paiute-indian-tribe-of-utah-shivwits-ban-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Moak Tribe of Western Shoshone Indian | Western | `turtle-island-us-te-moak-tribe-of-western-shoshone-indian-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Confederated Tribes of the Goshute Reser | Western | `turtle-island-us-ut-confederated-tribes-of-the-goshute-reser-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Paiute Indian Tribe of Utah Cedar Band O | Western | `turtle-island-us-ut-paiute-indian-tribe-of-utah-cedar-band-o-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Skull Valley Band of Goshute Indians Of | Western | `turtle-island-us-ut-skull-valley-band-of-goshute-indians-of--master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Ute Indian Tribe of the Uintah Ouray Res | Western | `turtle-island-us-ut-ute-indian-tribe-of-the-uintah-ouray-res-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Washoe Tribe of Nevada California Carson | Western | `turtle-island-us-washoe-tribe-of-nevada-california-carson-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Washoe Tribe of Nevada California Dressl | Western | `turtle-island-us-washoe-tribe-of-nevada-california-dressl-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Washoe Tribe of Nevada California Stewar | Western | `turtle-island-us-washoe-tribe-of-nevada-california-stewar-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Washoe Tribe of Nevada California Washoe | Western | `turtle-island-us-washoe-tribe-of-nevada-california-washoe-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |
| Us Washoe Tribe of Nevada California Woodfo | Western | `turtle-island-us-washoe-tribe-of-nevada-california-woodfo-master-litigation` | TBD (valuation pending) | Pending verified research; treaty/land/resource claims (verification required) |

</details>

#### US State & DC Master Frameworks (50)
<details>
<summary><strong>View All 50 US State &amp; DC Master Repositories</strong></summary>

| Jurisdiction | Code | Repository | Pool | Key Issues |
|--------------|------|------------|------|------------|
| Alaska | AK | `turtle-island-us-ak-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Alabama | AL | `turtle-island-us-al-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Arkansas | AR | `turtle-island-us-ar-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Arizona | AZ | `turtle-island-us-az-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| California | CA | `turtle-island-us-ca-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Colorado | CO | `turtle-island-us-co-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Connecticut | CT | `turtle-island-us-ct-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| District of Columbia | DC | `turtle-island-us-dc-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Delaware | DE | `turtle-island-us-de-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Florida | FL | `turtle-island-us-fl-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Georgia | GA | `turtle-island-us-ga-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Iowa | IA | `turtle-island-us-ia-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Idaho | ID | `turtle-island-us-id-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Illinois | IL | `turtle-island-us-il-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Indiana | IN | `turtle-island-us-in-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Kansas | KS | `turtle-island-us-ks-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Kentucky | KY | `turtle-island-us-ky-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Louisiana | LA | `turtle-island-us-la-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Massachusetts | MA | `turtle-island-us-ma-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Maryland | MD | `turtle-island-us-md-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Maine | ME | `turtle-island-us-me-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Michigan | MI | `turtle-island-us-mi-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Minnesota | MN | `turtle-island-us-mn-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Missouri | MO | `turtle-island-us-mo-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Mississippi | MS | `turtle-island-us-ms-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Montana | MT | `turtle-island-us-mt-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| North Carolina | NC | `turtle-island-us-nc-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| North Dakota | ND | `turtle-island-us-nd-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Nebraska | NE | `turtle-island-us-ne-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| New Hampshire | NH | `turtle-island-us-nh-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| New Jersey | NJ | `turtle-island-us-nj-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| New Mexico | NM | `turtle-island-us-nm-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Nevada | NV | `turtle-island-us-nv-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| New York | NY | `turtle-island-us-ny-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Ohio | OH | `turtle-island-us-oh-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Oklahoma | OK | `turtle-island-us-ok-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Oregon | OR | `turtle-island-us-or-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Pennsylvania | PA | `turtle-island-us-pa-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Rhode Island | RI | `turtle-island-us-ri-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| South Carolina | SC | `turtle-island-us-sc-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| South Dakota | SD | `turtle-island-us-sd-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Tennessee | TN | `turtle-island-us-tn-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Texas | TX | `turtle-island-us-tx-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Utah | UT | `turtle-island-us-ut-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Virginia | VA | `turtle-island-us-va-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Vermont | VT | `turtle-island-us-vt-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Washington | WA | `turtle-island-us-wa-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Wisconsin | WI | `turtle-island-us-wi-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| West Virginia | WV | `turtle-island-us-wv-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |
| Wyoming | WY | `turtle-island-us-wy-master-litigation` | TBD (valuation pending) | State-level Indigenous/historical restitution master framework |

</details>

### Turtle Island Self-Determination (Canada &amp; US) — 9 Repositories

<details>
<summary><strong>View All 9 Turtle Island Self-Determination Repositories (7 Canada, 2 US)</strong></summary>

| People / Jurisdiction | State / Actor | Repository | Pool | Status / Notes |
|-----------------------|---------------|------------|------|----------------|
| Prairies Métis | CA (AB/SK/MB) | `turtle-island-ca-ab-sk-mb-prairies-metis-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Wet'suwet'en | CA (BC) | `turtle-island-ca-bc-wetsuweten-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Innu | CA (NL/QC) | `turtle-island-ca-nl-qc-innu-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Nunavut Inuit | CA (NU) | `turtle-island-ca-nu-nunavut-inuit-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Haudenosaunee | CA (ON/QC) | `turtle-island-ca-on-qc-haudenosaunee-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kanien'kehá:ka | CA (QC) | `turtle-island-ca-qc-kanienkehaka-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Cree | CA (SK/MB) | `turtle-island-ca-sk-mb-cree-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Haudenosaunee (Akwesasne) | US (NY) | `turtle-island-us-ny-haudenosaunee-akwesasne-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Lakota Nation | US (SD) | `turtle-island-us-sd-lakota-nation-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |

</details>

---

###  **Africa**  54 Sovereign Jurisdictions

<details>
<summary><strong>View All 54 African Sovereign Jurisdictions (ISO 3166-1 Alpha-2 Mapped)</strong></summary>

| Country | ISO | Repository | Pool | Key Issues |
|---------|-----|------------|------|------------|
| Algeria | DZ | `africa-us-dz-algeria-master-litigation` | TBD (valuation pending) | Hydrocarbons, civil war legacy |
| Angola | AO | `africa-us-ao-angola-master-litigation` | TBD (valuation pending) | Oil/diamonds, civil war |
| Benin | BJ | `africa-us-bj-benin-master-litigation` | TBD (valuation pending) | Democratic transition |
| Botswana | BW | `africa-us-bw-botswana-master-litigation` | TBD (valuation pending) | Diamond economy, stable democracy |
| Burkina Faso | BF | `africa-us-bf-burkina-faso-master-litigation` | TBD (valuation pending) | Sahel crisis, coups |
| Burundi | BI | `africa-us-bi-burundi-master-litigation` | TBD (valuation pending) | Genocide, civil war |
| Cabo Verde | CV | `africa-us-cv-cabo-verde-master-litigation` | TBD (valuation pending) | Climate, diaspora |
| Cameroon | CM | `africa-us-cm-cameroon-master-litigation` | TBD (valuation pending) | Anglophone crisis, oil |
| Central African Republic | CF | `africa-us-cf-central-african-republic-master-litigation` | TBD (valuation pending) | Minerals, conflict |
| Chad | TD | `africa-us-td-chad-master-litigation` | TBD (valuation pending) | Oil, Sahel instability |
| Comoros | KM | `africa-us-km-comoros-master-litigation` | TBD (valuation pending) | Political instability |
| Congo (Republic) | CG | `africa-us-cg-congo-republic-of-the-master-litigation` | TBD (valuation pending) | Oil, civil war |
| Congo (DRC) | CD | `africa-us-cd-congo-democratic-republic-of-the-master-litigation` | TBD (valuation pending) | Cobalt/coltan, wars |
| Cte d'Ivoire | CI | `africa-us-ci-cote-divoire-master-litigation` | TBD (valuation pending) | Cocoa, crises |
| Djibouti | DJ | `africa-us-dj-djibouti-master-litigation` | TBD (valuation pending) | Military bases, port |
| Egypt | EG | `africa-us-eg-egypt-master-litigation` | TBD (valuation pending) | Suez, Nile, revolution |
| Equatorial Guinea | GQ | `africa-us-gq-equatorial-guinea-master-litigation` | TBD (valuation pending) | Oil, human rights |
| Eritrea | ER | `africa-us-er-eritrea-master-litigation` | TBD (valuation pending) | Border war, isolation |
| Eswatini | SZ | `africa-us-sz-eswatini-master-litigation` | TBD (valuation pending) | Monarchy, HIV/AIDS |
| Ethiopia | ET | `africa-us-et-ethiopia-master-litigation` | TBD (valuation pending) | Tigray war, GERD |
| Gabon | GA | `africa-us-ga-gabon-master-litigation` | TBD (valuation pending) | Oil, coup |
| Gambia | GM | `africa-us-gm-gambia-master-litigation` | TBD (valuation pending) | Democratic transition |
| Ghana | GH | `africa-us-gh-ghana-master-litigation` | TBD (valuation pending) | Gold/cocoa, first independence |
| Guinea | GN | `africa-us-gn-guinea-master-litigation` | TBD (valuation pending) | Bauxite, coup |
| Guinea-Bissau | GW | `africa-us-gw-guinea-bissau-master-litigation` | TBD (valuation pending) | Cashew, instability |
| Kenya | KE | `africa-us-ke-kenya-master-litigation` | TBD (valuation pending) | Tech hub, post-election violence |
| Lesotho | LS | `africa-us-ls-lesotho-master-litigation` | TBD (valuation pending) | Water exports |
| Liberia | LR | `africa-us-lr-liberia-master-litigation` | TBD (valuation pending) | First republic, civil wars |
| Libya | LY | `africa-us-ly-libya-master-litigation` | TBD (valuation pending) | Oil, NATO intervention |
| Madagascar | MG | `africa-us-mg-madagascar-master-litigation` | TBD (valuation pending) | Biodiversity, crises |
| Malawi | MW | `africa-us-mw-malawi-master-litigation` | TBD (valuation pending) | Agriculture, lake disputes |
| Mali | ML | `africa-us-ml-mali-master-litigation` | TBD (valuation pending) | Sahel, gold, coups |
| Mauritania | MR | `africa-us-mr-mauritania-master-litigation` | TBD (valuation pending) | Iron ore, slavery legacy |
| Mauritius | MU | `africa-us-mu-mauritius-master-litigation` | TBD (valuation pending) | Financial hub, Chagos/ICJ |
| Morocco | MA | `africa-us-ma-morocco-master-litigation` | TBD (valuation pending) | Western Sahara, phosphate |
| Mozambique | MZ | `africa-us-mz-mozambique-master-litigation` | TBD (valuation pending) | Gas, civil war |
| Namibia | NA | `africa-us-na-namibia-master-litigation` | TBD (valuation pending) | Uranium, German genocide |
| Niger | NE | `africa-us-ne-niger-master-litigation` | TBD (valuation pending) | Uranium, coup |
| Nigeria | NG | `africa-us-ng-nigeria-master-litigation` | TBD (valuation pending) | Oil, Biafra, largest economy |
| Rwanda | RW | `africa-us-rw-rwanda-master-litigation` | TBD (valuation pending) | Genocide, recovery |
| So Tom & Prncipe | ST | `africa-us-st-sao-tome-and-principe-master-litigation` | TBD (valuation pending) | Cocoa, small island |
| Senegal | SN | `africa-us-sn-senegal-master-litigation` | TBD (valuation pending) | Stable democracy |
| Seychelles | SC | `africa-us-sc-seychelles-master-litigation` | TBD (valuation pending) | Tourism, marine resources |
| Sierra Leone | SL | `africa-us-sl-sierra-leone-master-litigation` | TBD (valuation pending) | Blood diamonds, civil war |
| Somalia | SO | `africa-us-so-somalia-master-litigation` | TBD (valuation pending) | State collapse, piracy |
| South Africa | ZA | `africa-us-za-south-africa-master-litigation` | TBD (valuation pending) | Apartheid, gold/platinum |
| South Sudan | SS | `africa-us-ss-south-sudan-master-litigation` | TBD (valuation pending) | Oil, civil war |
| Sudan | SD | `africa-us-sd-sudan-master-litigation` | TBD (valuation pending) | Secession, war, gold |
| Tanzania | TZ | `africa-us-tz-tanzania-master-litigation` | TBD (valuation pending) | Gas, stability |
| Togo | TG | `africa-us-tg-togo-master-litigation` | TBD (valuation pending) | Phosphate, dynasty |
| Tunisia | TN | `africa-us-tn-tunisia-master-litigation` | TBD (valuation pending) | Arab Spring, democracy |
| Uganda | UG | `africa-us-ug-uganda-master-litigation` | TBD (valuation pending) | Oil, Museveni |
| Zambia | ZM | `africa-us-zm-zambia-master-litigation` | TBD (valuation pending) | Copper, debt |
| Zimbabwe | ZW | `africa-us-zw-zimbabwe-master-litigation` | TBD (valuation pending) | Land reform, hyperinflation |

</details>

---

###  **Latin America**  34

<details>
<summary><strong>View All 34 Latin American Jurisdictions</strong></summary>

| Country | ISO | Repository | Pool | Key Issues |
|---------|-----|------------|------|------------|
| Argentina | AR | `latam-us-ar-argentina-master-litigation` | TBD (valuation pending) | Dirty War, debt |
| Bolivia | BO | `latam-us-bo-bolivia-master-litigation` | TBD (valuation pending) | Indigenous rights, gas |
| Brazil | BR | `latam-us-br-brazil-master-litigation` | TBD (valuation pending) | Amazon, dictatorship |
| Chile | CL | `latam-us-cl-chile-master-litigation` | TBD (valuation pending) | Pinochet, neoliberalism |
| Colombia | CO | `latam-us-co-colombia-master-litigation` | TBD (valuation pending) | Conflict, coca |
| Costa Rica | CR | `latam-us-cr-costa-rica-master-litigation` | TBD (valuation pending) | No military, environment |
| Cuba | CU | `latam-us-cu-cuba-master-litigation` | TBD (valuation pending) | Embargo, sovereignty |
| Dominica | DM | `latam-us-dm-dominica-master-litigation` | TBD (valuation pending) | Climate, hurricanes |
| Dominican Republic | DO | `latam-us-do-dominican-republic-master-litigation` | TBD (valuation pending) | Haiti border, sugar |
| Ecuador | EC | `latam-us-ec-ecuador-master-litigation` | TBD (valuation pending) | Oil, Rights of Nature |
| El Salvador | SV | `latam-us-sv-el-salvador-master-litigation` | TBD (valuation pending) | Civil war, gangs |
| Grenada | GD | `latam-us-gd-grenada-master-litigation` | TBD (valuation pending) | US invasion 1983 |
| Guatemala | GT | `latam-us-gt-guatemala-master-litigation` | TBD (valuation pending) | Genocide, civil war |
| Guyana | GY | `latam-us-gy-guyana-master-litigation` | TBD (valuation pending) | Oil, Venezuela border |
| Haiti | HT | `latam-us-ht-haiti-master-litigation` | TBD (valuation pending) | First republic, occupation |
| Honduras | HN | `latam-us-hn-honduras-master-litigation` | TBD (valuation pending) | Coup, migration |
| Jamaica | JM | `latam-us-jm-jamaica-master-litigation` | TBD (valuation pending) | Reparations, debt |
| Mexico | MX | `latam-us-mx-mexico-master-litigation` | TBD (valuation pending) | Drug war, NAFTA |
| Nicaragua | NI | `latam-us-ni-nicaragua-master-litigation` | TBD (valuation pending) | Contra war, Ortega |
| Panama | PA | `latam-us-pa-panama-master-litigation` | TBD (valuation pending) | Canal, invasion |
| Paraguay | PY | `latam-us-py-paraguay-master-litigation` | TBD (valuation pending) | Hydro, Stroessner |
| Peru | PE | `latam-us-pe-peru-master-litigation` | TBD (valuation pending) | Fujimori, Sendero |
| Puerto Rico | PR | `latam-us-pr-puerto-rico-master-litigation` | TBD (valuation pending) | Territory, PROMESA, Maria |
| Saint Kitts & Nevis | KN | `latam-us-kn-saint-kitts-and-nevis-master-litigation` | TBD (valuation pending) | Citizenship by investment |
| Saint Lucia | LC | `latam-us-lc-saint-lucia-master-litigation` | TBD (valuation pending) | Tourism, climate |
| Saint Vincent & Grenadines | VC | `latam-us-vc-saint-vincent-and-the-grenadines-master-litigation` | TBD (valuation pending) | Volcano, climate |
| Suriname | SR | `latam-us-sr-suriname-master-litigation` | TBD (valuation pending) | Bauxite, coups |
| Trinidad & Tobago | TT | `latam-us-tt-trinidad-and-tobago-master-litigation` | TBD (valuation pending) | Oil/gas, crime |
| Uruguay | UY | `latam-us-uy-uruguay-master-litigation` | TBD (valuation pending) | Stable democracy |
| Venezuela | VE | `latam-us-ve-venezuela-master-litigation` | TBD (valuation pending) | Oil, sanctions |
| Antigua & Barbuda | AG | `latam-us-ag-antigua-and-barbuda-master-litigation` | TBD (valuation pending) | Climate, offshore |
| Bahamas | BS | `latam-us-bs-bahamas-master-litigation` | TBD (valuation pending) | Tourism, tax haven |
| Barbados | BB | `latam-us-bb-barbados-master-litigation` | TBD (valuation pending) | Climate, republic |
| Belize | BZ | `latam-us-bz-belize-master-litigation` | TBD (valuation pending) | Guatemala claim |

</details>

---

###  **Asia**  48 Jurisdiction Repositories

<details>
<summary><strong>View All 48 Asian Jurisdiction Repositories (Including Middle East/GCC)</strong></summary>

| Country | ISO | Repository | Pool | Key Issues |
|---------|-----|------------|------|------------|
| Afghanistan | AF | `asia-us-af-afghanistan-master-litigation` | TBD (valuation pending) | War, Taliban, minerals |
| Armenia | AM | `asia-us-am-armenia-master-litigation` | TBD (valuation pending) | Genocide, Karabakh |
| Azerbaijan | AZ | `asia-us-az-azerbaijan-master-litigation` | TBD (valuation pending) | Oil, Karabakh |
| Bahrain | BH | `asia-us-bh-bahrain-master-litigation` | TBD (valuation pending) | Uprising, finance |
| Bangladesh | BD | `asia-us-bd-bangladesh-master-litigation` | TBD (valuation pending) | 1971 genocide, climate |
| Bhutan | BT | `asia-us-bt-bhutan-master-litigation` | TBD (valuation pending) | GNH, hydro |
| Brunei | BN | `asia-us-bn-brunei-master-litigation` | TBD (valuation pending) | Oil, monarchy |
| Cambodia | KH | `asia-us-kh-cambodia-master-litigation` | TBD (valuation pending) | Khmer Rouge, logging |
| China | CN | `asia-us-cn-china-master-litigation` | TBD (valuation pending) | Tibet, Xinjiang, century of humiliation |
| Cyprus | CY | `asia-us-cy-cyprus-master-litigation` | TBD (valuation pending) | Division, gas |
| Georgia | GE | `asia-us-ge-georgia-master-litigation` | TBD (valuation pending) | 2008 war, NATO |
| India | IN | `asia-us-in-india-master-litigation` | TBD (valuation pending) | Partition, Kashmir, largest democracy |
| Indonesia | ID | `asia-us-id-indonesia-master-litigation` | TBD (valuation pending) | 1965 killings, East Timor, palm oil |
| Iran | IR | `asia-us-ir-iran-master-litigation` | TBD (valuation pending) | Revolution, nuclear, sanctions |
| Iraq | IQ | `asia-us-iq-iraq-master-litigation` | TBD (valuation pending) | Wars, oil, ISIS |
| Japan | JP | `asia-us-jp-japan-master-litigation` | TBD (valuation pending) | WWII, occupation, Fukushima |
| Jordan | JO | `asia-us-jo-jordan-master-litigation` | TBD (valuation pending) | Refugees, water |
| Kazakhstan | KZ | `asia-us-kz-kazakhstan-master-litigation` | TBD (valuation pending) | Nuclear tests, Baikonur |
| Kuwait | KW | `asia-us-kw-kuwait-master-litigation` | TBD (valuation pending) | 1990 invasion, fund |
| Kyrgyzstan | KG | `asia-us-kg-kyrgyzstan-master-litigation` | TBD (valuation pending) | Tulip revolutions |
| Laos | LA | `asia-us-la-laos-master-litigation` | TBD (valuation pending) | Secret War, UXO, dams |
| Lebanon | LB | `asia-us-lb-lebanon-master-litigation` | TBD (valuation pending) | Civil war, port blast |
| Malaysia | MY | `asia-us-my-malaysia-master-litigation` | TBD (valuation pending) | 1MDB, palm oil |
| Maldives | MV | `asia-us-mv-maldives-master-litigation` | TBD (valuation pending) | Climate existential |
| Mongolia | MN | `asia-us-mn-mongolia-master-litigation` | TBD (valuation pending) | Mining, democracy |
| Myanmar | MM | `asia-us-mm-myanmar-master-litigation` | TBD (valuation pending) | Rohingya, coup |
| Nepal | NP | `asia-us-np-nepal-master-litigation` | TBD (valuation pending) | Civil war, quakes |
| North Korea | KP | `asia-us-kp-north-korea-master-litigation` | TBD (valuation pending) | Nuclear, sanctions |
| Oman | OM | `asia-us-om-oman-master-litigation` | TBD (valuation pending) | Oil, sultanate |
| Pakistan | PK | `asia-us-pk-pakistan-master-litigation` | TBD (valuation pending) | Partition, nuclear, terror |
| Palestine | PS | `asia-us-ps-palestine-master-litigation` | TBD (valuation pending) | Occupation, ICC/ICJ |
| Philippines | PH | `asia-us-ph-philippines-master-litigation` | TBD (valuation pending) | Marcos, drug war, SCS |
| Qatar | QA | `asia-us-qa-qatar-master-litigation` | TBD (valuation pending) | LNG, blockade, World Cup |
| Saudi Arabia | SA | `asia-us-sa-saudi-arabia-master-litigation` | TBD (valuation pending) | Oil, Yemen, Khashoggi |
| Singapore | SG | `asia-us-sg-singapore-master-litigation` | TBD (valuation pending) | Finance hub, authoritarian |
| South Korea | KR | `asia-us-kr-south-korea-master-litigation` | TBD (valuation pending) | Miracle on Han, democracy |
| Sri Lanka | LK | `asia-us-lk-sri-lanka-master-litigation` | TBD (valuation pending) | Civil war, crisis |
| Syria | SY | `asia-us-sy-syria-master-litigation` | TBD (valuation pending) | War, chemical weapons |
| Taiwan | TW | `asia-us-tw-taiwan-master-litigation` | TBD (valuation pending) | Semiconductors, China claim |
| Tajikistan | TJ | `asia-us-tj-tajikistan-master-litigation` | TBD (valuation pending) | Civil war, remittances |
| Thailand | TH | `asia-us-th-thailand-master-litigation` | TBD (valuation pending) | Coups, forced labor |
| Timor-Leste | TL | `asia-us-tl-timor-leste-master-litigation` | TBD (valuation pending) | Independence 2002 |
| Turkey | TR | `asia-us-tr-turkey-master-litigation` | TBD (valuation pending) | Genocides, Kurds, NATO |
| Turkmenistan | TM | `asia-us-tm-turkmenistan-master-litigation` | TBD (valuation pending) | Gas, neutrality |
| UAE | AE | `asia-us-ae-united-arab-emirates-master-litigation` | TBD (valuation pending) | Diversification, Yemen |
| Uzbekistan | UZ | `asia-us-uz-uzbekistan-master-litigation` | TBD (valuation pending) | Cotton, gold, Aral Sea |
| Vietnam | VN | `asia-us-vn-vietnam-master-litigation` | TBD (valuation pending) | Wars, Agent Orange, Doi Moi |
| Yemen | YE | `asia-us-ye-yemen-master-litigation` | TBD (valuation pending) | War, famine, cholera |

</details>

---

###  **Pacific Islands**  14 Sovereign + 4 US Territories

<details>
<summary><strong>View All 18 Pacific Island Jurisdictions (14 Sovereign + 4 US Territories)</strong></summary>

**Sovereign Nations (14)**

| Country | ISO | Repository | Pool | Key Issues |
|---------|-----|------------|------|------------|
| Papua New Guinea | PG | `pacific-us-pg-papua-new-guinea-master-litigation` | TBD (valuation pending) | Bougainville, mining |
| Fiji | FJ | `pacific-us-fj-fiji-master-litigation` | TBD (valuation pending) | Coups, climate |
| Solomon Islands | SB | `pacific-us-sb-solomon-islands-master-litigation` | TBD (valuation pending) | Tensions, logging |
| Vanuatu | VU | `pacific-us-vu-vanuatu-master-litigation` | TBD (valuation pending) | Cyclones, climate |
| Samoa | WS | `pacific-us-ws-samoa-master-litigation` | TBD (valuation pending) | First independence |
| Tonga | TO | `pacific-us-to-tonga-master-litigation` | TBD (valuation pending) | Never colonized |
| Kiribati | KI | `pacific-us-ki-kiribati-master-litigation` | TBD (valuation pending) | **Sea rise existential** |
| Marshall Islands | MH | `pacific-us-mh-marshall-islands-master-litigation` | TBD (valuation pending) | **67 US nuclear tests** |
| Palau | PW | `pacific-us-pw-palau-master-litigation` | TBD (valuation pending) | Nuclear-free constitution |
| Micronesia (FSM) | FM | `pacific-us-fm-micronesia-fsm-master-litigation` | TBD (valuation pending) | 607 islands, COFA |
| Tuvalu | TV | `pacific-us-tv-tuvalu-master-litigation` | TBD (valuation pending) | **.tv domain, sinking** |
| Nauru | NR | `pacific-us-nr-nauru-master-litigation` | TBD (valuation pending) | Phosphate devastation |
| Cook Islands | CK | `pacific-us-ck-cook-islands-master-litigation` | TBD (valuation pending) | NZ association, seabed mining |
| Niue | NU | `pacific-us-nu-niue-master-litigation` | TBD (valuation pending) | Cyclone Heta |

**US Territories (4)**

| Territory | ISO | Repository | Pool | Key Issues |
|-----------|-----|------------|------|------------|
| Guam | GU | `pacific-us-gu-guam-master-litigation` | TBD (valuation pending) | 1/3 land military, Chamorro rights |
| US Virgin Islands | VI | `pacific-us-vi-us-virgin-islands-master-litigation` | TBD (valuation pending) | Hovensa, hurricanes |
| American Samoa | AS | `pacific-us-as-american-samoa-master-litigation` | TBD (valuation pending) | **Only US nationals**, tuna |
| Northern Mariana Islands | MP | `pacific-us-mp-northern-mariana-islands-master-litigation` | TBD (valuation pending) | Garment exploitation, Yutu |

</details>

---

### Polynesia, New Guinea &amp; Pacific Self-Determination — 11 Repositories

<details>
<summary><strong>View Polynesia (2), New Guinea/West Papua Colonial Masters (5), Bougainville (1), and Pacific Self-Determination (3)</strong></summary>

| People / Jurisdiction | State / Actor | Repository | Pool | Status / Notes |
|-----------------------|---------------|------------|------|----------------|
| Māʻohi Nui (Polynesia) | FR | `moana-polynesia-fr-maohi-nui-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Hawaiʻi (Polynesia) | US (HI) | `moana-polynesia-us-hi-hawaii-master-litigation` | TBD (valuation pending) | Master framework; `moana` retained as native Polynesian term |
| West Papua (Australian/British era) | AU/GB | `pacific-au-west-papua-master-litigation` | TBD (valuation pending) | Historical track: Australia/Britain conduct (1884–1975) |
| New Guinea (German colonial era) | DE | `pacific-de-new-guinea-master-litigation` | TBD (valuation pending) | Historical track: Germany colonial conduct (1884–1914) |
| Kanaky | FR | `pacific-fr-kanaky-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| South Moluccas | ID | `pacific-id-south-moluccas-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| West Papua (Japanese occupation) | JP | `pacific-jp-west-papua-master-litigation` | TBD (valuation pending) | Historical track: Japan occupation (1942–1945) |
| South Moluccas | NL | `pacific-nl-south-moluccas-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| West Papua (Dutch colonial era) | NL | `pacific-nl-west-papua-master-litigation` | TBD (valuation pending) | Historical track: Netherlands colonial conduct (1600s–1962) |
| Bougainville | PG | `pacific-pg-bougainville-master-litigation` | TBD (valuation pending) | Self-determining polity-in-waiting (2019 referendum) |
| New Guinea (Portuguese/Spanish era) | PT/ES | `pacific-pt-new-guinea-master-litigation` | TBD (valuation pending) | Historical track: Portugal/Spain conduct (1526–1700s) |

</details>

---

### Europe (Self-Determination &amp; Restitution) — 11 Repositories

<details>
<summary><strong>View All 11 European Self-Determination Repositories</strong></summary>

| People / Jurisdiction | State / Actor | Repository | Pool | Status / Notes |
|-----------------------|---------------|------------|------|----------------|
| Sámi | FI | `europe-fi-sami-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Ireland | GB | `europe-gb-ireland-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Malta | GB | `europe-gb-malta-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Scotland | GB | `europe-gb-scotland-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Sámi | NO | `europe-no-sami-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Chechnya | RU | `europe-ru-chechnya-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Circassia | RU | `europe-ru-circassia-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Dagestan | RU | `europe-ru-dagestan-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Sámi | RU | `europe-ru-sami-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Tatarstan | RU | `europe-ru-tatarstan-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Sámi | SE | `europe-se-sami-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |

</details>

---

### South America (Self-Determination &amp; Restitution) — 3 Repositories

<details>
<summary><strong>View All 3 South American Self-Determination Repositories</strong></summary>

| People / Jurisdiction | State / Actor | Repository | Pool | Status / Notes |
|-----------------------|---------------|------------|------|----------------|
| Mapuche | AR | `south-america-ar-mapuche-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Mapuche | CL | `south-america-cl-mapuche-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Mapuche | ES | `south-america-es-mapuche-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |

</details>

---

### Africa (Self-Determination &amp; Restitution) — 12 Repositories

<details>
<summary><strong>View All 12 African Self-Determination Repositories</strong></summary>

| People / Jurisdiction | State / Actor | Repository | Pool | Status / Notes |
|-----------------------|---------------|------------|------|----------------|
| Cabinda | AO | `africa-ao-cabinda-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Ambazonia | CM | `africa-cm-ambazonia-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Western Sahara | ES | `africa-es-western-sahara-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Imuhagh (Tuareg) | FR | `africa-fr-imuhagh-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Ambazonia | GB | `africa-gb-ambazonia-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Chagos Islands | GB | `africa-gb-chagos-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Western Sahara | MA | `africa-ma-western-sahara-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Azawad | ML | `africa-ml-azawad-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Azawad | NE | `africa-ne-azawad-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Biafra | NG | `africa-ng-biafra-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Cabinda | PT | `africa-pt-cabinda-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Chagos Islands | US | `africa-us-chagos-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |

</details>

---

### Asia (Self-Determination &amp; Restitution) — 19 Repositories

<details>
<summary><strong>View All 19 Asian Self-Determination Repositories</strong></summary>

| People / Jurisdiction | State / Actor | Repository | Pool | Status / Notes |
|-----------------------|---------------|------------|------|----------------|
| East Turkestan | CN | `asia-cn-east-turkestan-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Southern Mongolia | CN | `asia-cn-southern-mongolia-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Tibet | CN | `asia-cn-tibet-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Palestine | GB | `asia-gb-palestine-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Rohingya | GB | `asia-gb-rohingya-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kashmir | IN | `asia-in-kashmir-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Nagalim | IN | `asia-in-nagalim-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kurdistan / Kurds | IQ | `asia-iq-kurds-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Balochistan | IR | `asia-ir-balochistan-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kurdistan / Kurds | IR | `asia-ir-kurds-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Chin State | MM | `asia-mm-chin-state-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kachin State | MM | `asia-mm-kachin-state-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kawthoolei (Karen) | MM | `asia-mm-kawthoolei-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Rohingya | MM | `asia-mm-rohingya-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Shan State | MM | `asia-mm-shan-state-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Azad Kashmir & Gilgit-Baltistan | PK | `asia-pk-azad-kashmir-gilgit-baltistan-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Balochistan | PK | `asia-pk-balochistan-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kurdistan / Kurds | SY | `asia-sy-kurds-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kurdistan / Kurds | TR | `asia-tr-kurds-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |

</details>

---

### Latin America &amp; Caribbean (Self-Determination &amp; Restitution) — 3 Repositories

<details>
<summary><strong>View All 3 Latin America &amp; Caribbean Self-Determination Repositories</strong></summary>

| People / Jurisdiction | State / Actor | Repository | Pool | Status / Notes |
|-----------------------|---------------|------------|------|----------------|
| Wa'omoni (Kalinago) | AG | `latam-ag-waomoni-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Karukera | FR | `latam-fr-karukera-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Madinina | FR | `latam-fr-madinina-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |

</details>

---

###  **African American Reparations**

<details>
<summary><strong>African American Reparations Jurisdiction</strong></summary>

| Jurisdiction | Repository | Pool | Key Issues |
|--------------|------------|------|------------|
| Descendants of Enslaved Africans (US) | `turtle-island-us-african-american-reparations-master-litigation` | TBD (valuation pending) | 1619-2026, 13th/14th Amendments, H.R. 40, wealth gap 10:1, mass incarceration, environmental racism |
| Portugal | `african-american-pt-reparations-master-litigation` | TBD (valuation pending) | Transatlantic slave trade, colonial rule |
| Netherlands | `african-american-nl-reparations-master-litigation` | TBD (valuation pending) | Dutch colonial slavery, plantation economy |
| United Kingdom | `african-american-gb-reparations-master-litigation` | TBD (valuation pending) | Transatlantic slave trade, colonial rule |
| France | `african-american-fr-reparations-master-litigation` | TBD (valuation pending) | Colonial slavery, indemnity to former enslavers |
| Spain | `african-american-es-reparations-master-litigation` | TBD (valuation pending) | Colonial slavery, imperial extraction |
| Denmark | `african-american-dk-reparations-master-litigation` | TBD (valuation pending) | Danish West Indies, 1917 transfer to US |
| Brazil | `african-american-br-reparations-master-litigation` | TBD (valuation pending) | Largest forced-arrival destination, abolition 1888 |
| Royal African Company | `african-american-actor-royal-african-company-reparations-master-litigation` | TBD (valuation pending) | English chartered slave-trading monopoly |
| Dutch West India Company (WIC) | `african-american-actor-dutch-wic-reparations-master-litigation` | TBD (valuation pending) | Dutch slave-trading and colonial company |

</details>

---

###  **Domestic Victims of US Policy**

<details>
<summary><strong>Domestic Victims of US Policy</strong></summary>

| Jurisdiction | Repository | Pool | Key Issues |
|--------------|------------|------|------------|
| Japanese American Internees | `turtle-island-us-ja-japanese-american-internees-master-litigation` | TBD (valuation pending) | EO 9066, 120K incarcerated, $20K redress incomplete |
| Nuclear Downwinders | `turtle-island-us-dw-nuclear-downwinders-master-litigation` | TBD (valuation pending) | 1,054 tests, 600K+ exposed, RECA partial |
| Guantanamo Detainees | `turtle-island-us-gt-guantanamo-detainees-master-litigation` | TBD (valuation pending) | 780 held, torture, indefinite detention |
| Extraordinary Rendition Victims | `turtle-island-us-er-extraordinary-rendition-victims-master-litigation` | TBD (valuation pending) | 100+ rendered, black sites, no accountability |

</details>

---

###  **Current Events: West Papua**

<details>
<summary><strong>View All 10 West Papua Current-Event Repositories</strong></summary>

| Jurisdiction | Repository | Pool | Key Issues |
|--------------|------------|------|------------|
| West Papua - December 2026 unrest (master) | `pacific-us-west-papua-master-litigation` | TBD (valuation pending) | Master framework for current-event West Papua claims |
| West Papua (historical master) | `pacific-id-west-papua-master-litigation` | TBD (valuation pending) | Regional master litigation framework |
| Belgium - M113 rockets | `pacific-be-west-papua-master-litigation` | TBD (valuation pending) | Arms transfers; verification required |
| Switzerland - small arms | `pacific-ch-west-papua-master-litigation` | TBD (valuation pending) | Arms transfers; verification required |
| Germany - Leopard tanks | `pacific-de-west-papua-master-litigation` | TBD (valuation pending) | Arms transfers; verification required |
| France - Thales arms transfers | `pacific-fr-west-papua-master-litigation` | TBD (valuation pending) | Arms transfers; verification required |
| United Kingdom - BP Tangguh arms | `pacific-gb-west-papua-master-litigation` | TBD (valuation pending) | Arms transfers; verification required |
| Israel - surveillance arms supply | `pacific-il-west-papua-master-litigation` | TBD (valuation pending) | Arms transfers; verification required |
| Serbia - Krusik mortars | `pacific-rs-west-papua-master-litigation` | TBD (valuation pending) | Arms transfers; verification required |
| Russia - arms exports (Biak) | `pacific-ru-west-papua-master-litigation` | TBD (valuation pending) | Arms transfers; verification required |

</details>

---

###  **North America (Self-Determination &amp; Current Event)** — 3 Repositories

<details>
<summary><strong>View All 3 North America Repositories</strong></summary>

| Jurisdiction | State / Actor | Repository | Pool | Key Issues |
|--------------|---------------|------------|------|------------|
| Kalaallit Nunaat | DK | `north-america-dk-kalaallit-nunaat-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Kalaallit Nunaat | US | `north-america-us-kalaallit-nunaat-master-litigation` | TBD (valuation pending) | Self-determination/restitution scaffold (`PENDING_PRIMARY_SOURCE`) |
| Middletown, Iowa - lead azide detonation | US (IA) | `north-america-us-ia-middletown-lead-azide-detonation-master-litigation` | TBD (valuation pending) | Industrial incident; verification required |

</details>

---

###  **Operations & Meta**

<details>
<summary><strong>Organization, Registry and Mirroring Repositories</strong></summary>

| Purpose | Repository | Notes |
|---------|------------|-------|
| Organization profile | `GlobalRestitutionAlliance` | This profile and org-level documents |
| Meta-repo registry | `ops-meta-repo-registry` | Naming contract and machine-readable repository registry |
| Torrent mirroring | `torrent-mirroring` | Fork of ddosecrets/torrent-mirroring: public-archive torrent mirroring guide |

</details>

---

## 3. Litigation Infrastructure & Capabilities

###  **Legal Frameworks by Theater**

| Theater | Primary Legal Instruments | International Fora |
|---------|--------------------------|-------------------|
| **Turtle Island** | 13th/14th Amendments, ICERD, UNDRIP, 370+ Treaties, BIA Trust Responsibility | US Federal Courts, ICJ, IACHR, UNPFII, CERD |
| **Africa** | AU Constitutive Act, ICJ, ICCPR, ICESCR, CEDAW, Maputo Protocol | ACtHPR, ICC, ECOWAS Court, ICJ |
| **Latin America** | ACHR, ICJ, UNCLOS, Bilateral Investment Treaties, NAFTA/USMCA | IACHR, ICJ, ICSID, UN WG on Business & HR |
| **Asia** | ICJ, UNCLOS, ICCPR, ICESCR, ASEAN Human Rights Declaration | ICJ, ITLOS, AICHR, UN Treaty Bodies |
| **Pacific** | COFA, UNCLOS, Nuclear Test Ban, Paris Agreement, CEDAW | ICJ, ITLOS, UNFCCC, UN WG on Pacific |
| **African American** | 13th/14th Amendments, Civil Rights Acts, ICERD, H.R. 40 | US Federal Courts, ICJ, IACHR, CERD, WG-PAD |
| **Domestic Victims** | Constitution, FTCA, Geneva Conventions, CAT, ICCPR | US Courts, ICC, ICJ, UN CAT, WG on Arbitrary Detention |

###  **Repository Capabilities**

Each master litigation repository provides:

| Capability | Description |
|------------|-------------|
| **Crosswalk Matrices** | Instrument-to-claim mapping with valuation models |
| **Federal/ICJ Complaint Templates** | Jurisdiction-specific pleading frameworks |
| **Evidence Vaults** | BIA RG 75, NARA RG 84/59/220, Treaty texts, UN docs |
| **SHA-256 Audit Trails** | Immutable file integrity verification |
| **Git Version Control** | Full audit trail with signed commits |
| **Antigravity AI Framework** | Agent-based legal research automation |
| **Crosswalk Dashboards** | Real-time restitution pool visualization |
| **SHA-256 Verification** | `sha256sum -c VERIFICATION_KEYS/sha256_manifest.txt` |

###  **Verification & Integrity**

```bash
# Clone and verify any repository
git clone https://github.com/GlobalRestitutionAlliance/<repo-name>
cd <repo-name>
git log --oneline --verify-signatures
sha256sum -c VERIFICATION_KEYS/sha256_manifest.txt
git tag -v v1.0.0
```

###  **Technology Stack**

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Version Control** | Git + GPG signed commits | Immutable audit trail |
| **Integrity** | SHA-256 manifests | File integrity verification |
| **Documentation** | Markdown + YAML + CSV | Portable, diffable legal docs |
| **Automation** | Python + GitHub Actions | CI/CD, validation, deployment |
| **AI Research** | Antigravity Framework | Agent-based legal research |
| **Visualization** | Crosswalk Dashboards | Real-time pool tracking |

###  **Scale & Scope**

| Metric | Value |
|--------|-------|
| **Total Repositories** | 899 |
| **Total Files** | 33,000+ |
| **Total Lines** | 2.4M+ |
| **Restitution Pool (Aggregate)** | TBD (valuation pending) |
| **Legal Instruments Mapped** | 2,800+ |
| **Primary Sources Indexed** | 15,000+ |
| **SHA-256 Hashes** | 40,000+ |
| **Regions Covered** | 7 |
| **Continents** | 6 |
| **ISO 3166-1 Jurisdictions** | 193/193 UN members |

---

## Legal Disclaimer

These repositories provide legal research frameworks and templates. They do not constitute legal advice. Communities should engage qualified counsel before filing claims.

## Contributing

We welcome contributions from legal scholars, historians, technologists, and affected communities. See individual repository `CONTRIBUTING.md` files for guidelines.

## Contact

- **Organization**: Global Restitution Alliance
- **Email**: 350351838+GlobalRestitutionAlliance@users.noreply.github.com
- **GitHub**: [github.com/GlobalRestitutionAlliance](https://github.com/GlobalRestitutionAlliance)

---

*Last updated: 2026-12-30 | 899 repositories | `hist`: 820, `curr`: 76, `ops`: 3 | 6 continents | GRA litigation framework parity rollout in progress across all campaign workspaces*