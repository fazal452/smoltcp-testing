# Final Presentation Script (Extended and Refined, 10-15 Minutes)

This version is intentionally longer, with smoother transitions, emphasis cues, and fallback lines you can use if you need to stretch or compress time. It is aligned to the slide deck in final_presentation_slides.tex.

## Target Runtime

- Core script: about 13 minutes
- Optional expansion content: about 1 to 2 extra minutes
- Q and A: about 2 to 3 minutes

## Speaker Split

- Speaker 1: Slides 1-4, about 4:00
- Speaker 2: Slides 5-9, about 4:30
- Speaker 3: Slides 10-14, about 4:30

## Delivery Notes

- Speak slower on numbers and ratios.
- Pause briefly before each handoff.
- On image-heavy slides, narrate the story first, then reference one or two key values.
- If behind schedule, skip lines marked Optional.

## Slide-by-Slide Script

### Slide 1 - Title (Speaker 1, 0:00-0:40)
"Good [morning/afternoon], everyone. Today we are presenting our final quality assessment and security testing campaign for smoltcp version 0.12.0.

Our goal was not just to run tests, but to answer a bigger engineering question: how robust, standards-aligned, safe, and portable is this network stack when we evaluate it from multiple quality angles at the same time?

We tested across both Windows and WSL Linux, and we will show where behavior is consistent, where risk remains, and what should be improved next."

Optional add-on:
"Because smoltcp is often used in constrained systems, these findings are relevant both for reliability and for security posture under malformed or adversarial inputs."

### Slide 2 - Presentation Roadmap (Speaker 1, 0:40-1:15)
"Here is the roadmap. First, we define scope and methodology. Then we walk through results from mutation testing, functional partitioning, conformance checks, fuzzing, performance, coverage, and safety.

After that, we combine everything into a cross-platform summary and end with prioritized recommendations that are practical for future development.

As you listen, keep one theme in mind: we are connecting each metric to a concrete engineering decision, not just reporting pass or fail counts."

### Slide 3 - Project Context and Scope (Speaker 1, 1:15-2:25)
"smoltcp is a standalone event-driven TCP/IP stack written in Rust for embedded and resource-constrained systems. That context matters because embedded networking software needs to be correct under tight resource limits and hostile input conditions.

We focused on four modules with high protocol and parsing impact: storage reassembly, IPv4 packet handling, UDP handling, and TCP handling.

Our two execution environments were Windows 10 with an MSVC-based setup, and WSL Ubuntu 24.04 with a GNU and LLVM setup.

This dual setup helped us separate two things:
first, quality of the core implementation,
and second, portability of testing workflows and tooling across platforms."

Optional add-on:
"So when a suite fails on one platform, we can determine whether it is a code correctness problem or a toolchain portability problem."

### Slide 4 - Methodology Overview (Speaker 1, 2:25-4:00)
"We ran our suites sequentially and reproducibly on both platforms. The campaign included mutation adequacy, input space partitioning, RFC conformance, security fuzzing, performance benchmarking, white-box coverage analysis, and safety testing.

This mixed strategy is important because each suite answers a different quality question.

Mutation testing asks: can existing tests detect meaningful code changes?
Partitioning asks: do representative input categories behave correctly?
Conformance asks: does behavior align with standards expectations?
Fuzzing asks: what happens under broad unpredictable inputs?
Coverage asks: what code paths remain weakly exercised?
Safety asks: can malformed input cause panics, and where is unsafe code located?

Taken together, these give us a defensible quality picture rather than a single-metric snapshot.

I will now hand off to Speaker 2 for core findings from mutation, functional behavior, and fuzzing."

---

### Slide 5 - Mutation Adequacy Core Result (Speaker 2, 4:00-5:00)
"Our mutation campaign generated 333 first-order mutants across the four target files. Out of those, 229 were killed and 104 survived, giving a raw kill ratio of 68.77 percent.

We also performed focused manual analysis of top survivors and identified two equivalent mutants, meaning they do not change observable behavior in this tested context.

With that adjustment, adequacy becomes K divided by M minus E, or 229 divided by 331, which is 69.18 percent.

Module-level performance was uneven. Assembler was strongest at 89.41 percent, while IPv4, UDP, and TCP modules had lower ratios, pointing to missing boundary-condition assertions and path-specific checks."

Optional add-on:
"A key takeaway is that mutation testing gave us directional guidance, not just a score."

### Slide 6 - Why Survivors Matter (Speaker 2, 5:00-5:55)
"This slide explains why survivors are actionable. In our top five survivor review, two were equivalent and three were killable.

The killable ones concentrate around equality and edge-boundary logic in reassembly flows. That pattern is useful because it tells us exactly where to strengthen test design: exact-boundary segment placement, hole transitions, and adjacent contig behavior.

So the mutation campaign did two jobs for us:
first, quantify adequacy,
and second, reveal the highest-return test additions."

Optional expansion:
"This is also why we did not interpret all survivors as failures. Some are semantically equivalent under current behavior and should be classified instead of blindly counted as defects."

### Slide 7 - Input Partitioning and Conformance Link (Speaker 2, 5:55-6:55)
"For functional correctness, we built a UDP input partitioning model with six dimensions and generated 480 combinatorial cases.

We also added 216 IPv4 combinatorial cases, for a total of 696 functional test cases. All passed on both platforms.

We then complemented this with 9 RFC-oriented conformance cases. This pairing is important:
partitioning gives broad functional coverage,
while conformance cases check targeted standard-sensitive behavior.

Together, they confirm that implementation behavior is stable and repeatable, while also highlighting where implementation choices differ from strict RFC expectations."

### Slide 8 - Standards Deviations and Risk Framing (Speaker 2, 6:55-7:45)
"We documented two standards-related deviations.

