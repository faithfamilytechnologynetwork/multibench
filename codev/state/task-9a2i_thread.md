# task-9a2i — Record FaithfulBench arXiv ID in README

## Task
Docs-only. Record the FaithfulBench paper's arXiv ID (arXiv:2609.13634) in the
repo: a link near the top of README.md and a `## Citing` section with a BibTeX
entry. Verify title/authors against the arXiv abstract page. Grep for other
places a paper reference already lives and update them only if they already
mention the paper.

## What I did
- Verified against the live arXiv abstract page https://arxiv.org/abs/2609.13634
  (HTTP 200, genuine abstract page, not a 404):
  - Title: "FaithfulBench: Does AI Counsel Uphold or Undermine the User's Professed Faith?"
  - Authors (page order): M Waleed Kadous, Benjamin Olsen, Walter Scheirer,
    Daniel D. Slate, Alexander Arnold, DZ Kalman
  - Submitted 12 Sep 2026; primary class cs.HC.
- README.md: added an intro line linking the paper (right after the opening
  description) and a `## Citing` section with a `@misc` arXiv BibTeX entry.
- Grepped the repo for other natural reference spots:
  - No `.bib` files committed; no paper/manuscript directory; the string
    "FaithfulBench" appeared nowhere before this change.
  - `apps/multibrowser` SPA has no about/footer text and no user-facing paper
    citation (header links to GitHub only); its only "the paper" mentions are
    internal leaderboard-reconciliation code comments, not a citation surface —
    left untouched per the "only if they already mention the paper" instruction.
  - Other arXiv IDs in the repo (2605.24319 omissive-bias, 2510.16380 MoReBench)
    are *different* papers in spec/tradition docs — not FaithfulBench — so left
    alone.

## Scope
README-only, as briefed. No code touched.
