# How to judge a patent idea

This is the working method used in this project. It is for filing and publication, not for predicting a grant, and it is not legal advice.

The job is to decide one thing: does this disclosure have one tight cluster that no cited document already teaches, or is it known pieces joined together? Write the decision in the first sentence. Then give the scores and the feature table that justify it.

Attach this file together with `CONVERSATION_HANDOFF.md` when another agent continues the work. The handoff has the locked scores. This file has the method. Do not reopen a locked score from the handoff.

## The bar

Publication is the aim. A grant is a later fight and is scored separately so it does not inflate the filing decision.

A fileable disclosure looks like the internal pass IPR0005372P: one cluster, and one feature that is No on every cited document.

A disclosure to refuse looks like the internal fail IPR0005368P: several known buckets, every feature Yes or Partial, and the “invention” is the pile.

A clean draft, a long prior-art table, a Monte-Carlo run, or the words “not a business method” do not change that test. They only show whether the write-up is honest.

## Step 1 — Read the claim, not the title

Write the independent claim as five to seven features, each one a thing a machine does.

Throw out, before scoring:

- The field of use (webhooks, UPI, fuel pumps, AI agents, spacecraft).
- The benefit sentence (“no gap”, “no silent update”, “catches fraud”, “memory is safely shared”).
- Background steps the draft itself calls infrastructure.
- A second invention hiding in a dependent (generation, drain, an audit log, a privacy buffer).

If the draft says “the novelty is the combination, not any one step”, treat that as a warning. Combinations of known steps are exactly what gets called aggregation. The combination survives only when one coupling inside it is still No after the search.

Name the product in one line: what observable thing changes. Examples that counted: the store is opened or it is not; W=1 is installed or it is not; the pair is LIVE or it is not. Examples that failed: a sentence is drafted; an account is frozen; a dispenser is reported.

## Step 2 — Search before scoring

Search the mechanism, not the marketing title.

For each feature, search:

- The same structure in an older field (a meter seal, a page table, a CUSUM, a Helmholtz tank).
- The same job done by a product, a specification, or a standard, not only by a patent.
- The two nearest documents an examiner would combine.

Rules:

- A failed search is not a clean gap. Say the search failed and do not treat the feature as new.
- Do not quote a title, year, assignee, or page range unless the search returned it.
- If two patents might share a title and only one title was verified, quote only the verified one.
- Do not cite a blog, a model’s own prior summary, or an unverified patent number as if it were checked.

Stop searching a feature once a document teaches it. Spend the remaining search on the one coupling that might still be a No.

## Step 3 — Mark every feature

Use only these marks:

| Mark | Meaning |
|---|---|
| Yes | A document already does this job, even with different nouns |
| Partial | The job is known and this draft changes the input, the field, or the packaging |
| No | No cited document does this, and the two nearest documents do not already combine into it |

A Partial is not a No. “Not found in one document” is not a No if an examiner can put the two nearest documents together without inventing a new part.

These moves are Partial, and they do not carry a filing:

- Same test, new field (cohorts instead of workloads, a fuel tank instead of a lab bottle, an agent wallet instead of a certificate).
- Same fork, new input (an outcome metric instead of the code, a microphone instead of the soundbox’s own silence).
- Same formula used twice (resonance before and after, both keys valid then the old key retired).
- A standard correction once the obvious method fails (divide by the account’s own rate after a raw count is full of busy merchants).
- A known part driven by another known part (the shutter that uncovers the flag also trips the seal).

## Step 4 — Apply the combination test

Write the examiner’s combination in one sentence: start from document A, add document B, the claim falls out.

If that sentence can be written without adding a new part, the verdict is aggregation. Score it as a No-file even if no single PDF contains the whole stack.

The reply that saves a combination is a coupling with a reason the two documents do not already have. Examples that held:

- Omit a high-change JSON leaf only while a discriminating remainder remains, and that digest is what opens the store.
- W stays 0 on the CPU PTE, the IOMMU PTE, and the ATC together, and a separate slot is LIVE only as a pair with that load-only translation, re-checked when the store is posted.

Examples that did not hold:

