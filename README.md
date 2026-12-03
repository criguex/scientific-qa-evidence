<h1 align="center">Scientific QA Evidence</h1>

<p align="center"><b>An independent software-QA audit of OpenAI's Lean proofs about the Navier–Stokes and Euler equations.</b><br>The mathematics is OpenAI's. This repository checks it and makes the checking repeatable by anyone.</p>

<p align="center"><a href="https://doi.org/10.5281/zenodo.23925749"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.23925749.svg" alt="DOI"></a> <a href="https://github.com/criguex/scientific-qa-evidence/actions/workflows/verify.yml"><img src="https://github.com/criguex/scientific-qa-evidence/actions/workflows/verify.yml/badge.svg" alt="verify"></a></p>

<p align="center"><img src="docs/assets/mutants-preview.gif" width="540" alt="Animation: six one-symbol changes to OpenAI's challenge statement, each refused by Comparator, and a comment-only control that is accepted"></p>

<p align="center"><sub><b>The core idea in 20 seconds.</b> OpenAI's proof is never touched. I change one symbol of the statement it must prove, six times, and the checker refuses every change; a change to a comment only is accepted. The animation is drawn from the recorded runs (<a href="evidence/formal/cd-validation/mutants/">mutant diffs and logs</a>). A refusal means "the statement changed", not "the changed statement is false".</sub></p>

<p align="center"><b><a href="https://criguex.github.io/scientific-qa-evidence/en/">Public page</a></b> · <b><a href="#check-it-yourself-in-five-minutes">Check it in 5 minutes</a></b> · <a href="#the-evidence-animated">Animations</a> · <a href="docs/GLOSSARY.md">Glossary</a> · <a href="CLAIMS.md">Every claim with its evidence</a> · <a href="docs/DETAILS.md">Full write-up</a> · <a href="README.es.md">Leer en español</a></p>

