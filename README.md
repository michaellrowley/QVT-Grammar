# QVT-Grammar

[![Grammar validation](https://github.com/michaellrowley/QVT-Grammar/actions/workflows/validate-grammars.yml/badge.svg)](https://github.com/michaellrowley/QVT-Grammar/actions/workflows/validate-grammars.yml)

A small baseline of the OMG QVT 1.3 grammars with a script that converts them
to Tree-sitter `grammar.js` files using
[`ts-bnf-tool`](https://ambs.github.io/tree-sitter-bnf-tools/).

## Baselines

The sources are normalized transcriptions of the formal QVT 1.3 EBNF clauses;
they use the `name -> body;` dialect accepted by `ts-bnf-tool`, not a copy of
the specification document.

The files under `bnf/` are the source of truth. The generator passes them
directly to the pinned CLI; it contains no custom BNF parser or regex-based
conversion logic. Pinning the converter and using repository-relative input
paths keeps generated output deterministic.

| Dialect | Source | OMG QVT 1.3 clause |
| --- | --- | --- |
| QVT-Operational | [`bnf/qvt_operational.bnf`](bnf/qvt_operational.bnf) | 8.4.7 |
| QVT-Relations | [`bnf/qvt_relations.bnf`](bnf/qvt_relations.bnf) | 7.13.4 |
| QVT-Core | [`bnf/qvt_core.bnf`](bnf/qvt_core.bnf) | 9.18 |

Authoritative source: [OMG MOF Query/View/Transformation 1.3](https://www.omg.org/spec/QVT/1.3/PDF)
(OMG file ID `formal/16-06-03`; PDF document number `formal/2016-06-03`). OCL
lexical symbols and `*CS` productions identified by the specification as
coming from OCL remain external; this repository does not bundle the separate
OCL grammar.
The generated files are conversion artifacts, not standalone parsers. The
generator skips static reference checks so those external rules are preserved
in its output. Composing OCL and adding Tree-sitter-specific conflict or
precedence decisions are outside this baseline.

## Generate

Install the pinned converter release:

```sh
cargo install ts-bnf-tool --version 0.6.0-beta.3 --locked
```

Then regenerate the Tree-sitter grammar files:

```sh
./scripts/generate-grammars.sh
```

Output is written to `generated/<dialect>/grammar.js`. No Node dependencies
or generated parser sources are required.

CI regenerates the grammars, verifies the checked-in output is current, and
syntax-checks the generated JavaScript on pushes and pull requests.
