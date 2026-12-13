# Ad Angle Generator

An open-source Claude Skill that helps marketers develop genuinely differentiated, evidence-backed advertising angles.

Ad Angle Generator turns product briefs, audience profiles, customer feedback and existing advertisements into a structured bank of advertising angles. It separates real strategic differences from superficial rewrites and holds back any angle whose central idea depends on missing evidence. It scores the remaining angles against fixed anchors, recommends angles separately for interest and for answering objections, and turns the selected angles into creative testing briefs with a budget check and decision rules.

It is built around one principle: **find different reasons for an audience to care, not different ways to say the same thing.**

Current version: **2.2**.

---

## Contents

- [What It Does](#what-it-does)
- [What It Will Not Do](#what-it-will-not-do)
- [What's New in 2.2](#whats-new-in-22)
- [Installation](#installation)
- [Usage](#usage)
- [Output Structure](#output-structure)
- [Folder Structure](#folder-structure)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [License](#license)

---

## What It Does

| Capability | Description |
|---|---|
| Audience intelligence | Extracts pain points, desired outcomes, motivations, objections, use cases and decision triggers, keeping supplied facts separate from inferences. |
| Angle discovery | Generates angles across 10 strategic categories, from Pain-Point Angles to Social-Proof Angles, using only the categories that fit the product and evidence. |
| Evidence gate | Checks every candidate angle before it is scored. An angle whose central proposition needs evidence you have not supplied is held, not scored and never recommended. Where possible it is rewritten as an evidence-safe revised angle, shown side by side with the original. |
| Differentiation analysis | Compares angles on seven strategic dimensions and classifies each as DISTINCT, PARTIALLY OVERLAPPING or HIGHLY SIMILAR. Merges or redesigns angles that are only rewordings of each other. |
| Existing-ad comparison | Maps supplied advertisements into saturated, used and unused territories. Drops close repeats of existing ads, or keeps them as labelled iterations only when you ask to iterate on an ad. |
| Anchored scoring | Scores each angle out of 100 across five criteria, each with defined low, medium and high anchors and fixed points within each band, so the same evidence situation gets the same score in any project. |
| Recommendation logic | Separates Interest angles (a reason to care, for new audiences) from Objection angles (an answer to hesitation, for warm audiences), ranks each group separately, and records why each angle is tested now, next round or not this round. |
| Evidence protection | Labels every insight and claim as SUPPORTED, INFERRED or REQUIRES EVIDENCE, separates product features from benefits that need proof, and lists the evidence needed for each unsupported claim. |
| Hooks and messaging | Writes three angle-specific hooks for every angle in the bank. For each angle selected for testing, adds video opening lines, a central message and notes for other formats inside its brief. |
| Creative testing briefs | Produces a test plan, a conversion floor and budget check for each test, a minimum duration and a stop point agreed by you before launch, decision rules including inconclusive outcomes, and a compact brief per selected angle. Without a budget and cost history, selected angles are marked "Provisionally recommended — budget verification required", not "Test now". |

## What It Will Not Do

The Skill is designed to refuse to invent proof. It will not create:

- Product features, benefits, pricing or offers
- Testimonials, reviews, quotes or customer stories presented as real
- Statistics, ratings, customer numbers or results
- Certifications, awards or endorsements
- Competitor comparisons or market leadership claims
- Guarantees, or clinical, health, safety or environmental claims
- Costs per conversion, conversion rates, statistical confidence or sample sizes presented as guaranteeing a reliable test

If a claim would strengthen an angle but has not been supplied, the Skill flags it as REQUIRES EVIDENCE and explains what is needed. An angle whose central proposition requires evidence fails the evidence gate and is never recommended for testing until that evidence is supplied, whatever its potential. Test results are never treated as evidence that a claim is true.

See [references/evidence-policy.md](references/evidence-policy.md) for the full policy.

## What's New in 2.2

Version 2.2 keeps the 2.0 architecture: the 10 angle categories, the 7 differentiation dimensions, the 3 differentiation classifications, the 3 evidence labels and the 8-part output.

Release history: version 2.1 was an internal development version and was not released on its own. Its changes, with later corrections, are part of 2.2. The list below therefore compares 2.2 with 2.0. It changes six things:

1. **Evidence gate.** Every candidate is checked before scoring. Angles that fail are held, with no score, including angles that imply the product suits different users when no specification shows it. An evidence-safe revision gets its own ID and is shown against the original.
2. **Scoring anchors.** All five criteria have low, medium and high anchors and fixed points within each band, so no point is chosen by feel. Evidence availability and creative testing potential are scored independently, and consistency rules stop scores overriding evidence restrictions.
3. **Testing methodology.** Each test now has a conversion floor (stated as an assumption), a budget sufficiency check, a minimum duration, a stop point that you agree before launch, decision rules and an inconclusive outcome. No statistical confidence, sample size or stop point is invented, and no angle is marked "Test now" while the budget cannot be assessed.
4. **Output compression.** Each piece of information has one primary location, and other sections refer to it by angle ID, test number or checklist row.
5. **Recommendation logic.** The gate runs before ranking. Interest and Objection angles are ranked separately, and every angle gets a decision and a reason.
6. **Existing-ad controls.** A headline or copy line alone does not make an existing ad a valid test control. Before an existing ad is used as a control, the Skill checks that the actual creative is available and that its format, audience, offer, placement and other conditions are comparable. Otherwise it is marked as an unverified comparison candidate, with the information still needed, and the Skill recommends obtaining the creative or testing the new angles against one another.

---

## Installation

The Skill is distributed in two forms. They contain the same files, arranged differently:

- **The GitHub source repository** is the folder you edit and contribute to. Use it for Claude Code.
- **The `.skill` installation package** (`ad-angle-generator.skill`) is a single file for uploading to the Claude apps.

### Source repository structure

The repository is a folder named after the Skill, `ad-angle-generator`, with `SKILL.md` directly inside it (see [Folder Structure](#folder-structure)). Download it, either with Git:

```bash
git clone https://github.com/<owner>/ad-angle-generator.git
```

or as a ZIP from the repository page (**Code → Download ZIP**). Replace `<owner>` with the account or organisation that hosts the repository. A ZIP downloaded from GitHub is a copy of the source. It is not the `.skill` installation package.

### The `.skill` installation package

`ad-angle-generator.skill` is a ZIP archive with `SKILL.md` at its root. There is no parent folder inside it:

```
ad-angle-generator.skill
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── angle-framework.md
│   ├── differentiation-rules.md
│   └── evidence-policy.md
└── examples/
    └── sample-output.md
```

To build it from the source, zip the contents of the `ad-angle-generator` folder, not the folder itself. Then name the archive `ad-angle-generator.skill`. Open the archive to check it: `SKILL.md` must appear at the top level, not inside a folder.

### Claude apps (Claude.ai and desktop)

1. Make sure Skills are available on your plan and enabled in your settings. Skills require code execution to be enabled.
2. In Claude, open **Settings**, find the Skills section (under Capabilities), and upload `ad-angle-generator.skill`.
3. Make sure the Skill is switched on.

Menu names and availability can change. If the steps above do not match what you see, refer to Anthropic's current documentation on using Skills in Claude.

### Claude Code

Copy the folder into a Skills directory.

For all your projects (personal Skills):

```bash
# macOS / Linux
mkdir -p ~/.claude/skills
cp -r ad-angle-generator ~/.claude/skills/
```

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills"
Copy-Item -Recurse ad-angle-generator "$env:USERPROFILE\.claude\skills\"
```

For a single project (shared with everyone who uses the project):

```bash
mkdir -p .claude/skills
cp -r ad-angle-generator .claude/skills/
```

The result should be `.claude/skills/ad-angle-generator/SKILL.md`. Start a new Claude Code session so the Skill is picked up.

### Checking that it works

Ask Claude something the Skill is designed for, for example: *"Use the Ad Angle Generator skill to develop advertising angles for this product brief."* Claude should load the Skill and follow its output structure.

---

## Usage

Claude uses the Skill automatically when a request matches its purpose: creating advertising strategies, discovering new creative territories, identifying repetitive ad concepts or preparing creative testing briefs. You can also ask for it by name.

### What to provide

Provide whatever you have. None of these is required on its own, but the more relevant material you supply, the more of the output can be SUPPORTED rather than INFERRED.

- **Product or service brief:** features, verified benefits, pricing, positioning
- **Target audience:** segments, motivations, decision factors
- **Customer feedback:** reviews, testimonials, survey responses, FAQs, complaints, sales notes
- **Existing advertisements:** ad copy, headlines, scripts, creative descriptions, landing page messaging
- **Campaign objective:** for example lead generation, sales, app installs or trial starts
- **Testing inputs:** test budget, available time, and your historical cost per purchase, trial start or lead. Without them the Skill still plans the tests, but marks the budget check "cannot assess" and the selected angles "Provisionally recommended — budget verification required".

### Example prompt

```text
Use the Ad Angle Generator skill.

Product brief:
Example Meal Planner is a meal-planning app for households. It builds a
weekly meal plan from each household member's preferences, creates a
shopping list grouped by supermarket aisle, lets users swap any meal in
one tap, and shows an estimated total for the week's shopping against a
budget the user sets. 14-day free trial, then a monthly subscription.

Audience: working-parent households with children aged 5 to 12.
Objective: free trial starts from paid social.
Testing: £4,000 for this round; last quarter's cost per trial start
was about £12.

Customer reviews:
- "Planning on Sunday means I don't have to think about dinner during the week."
- "The shopping list is sorted by aisle, so the supermarket trip is much quicker."
- "Took a while to set up all our preferences, but worth it once done."

Existing ads:
- "Dinner planned in minutes. Try free for 14 days."
- "Save hours every week on meal planning."

Give me differentiated angles, compare them against our existing ads,
and write testing briefs for the strongest ones.
```

### Example output (excerpt)

The excerpt below comes from the full worked example in [examples/sample-output.md](examples/sample-output.md). The product and all inputs are fictional.

> **A3. Know the Total Before You Shop**
>
> Desired-Outcome Angles · control over spending · **Role:** Interest · **Gate:** PASS
>
> **Core proposition:** For budget-conscious households, Example Meal Planner shows an estimated total for the week's shopping against a budget they set, before they shop. SUPPORTED.
>
> **Evidence:** Reason to believe: the weekly budget and estimated total (SUPPORTED, brief), corroborated by R5. Any total on screen implies some accuracy (row 5), so the copy always says "estimated" and never implies savings.
>
> **Differentiation:** DISTINCT. Closest to: E4 ("Budget tracking" card). Shared: product benefit. Differs: problem, motivation, outcome and proposition.
>
> **Scores:** 28 · 17 · 18 · 11 · 10 = **84 (strong)**

The same example shows the evidence gate at work. A time-saving idea that repeats existing ads and depends on an unsupported claim ("saves hours every week") is held, with no score. Its evidence-safe revision, built on a supplied recipe filter, appears as a separate angle beside the original. It scores lowest and is not tested this round. The example also shows a budget check that finds the first test plan insufficient and replaces it with one that fits.

---

## Output Structure

A full angle strategy follows the same eight-part structure. Narrower requests, such as checking claims or reviewing existing ads, return only the relevant parts.

1. **Campaign Overview:** a short summary first, then product, audience, objective, testing inputs, available inputs and information gaps
2. **Audience Intelligence:** supplied facts (with a feature-to-claim table when features are supplied) and inferred insights, shown separately
3. **Advertising Angle Bank:** an entry for each angle that passed the evidence gate (role, insight, proposition, evidence, differentiation, scores and three hooks), then one table of held, merged and dropped candidates
4. **Existing Creative Overlap Analysis:** existing messages, a territory map of saturated, used and unused territories, and how new angles relate to existing ads
5. **Recommended Advertising Angles:** one decision table for Interest angles and one for Objection angles, with the reason for each decision
6. **Creative Testing Briefs:** a test plan, test requirements (conversion floor, budget check, duration), decision rules, then a compact brief per angle selected for testing
7. **Evidence Checklist:** every unsupported claim and the evidence needed, plus placeholders, contradictions, usage conditions and regulated-claim review
8. **Strategic Recommendations:** the strongest opportunities and next steps

Each piece of information has one primary location. Other sections refer to it by angle ID, test number or checklist row.

### Scoring at a glance

| Criterion | Maximum | High | Medium | Low |
|---|---:|---|---|---|
| Strategic distinctiveness | 30 | 22–30 | 12–21 | 0–11 |
| Audience relevance | 25 | 20–25 | 13–19 | 0–12 |
| Emotional/functional relevance | 20 | 16–20 | 10–15 | 0–9 |
| Evidence availability | 15 | 12–15 | 7–11 | 3–6 |
| Creative testing potential | 10 | 8–10 | 5–7 | 0–4 |
| **Overall angle score** | **100** | | | |

Overall angle score: 80–100 Strong, 65–79 Promising, 50–64 Moderate, below 50 Weak. Totals 5 points or fewer apart are treated as ties. Angles that fail the evidence gate are not scored at all, so no score can make them testable. Scores are internal prioritisation heuristics, not predictions of campaign performance. See section 6 of [SKILL.md](SKILL.md) for the anchors and consistency rules.

---

## Folder Structure

This is the layout of the source repository. The `.skill` installation package contains the same files, with no parent folder (see [Installation](#installation)).

```
ad-angle-generator/
├── SKILL.md                          Skill instructions and metadata (loaded by Claude)
├── README.md                         This file
├── LICENSE                           MIT License
├── references/
│   ├── angle-framework.md            Strategic foundations, angle categories, insight-to-angle process, judgement-score placement
│   ├── differentiation-rules.md      Comparison dimensions, classification, existing-ad method, merge rules, distinctiveness placement
│   └── evidence-policy.md            Evidence labels, claim rules, never-invent list, evidence scoring, the evidence gate
└── examples/
    └── sample-output.md              Complete worked example using a fictional product
```

`SKILL.md` tells Claude when to read each reference file, so the detailed guidance is only loaded when the relevant task comes up. README.md and LICENSE are for people reading the repository; Claude does not need them to run the Skill.

---

## Limitations

- **Not performance-tested.** The Skill has not been independently tested for advertising performance. Its scores and recommendations are structured strategic judgements, not forecasts. Validate angles through your own creative testing.
- **Test thresholds are planning conventions.** The default floor of 50 conversions per variant and the 7-day minimum duration are common practitioner conventions, not statistical guarantees. They detect only large differences. For precise sample sizes, run a power calculation with your own baseline conversion rate and confidence level.
- **Budget checks depend on your cost history.** The Skill sizes tests from the cost per conversion you supply. Actual costs during a test may differ, so the Skill states the cost at which each test stops being readable.
- **Works only with what you supply.** The Skill cannot verify that supplied material is true. SUPPORTED means "supported by supplied material", not independently verified.
- **Overlap analysis is limited to supplied ads.** The Skill does not search the market, and never claims an angle is unique beyond the material provided.
- **Scoring still involves judgement.** Fixed points remove the choice within a band, but deciding which band applies, and whether a dimension is SAME, RELATED or DIFFERENT, is still a judgement. When little customer material is supplied, many angles land on the same points; treat totals 5 points or fewer apart as ties rather than reading meaning into small gaps.
- **Not legal or regulatory advice.** Claims in regulated areas, such as health, finance, children's products or environmental claims, should be reviewed by someone qualified before publication.
- **Output quality depends on input quality.** Thin or contradictory inputs lead to more INFERRED insights, more REQUIRES EVIDENCE flags and more held angles.
- **Human review is required.** Check all output before it is used in live advertising.

---

## Contributing

Contributions are welcome. Useful contributions include:

- Clearer instructions or examples in the reference files
- Additional worked examples using fictional products
- Corrections where the Skill's rules are inconsistent or ambiguous

When contributing, please:

- Keep terminology consistent with `SKILL.md`: the three evidence labels (SUPPORTED, INFERRED, REQUIRES EVIDENCE), the evidence gate (PASS, FAIL), the three differentiation classifications (DISTINCT, PARTIALLY OVERLAPPING, HIGHLY SIMILAR), the two angle roles (Interest, Objection) and the 10 angle category names.
- Do not add real brands, real customer data, real performance figures or unverified claims to examples. Label all example material as fictional.
- Keep section numbering in `SKILL.md` stable, because the reference files refer to it.
- Keep `SKILL.md` concise and move detailed guidance into the reference files.

Open an issue to discuss larger changes before submitting a pull request.

---

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Ad Angle Generator contributors.