First, IPv4 header length values below 20 bytes can be accepted if the buffer is long enough.
Second, UDP over IPv6 accepts checksum equals zero in the tested configuration.

These do not appear as random failures. They look like implementation choices. But from a security and interoperability viewpoint, permissive behavior can increase ambiguity under malformed traffic.

Our recommendation is to preserve existing behavior for compatibility, but add an optional strict mode so deployments that require tighter RFC enforcement can enable it directly."

### Slide 9 - Security Fuzzing Findings (Speaker 2, 7:45-8:30)
"We fuzzed five targets with libFuzzer. On WSL, campaigns completed without crash artifacts, and one target reached 759 unique coverage edges, showing meaningful exploration depth.

The important caveat is portability: on Windows, fuzzing was blocked by toolchain and sanitizer linkage issues, including sancov symbol and runtime DLL failures.

So our interpretation is balanced:
the implementation appears robust under these runs,
but the security testing workflow itself is not fully portable yet.

I will now hand over to Speaker 3 for performance, coverage, safety, and final recommendations."

---

### Slide 10 - Performance and Coverage Snapshot (Speaker 3, 8:30-9:35)
"For performance, we used a comparable custom loopback harness across both platforms. WSL averaged 52.15 Gbps, while Windows averaged 17.11 Gbps, roughly a three-times difference.

We treat this as an environment and stack behavior observation, not an immediate algorithmic fault.

For white-box adequacy, overall line coverage is close to 80 percent on both platforms. Coverage is strongest in assembler and weaker in TCP, which is expected given TCP path complexity.

Targeted enhanced suites reached approximately 98.5 to 98.8 percent region coverage in selected areas, showing that focused test design can quickly close specific gaps."

Optional add-on:
"So the issue is not inability to reach high coverage. The issue is where to apply effort for maximum risk reduction."

### Slide 11 - Safety and Dashboard Synthesis (Speaker 3, 9:35-10:35)
"Safety testing produced two important findings.

First, panic-safety checks passed for malformed and invalid inputs.
Second, our unsafe inventory found 18 unsafe occurrences, all confined to platform-specific PHY and FFI code paths. None were found in the core protocol parsing and state-machine logic.

That is a strong architectural safety property.

When we look at the dashboard holistically, functional correctness and safety dimensions are strong. The primary residual weakness is mutation adequacy in boundary-focused protocol logic, which gives us a clear improvement target."

### Slide 12 - Cross-Platform Summary (Speaker 3, 10:35-11:30)
"Across platforms, most suites were consistent: mutation, partitioning, conformance, safety, and coverage all ran and produced aligned conclusions.

The major portability gap is fuzzing on Windows due to tooling constraints, not necessarily because Windows-specific logic is incorrect.

This is an important practical lesson. In real QA pipelines, code quality and test-tool portability must both be treated as first-class engineering concerns."

### Slide 13 - Conclusions and Prioritized Recommendations (Speaker 3, 11:30-12:45)
"Our final conclusion is that smoltcp demonstrates strong robustness and safety characteristics, with clear opportunities to improve boundary-condition adequacy and standards strictness controls.

Our prioritized recommendations are:

1. Add targeted tests for killable mutation survivors, especially equality-boundary and transition logic in assembler and wire modules.
2. Add optional strict RFC behavior for IPv4 IHL and IPv6 UDP checksum handling so users can choose compatibility or strictness.
3. Expand Linux and WSL fuzz campaigns using longer time budgets and richer corpus growth.
4. Build a clang and LLVM-based Windows fuzzing path to remove current toolchain blockers.

If these steps are implemented, the project should gain both stronger assurance and better cross-platform security-testing maintainability."

Optional close line:
"In short: the stack is strong today, and we have a concrete roadmap to make validation even stronger."

### Slide 14 - Q and A Transition (Speaker 3, 12:45-13:05)
"Thank you for your time. We welcome questions on methodology choices, result interpretation, and which recommendation we would implement first in a production CI pipeline."

## Fast Compression Version (If You Are Running Late)

Use these shortcuts if needed:

- Slide 4: summarize methodology in 3 lines instead of full explanation.
- Slide 6: mention only the two equivalent and three killable result.
- Slide 10: cite only the 52.15 vs 17.11 Gbps numbers and move on.
- Slide 11: keep only panic-safety pass and 18 unsafe in PHY/FFI statement.

This usually saves about 1 minute 30 seconds.

## Backup Q and A Talking Points (Refined)

- Why is mutation adequacy below 70 percent?
	The survivor distribution shows concentrated boundary-case gaps rather than broad functional failure. This is a focused test design opportunity.

- Does zero fuzz crashes prove there are no bugs?
	No. It indicates no crashes were found under current time budgets and corpus evolution. We still recommend longer campaigns and ongoing fuzzing in CI.

- Why trust results if Windows fuzzing failed?
	Because all other suites were cross-platform and consistent. The fuzzing blocker is currently a tooling portability issue, and we explicitly separate that from code correctness.

- Why recommend strict RFC mode instead of always strict behavior?
	To preserve backward compatibility while enabling compliance-sensitive deployments to enforce stricter packet validation.

- What is the single highest-priority next task?
	Add targeted mutation-killing tests for equality-boundary logic in assembler and protocol wire modules.

## Handoff Lines You Can Reuse

- Speaker 1 to Speaker 2:
	"With the methodology established, I will pass to Speaker 2 for the core empirical findings."

- Speaker 2 to Speaker 3:
	"With functional and fuzzing evidence covered, Speaker 3 will close with synthesis, portability conclusions, and recommendations."

- Final close:
	"We appreciate your attention and feedback."
