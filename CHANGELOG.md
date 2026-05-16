# CHANGELOG

All notable changes to SanctumExempt will be noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-04-30

- Hotfix for the UBIT calculation bug that was double-counting net unrelated business income when a property had more than one rental tenant (#1337). This one was bad, sorry.
- Fixed an edge case where parking lots flagged as "mixed use" during county assessment windows would lose their exemption status in the UI even when they shouldn't. Real data was fine, display was lying.
- Minor fixes

---

## [2.4.0] - 2026-03-14

- Added support for multi-campus parsonage allowance splitting — you can now assign housing allowance across up to 12 clergy members per campus without everything collapsing into the primary campus record (#892)
- State filing deadline tracker now covers Colorado and Vermont, which I kept pushing off. Both states have annoying mid-year supplemental filing windows that are easy to miss and I finally sat down and mapped them out properly.
- Reworked how fellowship halls with shared commercial kitchen space get classified under 501(c)(3) adjacency rules — the old logic was too aggressive about flagging these as UBIT-liable (#441)
- Performance improvements

---

## [2.3.2] - 2025-11-03

- Emergency patch for the Texas county assessment import format change that broke bulk parcel uploads for anyone in Harris or Tarrant counties. They changed their CSV schema with basically no notice. (#877)
- Tightened up validation on the annex registration flow so you can't accidentally save a taxable unit without a property classification. Several users somehow managed to do this and then wondered why their exemption rollup was wrong.

---

## [2.3.0] - 2025-08-19

- Big one: completely overhauled the taxable unit ledger to support denominations that operate under a group exemption umbrella. Previously you had to manually reconcile subordinate organizations by hand which was a nightmare for anyone with more than a handful of affiliated campuses (#801)
- Added a deadline digest email — opt-in, goes out every Monday, lists any state filings due in the next 45 days across all your properties. Finally a thing I've wanted since basically version 1.0.
- Parsonage allowance worksheet now exports to the format our accountant partners actually want instead of whatever I was doing before
- Minor fixes