By **Cristian Guerra Gómez**, software QA engineer, Medellín, Colombia · [ORCID 0009-0001-7189-5214](https://orcid.org/0009-0001-7189-5214) · [@criguex](https://github.com/criguex)

## In one minute

**What OpenAI proved.** In 2026 OpenAI published proofs, checked by the Lean proof assistant, that the Navier–Stokes equations **with an external force** can break down: there are smooth starting data and forces for which no smooth solution exists for all time. In the Clay Mathematics Institute's official problem these are alternatives (C) and (D). OpenAI also proved a finite-time singularity for the Euler equations.

**Who checked it.** I am a software tester, not a mathematician. I checked those proofs the way I would check an important software release.

**Explained for a 10-year-old.** The Navier–Stokes equations describe how water and air move. Lean is a program that checks a proof one step at a time, like a very strict teacher. My job was to check the teacher and the exam, not to solve the exam.

| What I did | In everyday words |
| --- | --- |
| Rebuilt the proofs from a fixed version and checked them again with independent tools. | Ask other teachers to grade the same exam again. |
| Changed the statement on purpose, to confirm that the checks notice. | A fire drill: set off the alarm on purpose to see that it rings. |
| Wrote the Clay Institute's own wording in Lean and proved that OpenAI's theorems imply it. | Make sure the answer is to the question that was actually asked. |
| Recorded every command, version, hash and exit code, including my own mistakes. | A flight recorder: anyone can replay what happened. |

> [!IMPORTANT]
> **Result: no defect found in this scope.** That is not a certification. Two things are still missing: an expert review of my Lean transcription of Clay's text, and a rebuild of the Lean proofs by someone other than me.
>
> **What this is not.** It is not new mathematics and not a solution of the Millennium Prize problem: the problem without external force, Clay's (A) and (B), remains open. Nobody with mathematical training has reviewed this work yet.

> [!NOTE]
> **Others checked these proofs before me, and that is good.** On 8 September 2026, Sebastián Rodrigo built OpenAI's package, ran Comparator and reported only the three standard axioms ([Lean Zulip](https://leanprover.zulipchat.com/#narrow/channel/113488-general/topic/Independent.20verification.20of.20OpenAI.20NavierStokesAndEuler), [repository](https://github.com/elmismisimoxhunca/NavierStokes-OpenAI-Verification)). Joachim Breitner reported that con-leche, the Lean checker with a consistency proof, accepts the Navier–Stokes proof ([Lean Zulip](https://leanprover.zulipchat.com/#narrow/channel/113488-general/topic/con-leche.2C.20a.20lean.20checker.20with.20a.20proof.20of.20consistency)). Bastounis, Circelli and Hansen argued that Lean verification does not by itself guarantee that the proof matches the written paper ([arXiv:2610.08144](https://arxiv.org/abs/2610.08144)).
>
> This repository started on 20 October 2026 and gives no new verdict. What it adds is the **method and the reproducibility**: how to check a formal proof the way a software release is checked, and how to show it so that anyone can repeat it. Tests are written down before they run, the statement is mutated on purpose to prove that the checks notice, the bridge to Clay's own wording is proved in Lean, every run leaves a sealed receipt, one command prints a fingerprint, and my mistakes stay in the log.

## Check it yourself in five minutes

1. Install [Python](https://www.python.org/downloads/) 3.9 or newer.
2. [Download this repository as a ZIP](https://github.com/criguex/scientific-qa-evidence/archive/refs/heads/main.zip) and unzip it.
3. Open a terminal in that folder and run:

   ```sh
   python verificar.py
   ```

   On Mac or Linux it may be `python3 verificar.py`. In under a minute it runs six checks and prints OK or FALLA (fail) for each one. Its messages are in Spanish.

   At the end it gives a short **fingerprint**. If your fingerprint matches someone else's for the same data version, you both got exactly the same result.

   Reference for the current data version (`c8edd482375d`): fingerprint **`5292-A47D-AFA5`**, the same on my Mac and on GitHub's Ubuntu, macOS and Windows runners.

4. Tell me what you got, same or different, with the [reproduction form](https://github.com/criguex/scientific-qa-evidence/issues/new?template=reproduction.yml). A different result is just as useful. So far there are 4 reports from 3 people, all of whom know me ([reports](evidence/reproductions/README.en.md)).

The same checks run on every push in [GitHub Actions](.github/workflows/verify.yml). The commands one by one, the versions, and which results are recomputed versus only verified by hash are in [docs/REPRODUCE.md](docs/REPRODUCE.md).

## What was checked

Short answers in plain words. The full answer for each row, with every number, is in the [full write-up](docs/DETAILS.md#what-was-checked-in-full).

| Question | In plain words |
| --- | --- |
| Do OpenAI's proofs build? | **Yes.** Five builds from the same pinned version (`f9e8bc5`). In the last two, every Lean dependency was compiled locally. <br>→ [builds](evidence/formal/cd-validation/README.md), [cloud rebuild](evidence/lean-cloud-2026-10-23/README.en.md) |
| Do independent checkers accept them? | **Yes.** Three separate kernel implementations said yes: Lean's kernel, nanoda and lean4lean. All 18 checks finished. Agreement does not rule out bugs nobody knows yet. <br>→ [revalidation](evidence/formal/cd-validation/README.md), [version port](experiments/version-port/RESULTS.md) |
| Is the checked statement the published one? | **Yes.** Six one-symbol sabotages were all refused; a comment-only change passed, as it should. The 18 declarations match after textual normalization; name resolution was not verified. <br>→ [mutants](evidence/formal/cd-validation/mutants/), [provenance](evidence/formal/statement-provenance/README.md) |
| Does it match the Clay Institute's text? | **Almost.** Of 16 clauses, 6 match directly, 9 match through standard facts and 1 needs a human decision. My Lean copy of Clay's text has not been reviewed by anyone independent. <br>→ [risk review](evidence/formal/clay-lean-risk.md), [bridges](bridges/README.md) |
| What does a refusal by the checker mean? | Only **"the statement changed"**, not "the theorem is false". <br>→ [Mathlib controls](experiments/mathlib-controls/RESULTS.md) |
| Does the published procedure check its own logs? | **No.** A swapped log went unnoticed; a check against hashes recorded at run time caught it. Standard practice, shown as a case study. <br>→ [receipt check](experiments/receipt-check/RESULTS.md) |
| Do the numerical tests catch bugs? | **On toy models, yes.** 27 PASS · 54 KILLED · 3 SURVIVED on each computer; the 54 killed variants are 51 distinct killed behaviors. Synthetic models: none of this is an empirical measurement. <br>→ [numerical evidence](evidence/README.md) |

My own mistakes, found and corrected in the open, are in the [full write-up](docs/DETAILS.md#what-we-found) and in [FINDINGS.md](FINDINGS.md). [CLAIMS.md](CLAIMS.md) gives each claim with its evidence and its limitation.

## The evidence, animated

Thirteen evidence scenes and one illustrative scene. Each one exists as a GIF (below), a 1080p MP4 and an interactive HTML page. The HTML pages are on the public page: [interactive gallery](https://criguex.github.io/scientific-qa-evidence/animations/). They also run offline: download the repository and open `animations/index.html` in a browser. How each scene is built, with its equations and data sources: [animation guide](animations/README.md).

<table>
<tr>
<td width="50%" valign="top"><img src="docs/assets/rerun-preview.gif" width="360" alt="Comparator runs on four builds, all accepted"><br><b>Rebuild, check again.</b> Comparator accepted (C), (D) and Euler on builds B1 to B4. B3 had silently received 7 prebuilt dependencies, which is why B4 (no cache) exists. A fifth build, B5, came later and is not in this scene.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/rerun.html">Interactive</a> · <a href="docs/media/rerun.mp4">MP4</a> · <a href="evidence/formal/cd-validation/README.md">Evidence</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/mutants-preview.gif" width="360" alt="Six statement mutants refused and a comment-only control accepted"><br><b>Change the statement; it must be refused.</b> Six one-symbol edits, all refused; a comment-only control accepted. The <code>f = 0</code> mutants say nothing about (A) or (B).<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/mutants.html">Interactive</a> · <a href="docs/media/mutants.mp4">MP4</a> · <a href="evidence/formal/cd-validation/mutants/">Evidence</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/replay-preview.gif" width="360" alt="Fresh kernel replay and which kernel implementations examined the proofs"><br><b>Replay every step from an empty start.</b> <code>leanchecker --fresh</code> accepted both solutions; it reuses Lean's kernel. <i>Out of date:</i> the scene says lean4lean could not be built; on 2026-11-24 it was rebuilt on v4.34.0-rc2 and accepted both solutions.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/replay.html">Interactive</a> · <a href="docs/media/replay.mp4">MP4</a> · <a href="evidence/formal/cd-validation/logs/">Evidence</a> · <a href="experiments/version-port/RESULTS.md">lean4lean</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/provenance-preview.gif" width="360" alt="OpenAI's challenge text matches DeepMind's public statement"><br><b>Where the statement comes from.</b> OpenAI's 18 declarations match Google DeepMind's public statement after textual normalization; name resolution was not verified.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/provenance.html">Interactive</a> · <a href="docs/media/provenance.mp4">MP4</a> · <a href="evidence/formal/statement-provenance/README.md">Evidence</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/bridges-preview.gif" width="360" alt="Bridge rows from OpenAI's theorem to Clay's text and the four K1 theorems"><br><b>From OpenAI's theorem to Clay's text.</b> Every bridge row and the four K1 theorems, using only Lean's standard axioms. It holds for my literal transcription of Clay, which nobody independent has reviewed. Periodic pressure (S7) is open and affects (D) only.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/bridges.html">Interactive</a> · <a href="docs/media/bridges.mp4">MP4</a> · <a href="evidence/formal/clay-lean-bridges.md">Evidence</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/controls-preview.gif" width="360" alt="Eleven Mathlib cases: Comparator verdicts, second-route classes and the guard"><br><b>A refusal is not a refutation.</b> On three theorems Mathlib already proves, Comparator refused all 8 changed statements, even equivalent ones. A separate Lean proof sorted each one into equivalent, weaker or false.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/controls.html">Interactive</a> · <a href="docs/media/controls.mp4">MP4</a> · <a href="experiments/mathlib-controls/RESULTS.md">Evidence</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/experiment-preview.gif" width="360" alt="Planted faults flagged by the baseline and by the protocol, and four review rounds"><br><b>Plant faults blind; see who catches them.</b> The protocol flags four fault classes that a simulated baseline passes. Four review rounds found 17 issues in the experiment itself. Planted faults, not a real-world detection rate.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/experiment.html">Interactive</a> · <a href="docs/media/experiment.mp4">MP4</a> · <a href="experiments/blind-faults/RESULTS.md">Evidence</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/formal-preview.gif" width="360" alt="Baseline proof value accepted and wrong-type mutation rejected"><br><b>Change the proof value, not the theorem.</b> A deliberately wrong proof value: Lean rejects it with a type mismatch. nanoda's rejection is derived from its pinned source; its raw status is still pending.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/formal.html">Interactive</a> · <a href="docs/media/formal.mp4">MP4</a> · <a href="evidence/formal/kernel-mutation/">Evidence</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/campaign-preview.gif" width="360" alt="Per-host mutation campaign classifications"><br><b>The same 84 variants on two computers.</b> 27 PASS · 54 KILLED · 3 SURVIVED per host, on macOS arm64 and Linux x86_64. That is 84 paired variants, not 168 distinct ones.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/campaign.html">Interactive</a> · <a href="docs/media/campaign.mp4">MP4</a> · <a href="evidence/numerical/paired/">Evidence</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/rc-mutation.gif" width="360" alt="RC baseline and mutation comparison"><br><b>RC circuit: one mutation, a computed difference.</b> Doubling the time constant ends at 3.884 V instead of 4.751 V. Synthetic circuit, not a lab measurement.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/rc.html">Interactive</a> · <a href="docs/media/rc.mp4">MP4</a> · <a href="evidence/numerical/fixtures/rc-tau-double.json">Evidence</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/chemistry-preview.gif" width="360" alt="Second-order concentration comparison at fixed volume"><br><b>Chemistry: a doubled reaction rate.</b> The mutant ends at 0.240 mol/L instead of 0.400 mol/L; the volume stays the same.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/chemistry.html">Interactive</a> · <a href="docs/media/chemistry.mp4">MP4</a> · <a href="evidence/numerical/paired/macos-arm64/case_024.json">Evidence</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/cooling-preview.gif" width="360" alt="Cooling baseline and rate mutation comparison"><br><b>Cooling: a halved rate.</b> The mutant still passes the temperature invariant, but the independent oracle catches it (error 0.249, limit 10⁻⁶).<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/cooling.html">Interactive</a> · <a href="docs/media/cooling.mp4">MP4</a> · <a href="evidence/numerical/paired/macos-arm64/case_015.json">Evidence</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/snell-preview.gif" width="360" alt="Refraction rays and incidence-angle sweep"><br><b>Snell: swapped refractive indices.</b> At 0.4 rad the ray bends to 0.624 rad instead of 0.263 rad; the oracle catches it.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/snell.html">Interactive</a> · <a href="docs/media/snell.mp4">MP4</a> · <a href="evidence/numerical/paired/macos-arm64/case_041.json">Evidence</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/flow-scene.gif" width="360" alt="Exact 2D Taylor–Green flow with decaying energy, illustrative only"><br><b>Illustrative only, not evidence.</b> The exact 2D Taylor–Green flow: its energy decays smoothly and it never blows up. Not campaign data and not OpenAI's construction.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/flow.html">Interactive</a> · <a href="docs/media/flow.mp4">MP4</a> · <a href="animations/README.md#14-taylorgreen-flow-not-evidence">How it is made</a></sub></td>
</tr>
</table>

## The audit as user stories

The same review, told the way a QA team tells it: six user stories, 24 yes-or-no acceptance criteria, Gherkin scenarios, test cases and dated executions. Every criterion points to its evidence; without evidence, the answer is no.

| Story | The question | Criteria met |
| --- | --- | --- |
| US-1 · The proofs build | Did Lean check every step? | 3 of 3 |
| US-2 · Other checkers agree | Does a second checker agree? | 4 of 4 |
| US-3 · The statement lets no trap through | Is what was checked exactly what was published? | 4 of 4 |
| US-4 · It is Clay's question | Does it answer the Clay Institute's official text? | 2 of 4 |
| US-5 · Someone else repeats it without me | Does anyone else get the same result? | 2 of 4 |
| US-6 · The evidence is traceable | Is the evidence intact, and do the tools report their own failures? | 5 of 5 |

This is what a scenario looks like ([full file](features/en/03-trampas-al-enunciado.feature)):

```gherkin
Scenario Outline: Every one-symbol trap is rejected
  Given I change one symbol of the statement: "<trap>"
  When I run Comparator with the changed statement
  Then Comparator rejects it with "statements do not match"

  Examples:
    | trap                                   |
    | (C) no external force: f = 0           |
    | (C) viscosity ≥ 0 instead of > 0       |
    | Euler: time T* ≤ 1/2 instead of T* ≤ 1 |
```

The four criteria that still say no depend on people, not machines: an expert review of the Clay transcription, the reading of periodic pressure in (D), a Lean rebuild without me and a report from Linux.

- **Interactive version with visual examples:** [criguex.github.io/scientific-qa-evidence/methodology](https://criguex.github.io/scientific-qa-evidence/methodology/).
- **Step-by-step explanation, cases, defects and traceability matrix:** [docs/METHODOLOGY.md](docs/METHODOLOGY.md).
- **Gherkin scenarios:** [features/en/](features/en/) (English) and [features/](features/) (Spanish original).

## What I am asking for

1. **A review of my transcription of Clay's text.** If you know Lean or the Navier–Stokes problem: is [`bridges/ClayLiteral.lean`](bridges/ClayLiteral.lean) faithful to Clay's official statement? The [review sheet](bridges/K0_REVIEW.md) lists 14 points to compare with the PDF, each with its page, equation and Lean line. Two doubts matter most: what "smooth" means at time zero, and whether the erratum on periodic pressure applies to solutions in (D).
2. **An independent rebuild of the Lean proofs.** Every Lean run so far was made by me or by tools under my direction. The [reproduction guide](docs/INDEPENDENT_REPRODUCTION.md) has the exact steps and a report template.
3. **A run of `verificar.py` on your computer**, reported with the form above. A report from Linux by a person is still missing.

## Main limitations

- **Not reviewed by a mathematician.** The link to Clay's text depends on a transcription that nobody independent has checked.
- **Not independent.** All Lean builds ran on infrastructure I chose (one Linux host and one cloud container operated by an AI agent), and the reproduction reports so far come from people I know.
- **Three kernel implementations only, in my runs.** Lean's kernel, nanoda and lean4lean examined the proofs (con-leche's author reports that it accepts them too; I have not run it here); lean4lean was rebuilt on v4.34.0-rc2, not on its upstream toolchain, and ran on my own host. Agreement between three checkers says nothing about bugs nobody knows yet.
- **Tied to one Lean release.** The proofs do not build unchanged on Lean v4.34.0 or v4.35.0: the statements still compile, but proof code breaks on Mathlib API changes. A port of the proofs is in progress ([version port](experiments/version-port/RESULTS.md)).
- **Out of scope:** whether the Lean proof follows OpenAI's written paper, which [arXiv:2610.08144](https://arxiv.org/abs/2610.08144) disputes.
- **Small, synthetic numerical tests** with coarse mutants, so no real-world detection rate.

The complete list is in the [full write-up](docs/DETAILS.md#known-limitations).

## Learn more

| If you want to… | Read |
| --- | --- |
| Understand a term (Comparator, nanoda, mutant, fingerprint…) | [Glossary](docs/GLOSSARY.md) |
| See the whole study: method, parts A–D, animations, every limitation | [Full write-up](docs/DETAILS.md) |
| Check one claim against its evidence | [CLAIMS.md](CLAIMS.md) |
| Review the Lean transcription of Clay's text | [Review sheet](bridges/K0_REVIEW.md) |
| Rebuild the Lean proofs yourself | [Reproduction guide](docs/INDEPENDENT_REPRODUCTION.md) |
| Watch the evidence scenes | [The evidence, animated](#the-evidence-animated) · [interactive gallery](https://criguex.github.io/scientific-qa-evidence/animations/) |
| Know how AI was used | [Authorship](docs/AUTHORSHIP.md) |
| Find any file | [Documentation map](docs/README.md) |

**Every document is available in English and Spanish.** Spanish translations sit next to each original as `*.es.md`; the logbook and the reproduction reports, written in Spanish, have English versions as `*.en.md`; the Gherkin scenarios are in [`features/`](features/) and [`features/en/`](features/en/). If a translation differs from its original, the original prevails.

## Cite, license and credit

- **Cite:** Guerra Gómez, C. *Scientific QA Evidence*. Zenodo. [doi:10.5281/zenodo.23925749](https://doi.org/10.5281/zenodo.23925749) (all versions; see [CITATION.cff](CITATION.cff)).
- **License:** code under [Apache-2.0](LICENSE); text, data and media under [CC BY 4.0](LICENSE-CC-BY-4.0.txt). You may reuse it with credit ([details](LICENSE_STATUS.md)).
- **Original proofs:** OpenAI, [openai/NavierStokesAndEuler](https://github.com/openai/NavierStokesAndEuler) at `f9e8bc5` (Apache-2.0). **Problem statement:** C. L. Fefferman, [Existence and smoothness of the Navier–Stokes equation](https://www.claymath.org/wp-content/uploads/2022/06/navierstokes.pdf), Clay Mathematics Institute. **Challenge statement:** Google DeepMind, [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures). The tools and their versions are in the [full write-up](docs/DETAILS.md#credit-rights-and-status).
- **AI use:** I did this work with AI assistants (OpenAI Codex and Anthropic Claude Code) under my direction. I chose the questions, decided what counts as evidence and am responsible for every claim ([details](docs/AUTHORSHIP.md)).
- **Releases:** [all releases](https://github.com/criguex/scientific-qa-evidence/releases), each one archived on Zenodo.