- “Hear a payment, and if this merchant was not credited, ask the ledger who was.”
- “Measure a tank twice, then fit vehicle offset plus dispenser bias.”
- “Keep both keys valid for a window, then reject the old key, and put a Merkle root in the rotation object.”

## Step 5 — Score, and do not negotiate with the score

Give four numbers. Say what would make a number collapse.

| Score | What it measures | A 7 means | A 3 or 4 means |
|---|---|---|---|
| Novelty | Is the cluster new as a whole | One feature is No on every cited document | Every feature is Yes or Partial |
| Examiner 103 | Will the first office action call it obvious | The coupling is not the obvious next drawing | The combination sentence in Step 4 writes itself |
| India s.3(k) | Is the claim a program, an algorithm, or a business method | The product is a gate on a machine: a store write, a posted store, a translation bit | The product is a decision about money, text, or which account to name |
| US §101 | Is the claim a machine operation or a result | The independent claim recites the gate and the structure that enforces it | The claim recites the result (“no gap”, “identify the payee”) and then conventional steps |

Extra bars, only when they apply:

- India s.3(f): a mechanical claim that gangs known parts (latch, shutter, seal), each still doing its known job. A high s.3(k) score does not clear s.3(f).
- India s.3(i): a method of diagnosing a human or animal. Flag it. Do not file it as the main claim.
- A second 103 number is allowed only when enablement (revoke order, drain, generation) makes the full structure harder to reject than the first action. That second number is not the inventive step. Do not put “not the inventive step” in the specification.

Locked scores in `CONVERSATION_HANDOFF.md` stay where they are. A later search that finds weaker art does not lower them. A later search that finds a document teaching the actual cluster does lower them, and the reason is written next to the new document.

Do not invent a fifth “overall” number that is higher than novelty.

## How to say no

Say it in the first sentence: “Verdict: non-patentable” or “Verdict: do not file this title.”

Then:

1. The score table.
2. A feature table with Yes / Partial / No and one named document per row.
3. The combination sentence from Step 4.
4. Which statutory bar actually bites (103, 3(k), 3(f), 101).
5. Stop. Do not offer a redesigned invention unless asked. Do not list “what would make it patentable” as a new claim.

Phrases that mean no, even if the draft is well written:

- “No block is a clean No.”
- “An examiner combines A with B.”
- “That is a change of field, not a new test.”
- “The title states the result and does not recite the part that would be new.”
- “Heading 8 is a synthetic run. It does not carry the claim.”

A no is not softened because the problem is real, the simulation looks good, or the apparatus has two microphones. Hardware nouns raise s.3(k) or §101 by about one point. They do not create novelty.

## How to say yes

Say it in the first sentence: “Verdict: file it” or “Verdict: this is the fileable one.”

A yes requires all of these:

- One cluster, written as specific letters of the independent claim.
- That cluster is No against each row of the prior-art table, not merely “not identical.”
- The product is a machine gate, not the benefit.
- TRL matches what exists. A concept is TRL 2. A critical-function model is TRL 3. A laboratory system is TRL 4. Do not tick higher.
- The draft does not contain a second invention, a sibling disclosure, or an admission that shrinks the claim.

Then say what the examiner will still do. A yes for publication is allowed to have an examiner 103 of 5. That means a first rejection is likely and the coupling is the reply. Do not raise 5 to 6 to celebrate the yes.

What is not required for a yes: a grant prediction, a professional database search, or zero risk. Say that web search cannot see applications inside their first 18 months, and that a patent agent should search before prosecution.

## What to do at each step of the work

| Step | Do this | Stop if |
|---|---|---|
| 1. Idea arrives | Extract features. Ignore the title | The product is a business result and there is no machine gate |
| 2. Search | Two nearest documents per feature | A document already teaches the whole cluster |
| 3. Feature table | Yes / Partial / No | Every row is Yes or Partial |
| 4. Scores | Novelty, 103, s.3(k), §101 | You feel pressure to round up |
| 5. Verdict | File or do not file, first sentence | You are about to design a replacement invention unasked |
| 6. If no | Record the score and the art. Leave the folder alone | The user asks to file it anyway; then say the score again and do not draft claims |
| 7. If yes | Lock the scores in the handoff. Draft only in that invention’s folder | A later edit merges another invention or adds a higher TRL |
| 8. Form B | One cluster, grey tables, indent under numbered headings, positive dependents, closest art distinguished | Internal words appear: 102, 103, PSR, “not the inventive step”, “not re-verified”, repo paths, Python source |
| 9. Before two filings | File the one that must not be prior art against the other | An earlier publication of a sibling would be citable |

