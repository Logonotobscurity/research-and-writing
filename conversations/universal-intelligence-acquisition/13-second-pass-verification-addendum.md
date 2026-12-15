# 13 — Second-Pass Verification Addendum

**Date:** 2026-12-15  
**Applies to:** [11 — Pilot Report](11-pilot-2026-12-15-pan-african-ai-landscape.md) and [12 — Pilot Evidence Ledger](12-pilot-evidence-ledger.md)  
**Purpose:** record a second retrieval pass, strengthen primary-source access, correct overconfident status wording, and preserve unresolved source conflicts.

This addendum is append-only. It does not erase the first-pass record. Where it differs from the initial report, this addendum is the later assessment to use.

## 1. Askya AI Growth Platform — refined assessment

The current Askya programme page search retrieval contains the following programme-specific details:
- 11 named cohort companies;
- selection from 1,250 applications;
- eight-week programme from 26 October to 18 December 2026;
- free participation, no equity and no fees;
- a statement that eligible cohort startups may receive investment up to US$500,000;
- a statement that the next call is for 2027 and will be announced to Askya's list.

The current official page is [Askya AI Growth Platform](https://www.askyainvestment.com/ai-growth-platform). The page returned a detailed search extract on this second pass, but direct page opening still failed in the web retrieval tool.

The canonical official FAQ is [Askya AI Growth Platform FAQ](https://www.askyainvestment.com/ai-growth-platform-faq), not the generic `/faq` path used in the first report. The FAQ search extract describes older details: 10 selected startups, a six-week programme, a 30 September application close, 4 December programme end and possible investment up to US$200,000. Disrupt Africa's 14 December 2026 coverage also reports up to US$200,000: [11 African startups selected for Askya AI Growth Platform](https://disruptafrica.com/2026/12/14/11-african-startups-selected-for-askya-ai-growth-platform/).

**Refined conclusion:** the current programme page is the strongest first-party source for the 2026 cohort's current published details, including the US$500,000 ceiling. The FAQ and contemporaneous media report conflict on the cap and several programme dates. The investment ceiling and any individual startup's eligibility remain unresolved without current written terms. Do not describe either ceiling as an independently verified investment commitment or state that any specific company received the maximum.

**Cohort list on the current official page:** Palete, ChipMango, TOLBI, Intron, Lelapa AI, Hasab AI, Pareto Labs, PowerLabs, Zeeh Africa, Cybervergent and Pewbeam. Disrupt Africa's article provides country attribution and reports six Nigerian startups. Company descriptions, traction, customers, financial health and technical maturity were not verified in this pass.

## 2. MEST — award announcement confirmed; application window refined

The MEST Africa LinkedIn account search retrieval dated 15 December 2026 states that its inaugural AI Startup Program cohort completed seven months of training and four months of incubation and that three ventures secured US$100,000 each in pre-seed funding:
- Omaya Care;
- Rodium AI;
- Afriklang.

This is an official account announcement surfaced in search. Independent reports include:
- [MEST Africa invests $300,000 in three AI startups — TechMoran](https://techmoran.com/2026/12/15/mest-africa-invests-300000-in-three-ai-startups-after-first-accelerator-cohort/), 15 December 2026;
- [MEST Africa backs Omaya Care, Rodium AI, Afriklang — Liners](https://liners.com/news/mest-africa-ai-startup-program-omaya-care-rodium-ai-afriklang), 14 December 2026.

The reports support the announcement details but may share the same source announcement. They do not independently establish bank transfer or disbursement timing. Treat the amount as **announced pre-seed awards**, not independently audited disbursements.

The official MEST programme page is [MEST AI Startup Program](https://meltwater.org/mest-ai-startup-program/). Its general lead statement says the programme is open and applications are live. However, the linked official [Class of 2027 application portal](https://mestaistartupprogram.smapply.us/prog/mest_ai_startup_program_class_of_2027/) explicitly states:
- opens 14 May 2026 at 12:00 GMT;
- application timeline says applications open 19 May 2026;
- deadline 20 July 2026 at 23:59 GMT;
- program start January 2027.

The portal itself is the more specific source for the Class of 2027 window and its deadline has passed as of 15 December 2026. The general programme page does not make clear whether its “applications live” statement refers to a new intake, an outdated lead section, or a later class.

**Refined conclusion:** the Class of 2027 application deadline is past. Whether a different later intake is open is unknown; do not recommend that users apply based only on the general lead statement. Verify a distinct current cohort page and its actual deadline first. The official page says the programme may award up to US$100,000 to high-performing ventures; that programme-level description should not be confused with the actual three announced cohort awards.

## 3. WAXAL — second-pass dataset metadata raises a licence and version question

Google Research's 2026 [WAXAL publication record](https://research.google/pubs/waxal-a-large-scale-multilingual-african-language-speech-corpus/) states:
- 24 African languages;
- more than 14,100 hours total;
- 2,340 hours of transcribed image-prompted natural speech across 19 languages;
- approximately 11,760 untranscribed hours;
- more than 235 hours of studio-quality TTS;
- Google describes the dataset as publicly released under CC-BY-4.0.

Google's [6 March 2026 initial-release blog](https://research.google/blog/waxal-a-large-scale-open-resource-for-african-language-speech-technology/) instead describes an initial release of 27 languages, approximately 1,846 hours of transcribed ASR and more than 565 hours of TTS, also under CC-BY-4.0.

The [Hugging Face dataset page](https://huggingface.co/datasets/google/WaxalNLP) was directly opened on the second pass. Its visible repository metadata shows:
- tasks: Automatic Speech Recognition and Text-to-Speech;
- audio modality;
- language tags including Acoli, Akan and Amharic, plus 26 additional language tags;
- 34 subsets;
- two visible licence tags: `cc-by-sa-4.0` and `cc-by-4.0`;
- an arXiv identifier `2602.02734`;
- the full dataset viewer is unavailable and the page shows a dataset-viewer commit error, with only a preview of rows available.

**Refined conclusion:** the Google publication, initial-release blog and Hugging Face repository metadata are not a single, internally reconciled statistical/licensing statement. Do not convert the visible language tags or subset count into a definitive count of languages or language/task coverage. Do not assume one licence applies identically to all subsets or files. The repository metadata's dual licence tags require inspection of the dataset card, repository files and any per-subset notices before commercial or derivative use. The viewer error means a page preview is not a full audit of dataset contents.

The earlier pilot recommendation to inspect the dataset card and version history remains active, but the task is now more precise: reconcile snapshot/version, language-to-subset mapping, ASR/TTS distribution, licence-to-file mapping, attribution/share-alike conditions, consent and provenance statements, and data availability. In particular, verify Yoruba, Nigerian Pidgin and relevant code-switching coverage from actual records rather than inferring it from the corpus's continental scope.

## 4. AFRIDATA — project and procurement status remains bounded

The USTDA press release [USTDA Backs AI-Ready Data Center Development in Nigeria](https://ustda.gov/ustda-backs-ai-ready-data-center-development-in-nigeria/), dated 23 September 2026, states that USTDA signed an agreement with INFRAGORA for a feasibility study supporting proposed data centres in Lagos and Delta States. It says the study will undertake technical and financial assessments and help assess requirements for implementation financing.

The USTDA [AFRIDATA Nigeria Data Center Feasibility Study](https://ustda.gov/business_opp_oversea/afridata-nigeria-data-center-feasibility-study/) page describes planned combined capacity of 60–70 MW, with room for a 100 MW target, and a US$1.87 million study grant. The specific opportunity text says the grantee invited qualified U.S. firms and gives a proposal deadline of 13 October 2026 at 6 p.m. Eastern.

A separate indexed USTDA regional listing surfaced a 15 November–25 December 2026 listing window alongside the AFRIDATA opportunity text, while that opportunity's detailed text continued to state the 13 October deadline. This is an unresolved listing/status inconsistency. No amended deadline or reopening notice was verified in this pass.

**Refined conclusion:** the feasibility-study agreement is verified as an announcement; the planned capacity remains a project target, not installed capacity. The specific RFP text's stated deadline has passed, but the separate regional listing produces enough ambiguity that current procurement status should be checked against an official amendment or direct USTDA confirmation before saying the opportunity is definitively closed or still open. The notice invites qualified U.S. firms for the feasibility-study assignment; it does not establish a direct procurement entitlement for LOG_ON or other Nigerian service providers.

## 5. Corrections to use in the first pilot

| Topic | First-pass wording / issue | Second-pass assessment |
|---|---|---|
| Askya investment cap | US$200k vs US$500k unresolved | Current Askya programme page says up to US$500k; older official FAQ and 14 Dec media article say up to US$200k. Preserve conflict; current programme-specific page has precedence for the current cohort, but seek written terms before relying on the amount. |
| Askya FAQ URL | Generic `/faq` path | Correct canonical path is `/ai-growth-platform-faq`. |
| Askya cohort | Country list was taken mainly from media coverage | Current official programme page gives the 11-name list. Use it as the primary cohort roster; verify each entity separately. |
| MEST awards | Multiple reports; disbursement unclear | Official account announcement plus exact TechMoran/Liners links. Status is announced awards; bank transfer not independently verified. |
| MEST applications | General page says live; specific timeline past | Class of 2027 portal explicitly closed 20 July 2026. Whether another intake is open is unknown. |
| WAXAL | Two Google snapshot statistics | Preserve 27-language initial-release blog versus 24-language 2026 paper; HF page also shows 34 subsets, multiple language tags and two licence tags. Dataset version and licence mapping need further inspection. |
| AFRIDATA RFP | Stated 13 October deadline treated as past | Detailed opportunity text says 13 October; regional listing search extract carries a later 15 Nov–25 Dec window. Current status is unresolved pending authoritative amendment/confirmation. |

## 6. New evidence IDs

Append these to the evidence registry; do not replace the original source IDs.

| Source ID | Source | Why added |
|---|---|---|
| `SRC-2026-011` | [Askya current AI Growth Platform page](https://www.askyainvestment.com/ai-growth-platform) | Detailed current programme content, 11-name cohort list, 1,250 applications, Dec 18 end date and US$500k investment statement. Search extract; direct open failed. |
| `SRC-2026-012` | [Askya current programme FAQ](https://www.askyainvestment.com/ai-growth-platform-faq) | Establishes the older 10-startup/six-week/US$200k description and dated timeline discrepancy. |
| `SRC-2026-013` | [MEST official LinkedIn account](https://ng.linkedin.com/school/mestafrica/) | Official 15 December cohort completion and award announcement surfaced in search. Direct open failed. |
| `SRC-2026-014` | [MEST Class of 2027 application portal](https://mestaistartupprogram.smapply.us/prog/mest_ai_startup_program_class_of_2027/) | Exact dated application opening and deadline; direct page opened. |
| `SRC-2026-015` | [TechMoran MEST award report](https://techmoran.com/2026/12/15/mest-africa-invests-300000-in-three-ai-startups-after-first-accelerator-cohort/) | Exact article URL for 15 December report. |
| `SRC-2026-016` | [Liners MEST award report](https://liners.com/news/mest-africa-ai-startup-program-omaya-care-rodium-ai-afriklang) | Exact article URL for 14 December report. |
| `SRC-2026-017` | [Hugging Face WAXAL repository](https://huggingface.co/datasets/google/WaxalNLP) | Directly inspected visible metadata for tasks, language tags, subsets, licence tags and dataset-viewer limitation. |
| `SRC-2026-018` | [USTDA regional Africa listing](https://ustdadevweb.app.cloud.gov/regions/sub-saharan-africa/) | Search extract shows a 15 Nov–25 Dec listing window with AFRIDATA text; access failed and the deadline discrepancy remains unresolved. |

## 7. Confidence and next decision

The second pass improves confidence in the existence and wording of the referenced announcements and pages. It does not resolve all underlying real-world outcomes.

Do not yet:
- value Askya cohort companies using the disputed investment ceiling;
- assume MEST award money has been transferred;
- use WAXAL commercially without verifying the applicable licence for the exact files/subsets;
- treat AFRIDATA as built, financed for construction, or as an open procurement opportunity for LOG_ON.

The next best work is the same P1 verification queue, updated to include WAXAL file-level rights and the official AFRIDATA deadline amendment/status check. 
