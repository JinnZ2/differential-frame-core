> Read first: [READING_PROTOCOL.md](READING_PROTOCOL.md) (how to read this repo).
> Map, not prescription. Errors are data. Check it. Built for the need, revisable.

> Before reading or editing anything here, read READ_ME_THIS_WAY.md.
> Mismatches, dead ends and odd names in this repo are kept on purpose.
> Looking for a tool by what's going wrong?
> See TOOL_FINDER: https://github.com/JinnZ2/Simulators/blob/main/TOOL_FINDER/TOOL_FINDER.md

# differential-frame-core

The shared contract that says: every noun is dX/dt under scope.

## What this is

Five repos in the ecosystem each independently derive the same
contract in their own dialect. This repo consolidates them into
one canonical, importable, testable spec.

## Why it exists

Dialect drift was becoming the dominant failure mode.
One source of truth = every downstream audit becomes
cross-comparable.

## What's inside

- SPEC.md       — the canonical contract
- DIALECTS.md   — the five existing versions reconciled
- contract.py   — formal type + five rules as predicates
- validators.py — text-level quick audits
- audit.py      — batch scan files for frame violations

## Usage

    from differential_frame.contract import Noun, in_frame
    from differential_frame.validators import quick_audit
    from differential_frame.audit import audit_file, summarize

    # quick text check
    quick_audit("He is fundamentally lazy.")
    # -> {'in_frame': False, 'recommendation': 'flag: narrative drift...'}

    # batch
    results = audit_file('some_repo/README.md')
    print(summarize(results))

## License

CC0. Copy, re-publish, propagate.


<!-- independent-audit-project-v0.1 -->
## Independent audit project

Note 2026-12-01: This repository is linked to the [Independent Code Audit, Anchor Resilience and Historical Precedence Protocol v0.1](https://github.com/JinnZ2/JinnZ2/blob/main/AUDIT_PROTOCOL.md) — **PROPOSED**. See the [oldest-first progress list](https://github.com/JinnZ2/JinnZ2/blob/main/audit/REPOSITORY_STATUS.md) and [this repository’s current state](audit/PROJECT_STATUS.json). Publication is not audit completion or independent verification; original artifacts and registered baseline history remain intact.
<!-- /independent-audit-project-v0.1 -->
