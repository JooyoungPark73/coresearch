# No AI slop eval

Use this after the rewrite. Answer each check with pass or fail. If any check fails, fix the draft before returning it. Missing evidence should be flagged, not fabricated; a clearly flagged gap need not prevent returning useful edits.

For detect requests, make sure the response names each pattern found with a quoted line and a short fix, without rewriting the draft.

## Editing principles

1. Does the edit preserve the research claim without inventing results, references, explanations, examples, or novelty?
2. Does it preserve the author's terminology, cadence, explanatory style, and appropriate uncertainty?
3. Does it leave clear sentences alone rather than rewriting them for uniformity?
4. Is the amount of cutting proportional to the problem, without removing assumptions, caveats, or necessary context?
5. Does the draft lead with what the reader needs while retaining background required to understand the problem?
6. Are points front-loaded where useful, with definitions and dependencies introduced before they are needed?
7. Do sentences use specific properties, supported details, and direct verbs? Are observations distinguished from explanations and guarantees?
8. Are generic claims made specific or removed, while necessary general definitions remain intact?
9. Are actors and actions clear, with technical subjects and passive voice retained when appropriate?
10. Does the edit preserve supported criticism, candid limitations, and the existing structure unless reorganization is necessary and explained?
11. Are tangled sentences clarified without changing quantifiers, assumptions, notation, units, citation keys, cross-references, or reported results?

## Words to cut

1. Are promotional language and empty modifiers removed while precise technical terms and evidence-calibrated qualifications remain intact?

## Patterns to cut

1. Are theatrical contrasts, negative listings, rhetorical setups, and throat-clearing removed while substantive distinctions, scope exclusions, and research questions remain?
2. Are faux-insight setups, dramatic colon reveals, superficial analysis, inflated verbs, synonym cycling, and distracting fragments fixed without erasing useful parallel structure?
3. Are importance claims and vague attribution replaced with supported specifics and existing sources, or flagged when support is missing?
4. Is redundant metadiscourse removed while useful guidance through arguments, proofs, and figures remains?
5. Are grandiose closing lines deleted or replaced with a supported implication, limitation, or open question?
6. Are redundant recaps cut while useful abstracts, conclusions, and venue-required summaries remain?
7. Is decorative formatting removed while LaTeX, equations, algorithm blocks, and venue conventions remain intact?
8. Do colons clarify definitions, lists, and explanations rather than manufacture drama?
9. Does punctuation clarify the argument without unnecessary dashes or changes to technical notation?

## Final read

1. Does the draft read as connected reasoning rather than a sequence of formulaic claims?
2. Would the author recognize the argument and voice as their own?
3. Would a colleague in the intended community understand what is claimed, what supports it, and where its scope ends?
4. Does the output include the full edited draft and a short **What changed** section, with unresolved substantive questions flagged and no implication of unperformed technical verification?
5. For detect requests, does the response name each pattern with a quoted line and a short fix, without rewriting, scoring, or claiming AI authorship?