## How to stay critical

- Read the independent claim last, after the prior-art table, and ask whether the table’s “gap” column is a real absence or a restatement of the claim.
- Distrust “none of them do this” until the search has been run. The author of the idea is not the examiner.
- Distrust a simulation that uses the same assumptions as the claim. Synthetic detection rates are enablement at most. They are not a technical effect.
- If the draft says a mechanism “showed no gain” in its own tests, that mechanism is not load-bearing. Do not let it carry novelty.
- If Independent 1 says the sensor technology is optional, score the claim as the algorithm that remains.
- A long exclusion list (“not a MAC, not ATS, not 2PC, not leftover RO”) is a map of the prior art. It is not itself a feature.
- Sibling inventions do not donate novelty. A gate borrowed from an aborted idea is still the old gate.

## How the locked filings earned a yes

Use these as the pattern, not as text to copy.

Ingest write-barrier. The omit set is an output of change frequency on a value-independent skeleton, and a leaf is dropped only while a discriminator remains. Named include/exclude lists and whole-body hashes do not do that. Scores stay novelty 7, examiner 103 5, s.3(k) 7, §101 7. TRL 4.

PFN triad. W stays 0 on the CPU PTE, the IOMMU PTE, and the ATC, and the store-post is posted only while a separate matching slot is LIVE. Permission-after-translate, a load-only ATS completion, and an RMP still allow a translated write. Scores stay novelty 7, examiner 103 5, full structure 6, s.3(k) 8, §101 7 structural / 5 result-only. TRL 3. Generation and drain stay enablement.

Dest-grant. Destination-assigned grant identity is independent of the host-visible address and of translation, with consume-once tickets and drain before that address is reused. Scores stay novelty 7, examiner 103 5, full structure 6, s.3(k) 8, §101 7 structural / 5 result-only. TRL 2 only. It is not the PFN pair and not two-phase commit.

## How the refusals were recognised

- Spec classifier: the fork “fix the code or update the spec, and a human approves” already exists, and multi-window confirmation already exists.
- Agent-wallet transition: TAP 8 already keeps delegations across a threshold rotation, and Agent Passport already has a timed overlap plus a post-quantum migration type.
- Shutter latch: the jobs are known (passive flag, sealed reset). The single cam was only the next drawing, and s.3(f) applies.
- Payment soundbox: the merchant box already goes silent when the QR pays someone else. The microphone, the CUSUM, and the Poisson rank are the implementation.
- Fuel-tank localisation: Helmholtz volume, compare-with-claimed-delivery, and a two-way offset fit are each known. The joint graph is how those three are used together.

## Form B rules once the answer is yes

- Grey tables: header `E6E6E6`, alternate rows `F3F3F3`, grey borders. Indent body text under the numbered headings. Keep figures inside that column.
- Prior-art table: proper name, year, what it does, the limitation. Add the closest art an examiner will cite, including standards and products, and distinguish each row in a positive sentence.
- Dependents add a positive limitation (what the machine does). A dependent that only says “this is not the other invention” is not a claim. Put sibling exclusions in a scope paragraph, not in a claim.
- Remove admissions. The specification describes the machine. The score discussion stays in this method file and in the handoff.
- Do not attach source code. Heading 8 states what was run, on what, and what was not claimed.
- One invention per folder. `NEW/` is the PFN triad. `GPT/` is dest-grant. Ingest stays in its own Form B. A new accepted idea goes in `LAST/` unless the user names another folder.

## TRL

| What exists | Tick |
|---|---|
| Equations, drawings, no experiment | TRL 2 |
| Critical-function model that exercises the gate and says what it is not | TRL 3 |
| Laboratory system on the real interface, single node is acceptable if disclosed | TRL 4 |
| Relevant environment, persistent or multi-node, production | TRL 5 and above, only when that environment exists |

A planned next step is not the current TRL. Write it as future work.
