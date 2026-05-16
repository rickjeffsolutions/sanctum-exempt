# SanctumExempt — Compliance Reference Notes
**Internal use only. Do not distribute outside the team.**

Last updated: 2026-02-11 (me, at like 1am, after the v1.3 incident)
Needs review before v2. See bottom.

---

## IRS Publication 1828 — Quick Reference

Churches and religious organizations have a weird carve-out from the usual 501(c)(3) application process — they don't have to file Form 1023 to be tax-exempt. This is Publication 1828 territory and it bites us every time a new client onboards.

Key stuff we actually care about:

- **Automatic exemption**: Churches are exempt under §501(c)(3) by statute. They don't apply. They don't get a determination letter. This breaks our onboarding flow in three places (see CR-2291).
- **UBI (Unrelated Business Income)**: Even exempt orgs owe tax on unrelated business income. This is the *entire reason SanctumExempt exists*. Form 990-T. Don't forget this.
- **Integrated auxiliaries**: Schools, missions, etc. that are "integrated auxiliaries" of a church also get automatic exemption. The definition here is genuinely ambiguous. Pub 1828 pp. 31-33.
- **Self-declared exemption vs. IRS recognition**: We need to handle both cases. Right now the `exemption_status` field only has `"recognized"` and `"pending"` — we need a `"statutory"` type. JIRA-8827.

The IRS does not maintain a complete public list of automatically exempt churches. This is a known gap in our data model. TODO: ask Dmitri about the GuideStar integration and whether it helps here at all.

### 990-T Filing Thresholds

Gross UBI > $1,000 triggers the 990-T requirement. We hardcode this. It hasn't changed since forever but I should probably make it configurable anyway. See `src/thresholds.py`.

Private foundations have different rules — they always file 990-PF, not 990-T. Make sure the entity_type routing handles this. It does now but it was broken until March 14.

---

## State-Level Exemption — Notes

This is the nightmare section. Every state does this differently.

### California

- Orgs need *both* federal and state exemption (FTB 3500 or 3500A for the streamlined version)
- Property tax exemption is a whole separate thing — BOE Form 267
- California does NOT automatically follow federal determination. This trips people up.

### Texas

**ask Linda about the Texas thing before v2 ships**

Seriously. There was something about the franchise tax exemption and whether churches need to affirmatively file with the Comptroller or if the federal determination carries over. Linda had a note from some CPA she talked to in November. I cannot find the email. It might affect like 40% of our TX client base.

Also: Texas has a sales tax exemption for religious orgs (Form AP-209) that is completely separate from income tax exemption. We don't handle this at all currently and clients keep asking. Probably v2.1 at earliest.

### New York

- EPTL registration required for most charitable orgs
- Religious corporations are exempt from EPTL registration (Religious Corporations Law §2-b) but NOT from the AG's charitable solicitation rules if they're fundraising publicly
- The line between "religious" and "charitable" activity matters a lot here. We don't model this distinction well.

### Florida

FL is actually pretty clean — follows federal determination, Form DR-5 for sales tax. Nothing weird. Refreshing.

### Pennsylvania

Purely statutory, no standard form, heavily fact-specific. I gave up trying to fully model PA. There's a note in the code somewhere. 不要问我为什么.

---

## UBTI Calculation Notes

Unrelated Business Taxable Income is harder than it looks.

- Debt-financed income rules (§514) interact weirdly with investment income
- The "convenience exception" for certain member services is real and clients claim it too aggressively
- Siloing rules post-TCJA (2017) — each UBI activity has to be calculated separately. No more offsetting losses across activities. This was a big deal. We implemented it in v0.9 but there were bugs until v1.1. I think it's right now. думаю.
- Parking/transit fringe benefits as UBTI — this was §512(a)(7), added by TCJA, then repealed in 2019. Make sure we're NOT calculating this anymore. There was a version that did. Kill it if you find it.

---

## Forms We Support (as of v1.3)

| Form | Description | Status |
|------|-------------|--------|
| 990 | Return of Organization | ✓ full support |
| 990-EZ | Short form return | ✓ full support |
| 990-N | e-Postcard (small orgs) | ✓ read-only |
| 990-T | UBI tax return | ✓ partial (Schedule A gaps) |
| 990-PF | Private foundation | ⚠ beta, do not sell |
| 1023 | Application for exemption | ✗ out of scope |
| 1023-EZ | Streamlined application | ✗ out of scope |

Schedule A on the 990-T is half-done. #441. Blocked since March 14 because the IRS changed the layout and I can't find a machine-readable version of the new form. If someone finds it please just drop it in `/data/irs_forms/`.

---

## Known Gaps / TODOs Before v2

- [ ] `statutory` exemption type (JIRA-8827)
- [ ] **Linda / Texas franchise tax thing** — critical
- [ ] PA modeling — accepted defeat for now but should at least document the edge cases
- [ ] 990-PF production readiness
- [ ] Sales tax exemption tracking (multi-state) — not scoped yet
- [ ] Form 5578 (annual certification for private schools) — someone asked about this last week, put it in the backlog

---

*This doc is not legal advice. Obviously. We are software people.*