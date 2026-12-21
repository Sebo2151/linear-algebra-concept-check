# AI HANDOFF: Linear Algebra Concept Check

This document is for future work with desktop AI coding tools (Codex, Claude Code, etc.). Read this before making substantive changes.

## 1. Pedagogical vision

The app addresses a recurring issue in introductory linear algebra: students often arrive expecting mathematics to be primarily a sequence of computational algorithms. They may practice row reduction successfully while paying much less attention to definitions, hypotheses, equivalences, and theorem conclusions.

True/false questions are useful because they demand conceptual discrimination without reducing the task to verbatim theorem recitation. The goal is to train habits such as:

- What does this definition actually require?
- Which direction of an implication is justified?
- Is a hypothesis missing?
- Is this statement confusing two nearby concepts?
- Can I produce a counterexample when the statement is false?
- Does the terminology even apply to the object being discussed?

This is **low-stakes, no-credit practice**, analogous to a graphical-limits trainer. It should feel safe to use repeatedly before homework, quizzes, and exams.

The app is not primarily a memorization system and should not become a reimplementation of Anki.

## 2. Core design choice: adaptive remediation, not full spaced repetition

The app stores only lightweight browser-local performance data.

It may:
- remember which concepts the student misses;
- resurface weak concepts somewhat more frequently;
- favor unseen questions;
- repeat a concept later through a different question;
- summarize conceptual weak spots.

It should NOT, absent a future explicit decision, grow features such as:
- forgetting-curve modeling;
- retention targets;
- due dates / overdue cards;
- elaborate interval scheduling;
- leech handling;
- cross-device review synchronization.

If the project begins requiring those features, consider exporting suitable material to Anki instead.

## 3. The unit of practice is richer than a flashcard

A typical interaction is:

1. Read a mathematical statement.
2. Commit to True or False.
3. On selected items, answer a second-stage “Why?” question.
4. Read a concise explanation.
5. For false statements, see a counterexample when that is the clearest diagnosis.

The second-stage “Why?” is especially valuable. Correct T/F recognition can coexist with a wrong reason, and the app should be able to expose that.

Two implementation rules follow from that, and both were learned the hard way:

- **The verdict is withheld until the “Why?” is answered.** Telling a student the
  truth value first hands them most of the reasoning question. The truth value,
  the button colouring, and the reason result are all revealed together, and the
  verdict distinguishes “right answer, wrong reason” explicitly.
- **Choices are shuffled at display.** The stored lists put the correct choice
  first in 62 of the first 64 items, which would have been learnable in a couple
  of sessions. Because display order is randomised per view, the stored index
  carries no meaning and does not need balancing.

Potential future interactions, if pedagogically justified:
- choose which hypothesis fails;
- choose a valid counterexample;
- match a statement to the definition/theorem that controls it;
- compare two almost-identical statements;
- small concrete matrix examples that ask the student to identify a pivot/basic/free variable without doing a full calculation.

Do not add interaction types merely for novelty.

## 4. Question-bank philosophy

The question bank is the central intellectual asset of the project. Code is secondary.

Questions should be generated systematically from conceptual nodes:
- direct use of a definition;
- negation of a definition;
- confusion with a nearby definition;
- theorem consequence;
- converse error;
- missing-hypothesis error;
- quantifier error;
- concrete counterexample;
- terminology/category error.

### Quality standard for every question

Before accepting a question, verify:

1. It has exactly one unambiguous truth value under the conventions of this course.
2. Any required hypotheses are present unless their omission is the point of the item.
3. The explanation is mathematically correct.
4. Any example/counterexample actually works.
5. It tests the intended concept, rather than obscure wording.
6. It is not a “gotcha” whose difficulty is mostly linguistic.
7. Its phrasing is independently authored and does not reproduce textbook prose.
8. It is tagged with the misconception it is designed to probe.
9. Difficulty and `variant` are plausible.
10. TeX renders correctly.

Favor clean sentences. Avoid double negatives and lawyerly wording.

### Words that quietly create two truth values

Standard 1 is the one most often broken by accident, and usually by a single word
rather than by the mathematics.

**“means”** slides between *is defined as* and *implies*, and the two readings can
disagree. “Linear independence of \(\mathbf{v}_1,\dots,\mathbf{v}_p\) means that no two of the vectors
are equal” is false as a definition and true as an implication, so the item had no
single answer. It was rewritten as “If no two of the vectors are equal, then the
list is linearly independent,” which is unambiguously false. Prefer **“if … then”**
for one direction and **“exactly when”** or **“if and only if”** for both. Use
“means” only where both readings agree, as in 1.4-spansrm-05.

Watch the same way for:

- **“can”** and **“must”** — “can be inconsistent” asks about existence of an
  example, “must be inconsistent” asks about every case. Decide which you want.
- **“any”** — “any three vectors span \(\mathbb{R}^3\)” reads as *every* to most
  students and as *some* to a few. Write “every” or “some”.
- **“only”** — placement changes the claim: “only pivot columns give free
  variables” is not “pivot columns give only free variables”.
- **bare plurals** — “vectors in a dependent list are combinations of the others”
  hides whether that is *some* or *all*. Quantify explicitly.

When a statement turns on a quantifier or on one direction of an implication, that
is often the point of the item. Make it the point in the wording too, rather than
leaving the reader to guess which reading was intended.

## 5. Core vs. hypothesis-awareness questions

The app deliberately distinguishes:

- `variant: "core"` — tests the mathematical relationship directly.
- `variant: "hypothesis"` — deliberately removes or alters a hypothesis, or probes a technically important edge.

Default practice should be mostly core questions. Hypothesis-awareness items are valuable, but if they dominate, students may learn the unhelpful meta-strategy “everything is false because some technical assumption is missing.”

Current sampling:
- **Mostly core** downweights hypothesis items.
- **Core only** removes them.
- **More hypothesis checks** upweights them.

This can be tuned later, but preserve the pedagogical distinction.

## 6. Truth-value balance

A badly imbalanced bank is gameable. Try to keep the bank reasonably balanced overall and within large topic groups.

The session sampler also downweights whichever truth value is already overrepresented in the current session.

Do not force exact alternation; that would itself become predictable.

### Balance within anything the student can see before answering

The quiz card **used to** display the variant ("Core concept" / "Hypothesis
awareness") and the difficulty before the student committed to True or False. Any
truth-value skew inside such a visible group is worse than overall skew, because it
converts an on-screen label into a partial answer key.

This was a real defect in the first version of the bank: every difficulty-3 item was
false, and hypothesis items were 4/5 false. A student could clear the hardest
questions by reading the badge instead of the statement — precisely the meta-strategy
section 5 warns about, reinforced by the interface rather than merely tolerated by it.

The **topic** badge is hidden until the answer is revealed, for a related reason. Most
concepts in §§2.1–6.5 hold exactly one true and one false question, so showing the
topic first would let a student who had seen one infer the other. Keep it hidden.

The variant and difficulty badges have since been removed from the quiz card. They read as internal jargon
to a student, and removing them closed the leak permanently. Difficulty and variant
remain in the data, in the validator's checks, and in the instructor viewer. **Do not
put them back on the card**; if some future design needs them there, the balance
requirements below become binding again rather than merely advisory.

`npm test` now warns on skew within each variant and each difficulty. Keep those
groups mixed, or remove the badge. The tolerance tightens as a group grows, since
a lopsided 5-item group means little and a lopsided 40-item group means a lot.

There is a standing authoring bias behind this. Easy items tend to be "state the
definition correctly," which reads as true; harder items tend to be "spot the
subtle error," which reads as false. Left alone this pushes difficulty 1 toward
true and difficulty 2 toward false in every section. It is worth deliberately
writing easy false items and harder true ones.

Known residue: §1.1 and §1.2 still sit at 65% and 59% true among their
difficulty-1 items. Fixing that means rewriting reviewed questions, so it is
left as an instructor decision rather than done silently. Every section written
since is close to even, which has pulled the global difficulty-1 figure down
from 66% to 57%.

## 7. Course organization and textbook independence

The course is based on Lay, so the section labels track that course organization. This is useful for choosing material students have already encountered.

However:

> The textbook may determine the curriculum map; the public question text should be ours.

Do not copy textbook exercises, examples, prose definitions, or theorem statements. Mathematical content should be restated independently.

Named course presets (“Homework 1,” “Quiz 1,” “Exam 1”) were tried and removed. Two problems, and both are reasons not to reintroduce them:

- Any pinned list of sections is hand-maintained, and drifts as soon as the course does.
- Coverage is not portable. Different sections of the same course at WFU do not sit at the same place on the same date, so an “Exam 1” preset is wrong for someone.

The Material control is instead a checklist of the sections in the bank, with an **All sections** master toggle. A student picks what they are studying; nothing in the repository has to be updated when the course moves.

## 8. Important mathematical nuance found during initial development

### Row-equivalent augmented matrices vs. equivalent systems

Safe statement:

> If two augmented matrices are row equivalent, then their corresponding systems have the same solution set.

The converse is false in general.

Reason: all inconsistent systems have the same empty solution set, but their augmented matrices need not be row equivalent.

Example in variables \(x,y\):

- \(x=0,\;0=1\)
- \(y=0,\;0=1\)

Both systems are inconsistent, hence equivalent under the definition “same solution set,” but their augmented matrices have different RREFs.

Do NOT encode a general biconditional here.

### “Need RREF for parametric form”

Pedagogically, RREF is the clean standard form from which students can read a parametric description directly. Mathematically, it is too strong to say RREF is *necessary*: REF plus back-substitution also suffices.

Current bank intentionally teaches:

- REF is enough to decide consistency.
- RREF makes the parametric description directly readable.
- It is false that obtaining a parametric description from REF is mathematically impossible.

This distinction prevents training an inaccurate theorem.

## 9. Current content scope

### §1.1
- linear equations;
- systems, solutions, solution sets, equivalence;
- no / one / infinitely many solutions;
- consistent vs. inconsistent;
- coefficient and augmented matrices;
- \(m\times n\) dimensions;
- matrix vs. system terminology;
- elementary row operations;
- row equivalence;
- solution-set preservation under row operations.

### §1.2
- leading entries;
- REF;
- RREF;
- uniqueness of RREF (not REF);
- pivot positions and pivot columns;
- Gaussian elimination;
- basic and free variables;
- choosing free variables and determining basic variables;
- parametric descriptions;
- existence and uniqueness theorem;
- REF for consistency;
- RREF as the convenient form for explicit solution descriptions.

### §1.3
- column vectors as \(n\times1\) matrices;
- equality, addition, scalar multiplication;
- the zero vector, and the scalar/vector distinction;
- geometric picture in the plane and space, parallelogram rule;
- algebraic properties of \(\mathbb{R}^n\), and the \(-\mathbf{v}\) / \(\mathbf{v}-\mathbf{w}\) notation;
- linear combinations and weights;
- the vector equation and its equivalence with an augmented-matrix system;
- span;
- span of one nonzero vector as a line, of two non-parallel vectors as a plane.

### §1.4
- the product \(A\mathbf{x}\) as a linear combination of the columns of \(A\);
- matrix equations;
- the equivalence of \(A\mathbf{x}=\mathbf{b}\), the vector equation, and the augmented-matrix system;
- solvability of \(A\mathbf{x}=\mathbf{b}\) as membership of \(\mathbf{b}\) in the span of the columns;
- what it means for a set of vectors to span \(\mathbb{R}^m\);
- the four equivalent conditions, including a pivot position in every row;
- the row-vector rule;
- distributivity of \(A\mathbf{x}\) over addition and scalar multiplication.

### §1.5
- homogeneous systems, and why they are always consistent;
- trivial and nontrivial solutions;
- a nontrivial solution exists exactly when there is a free variable;
- the solution set of \(A\mathbf{x}=\mathbf{0}\) as a span, including the \(\operatorname{Span}\{\mathbf{0}\}\) case;
- parametric vector form;
- the \(\mathbf{p}+\mathbf{v}_h\) description of the solutions of a consistent \(A\mathbf{x}=\mathbf{b}\);
- the consistency hypothesis that description requires;
- translation as the geometric picture, and why a solution set with \(\mathbf{b}\ne\mathbf{0}\) is not a span.

### §1.7
- the definitions of linear independence and dependence;
- linear dependence relations, and the force of "not all zero";
- independence of the columns of \(A\) versus \(A\mathbf{x}=\mathbf{0}\) having only the trivial solution;
- one-vector and two-vector cases;
- dependence as some vector being a linear combination of the others, including the indexed form;
- more than \(n\) vectors in \(\mathbb{R}^n\) are dependent;
- a list containing the zero vector is dependent.

### §1.8
- matrix transformations \(\mathbf{x}\mapsto A\mathbf{x}\), and which space is the domain;
- domain, codomain, image, range, and why range is not codomain;
- the definition of a linear transformation, and that it has two requirements;
- every matrix transformation is linear;
- \(T(\mathbf{0})=\mathbf{0}\), and that its converse fails;
- the single criterion \(T(c\mathbf{u}+d\mathbf{v})=cT(\mathbf{u})+dT(\mathbf{v})\);
- linear transformations preserve linear combinations, but not independence;
- contractions and dilations.

### §1.9
- the standard matrix, its columns \(T(\mathbf{e}_j)\), and its uniqueness;
- constructing a standard matrix from given values of \(T(\mathbf{e}_j)\);
- a linear transformation is determined by the images of \(\mathbf{e}_1,\dots,\mathbf{e}_n\);
- onto and one-to-one, kept carefully apart;
- one-to-one exactly when \(T(\mathbf{x})=\mathbf{0}\) has only the trivial solution;
- onto exactly when the columns span, one-to-one exactly when they are independent;
- reading those properties from pivot positions in REF or RREF;
- reflections, shears, projections and expansions as linear transformations;
- the square case, where onto and one-to-one imply each other.

### §1.6 is deliberately absent

Section numbering skips from 1.5 to 1.7 because the course does not cover §1.6.
Nothing is broken. Do not "fix" it by renumbering, and remember that a label such
as "Sections 1.1–1.7" would misdescribe the bank.

### Scalars are real

The course does not treat complex vector spaces. Keep every statement, example,
and explanation over the real numbers. An earlier item about complex coefficients
was removed for this reason. Where a claim genuinely depends on the field — a
system having exactly two solutions, or a free variable forcing infinitely many —
say "real" rather than leaving the scalars unspecified.

### Additional sections from the course review sheets

Each section below has at least 11 questions, including at least two reasoning prompts.
Most concepts have one true and one false question; see the note on the topic badge in §6.
Some items go slightly past the review sheets and were kept by instructor decision:
`5.2-eigenvectors-under-similarity` and `2.9-basis-coordinates-03` (both rated difficulty 3),
and `5.3-powers-using-diagonalization`.

- §§2.1–2.3 cover matrix operations, inverses and the invertible matrix theorem.
- §§2.8–2.9 cover subspaces, bases, coordinates, dimension and rank.
- §§3.1–3.2 cover cofactor expansion and determinant properties.
- §§5.1–5.3 cover eigenvectors, characteristic polynomials, similarity and diagonalization.
- §§6.1–6.5 cover orthogonality, projections, Gram-Schmidt, QR and least squares.

## 10. Data model

Questions live in `questions.js` as plain data. Keep content separate from UI logic.

Current schema:

```js
{
  id: "1.2-existence-06",
  section: "1.2",
  topic: "Existence and uniqueness",
  concept: "unique-solution",
  statement: "...",
  answer: false,
  difficulty: 2,
  variant: "hypothesis",
  misconception: "...",
  explanation: "...",
  counterexample: "...",       // optional
  why: {                       // optional
    prompt: "...",
    choices: ["...", "..."],
    correct: 0
  }
}
```

Use stable IDs. Once students may have stored local history, changing an ID makes the app treat the question as new.

### TeX inside JavaScript strings

Every backslash in a TeX macro must be doubled, because these are JavaScript string
literals. Writing `\ne` instead of `\\ne` does not raise an error: JavaScript consumes
it as a newline, and MathJax then silently renders `be0` where `b \ne 0` was intended.
Unrecognized escapes such as `\c` are worse — the backslash is simply dropped, leaving
no trace at all. `npm test` catches the control-character half of this; the rest is
caught only by reading the rendered page.

### Vector notation

Bold every named vector: use forms such as `\(\mathbf{x}\)`, `\(\mathbf{b}\)`,
`\(\mathbf{v}_j\)`, and `\(\mathbf{e}_j\)`. Matrices such as `\(A\)` and scalars
such as `\(c\)`, `\(x_1\)`, and `\(v_i\)` when \(v_i\) denotes an entry of
\(\mathbf{v}\) remain italic. A concrete column written with `bmatrix` already
displays its vector structure and needs no additional bolding.

Use `\(\mathbf{0}\)` for zero vectors. Keep ordinary `\(0\)` for scalar zero,
zero entries inside concrete vectors or matrices, and scalar equations such as
`\(0=5\)`. These distinctions are pedagogically load-bearing because students
often confuse scalars and vectors, especially around homogeneous equations and
trivial solutions.

### Concept tags are load-bearing

`concept` drives the adaptive resurfacing, so it is not a free-text label. A concept
carried by a single question can never be revisited through a different item, which is
the whole promise of section 2. Two questions that are the two directions of one
implication should share a concept, or the engine cannot connect them.

## 11. Local adaptivity

`app.js` currently uses:
- concept miss rate;
- per-question exposure/miss counts;
- novelty bonus;
- question-mix weighting;
- rough T/F balancing.

This is intentionally simple and interpretable.

**A non-finite weight is silently catastrophic.** The picker walks a running total
and returns the first item where the remainder drops to zero. If any weight is
`NaN`, every comparison is false, the loop falls through, and the sampler returns
the *last question in the bank* on every call. That happened once, from a
`whyMissed` field that is only written on a wrong answer and so read as
`undefined` for a concept whose reasons had all been right: 300 consecutive
sessions opened with the same §1.9 question.

The sampler now lives in `sampling.js` rather than inside `app.js`, and
`tests/sampling.test.mjs` covers it. Two rules govern those tests:

- **Exercise the shipped code.** The bug initially escaped a hand-check because
  that check reimplemented the weight formula, found it uniform, and cleared the
  sampler — while the real sampler was broken. A test that copies the logic tests
  the copy. `app.js` therefore calls exactly what the tests call.
- **Assert on distributions.** Every individual return value was a legitimate
  question. Only the aggregate was wrong, so single-call assertions cannot see it.

The suite is written to fail if any of four defences is removed: the absent-count
guard in `conceptWeakness`, its range clamp, the finiteness clamp in `weightFor`,
and the bad-weight guards inside `pick`. Each was verified by reintroducing that
specific defect and confirming a red run. If you change this code, do that again —
a sampler test that has never been seen to fail is not evidence of anything.

Potential next improvement:
- separate T/F correctness from “Why?” correctness at the concept level;
- distinguish a student who knows the truth value but repeatedly chooses the wrong justification;
- optionally resurface a missed concept after several intervening questions within the same session.

Do not add an opaque ML model.

## 12. Privacy and persistence

Progress is stored in `localStorage` under:

`linear-algebra-concept-check-v1`

Unsent question reports are stored separately under:

`linear-algebra-concept-check-reports-v1`

The two are deliberately separate keys, so that resetting practice history does
not discard reports and vice versa.

No account or backend exists.

### The bank is public; plan around it

Everything the site serves is readable. `questions.js` is a plain script, so any
student can read every statement, answer, and explanation. This is not a leak to
be patched — it is what a static site with no backend means.

Two consequences worth holding on to:

- `viewer.html` is **unlisted, not private**. It adds no exposure. Do not add a
  passphrase and describe it as protection.
- Anything that must stay unseen cannot live in this repository at all. Reserved
  homework lives in `instructor/`, which is gitignored in full, and is never
  loaded by the app or the viewer. A public GitHub repository is readable even
  before Pages publishes it, so "committed but not deployed" is not a safe state.

Reports are sent only when a student chooses to, and the app prefills only the
question id and their answer. The category and the description are typed on the
form itself. Do not extend the prefill to include stored progress: that would
quietly turn a no-tracking tool into a tracking one.

The division of labour is deliberate. Prefill can fill a Google form but cannot
submit it, and a background POST to the form endpoint is ruled out by the
sign-in requirement below. A second press is therefore unavoidable, so the app
collects nothing the form already asks for. Otherwise a student types their
description once and then meets two buttons called Submit, which reads as a bug.
If you ever add fields back to the app dialog, make sure they are not fields the
form also asks for.

The destination form restricts responses to signed-in users, so a report also
carries the student's identity. That was a deliberate choice, and the report
dialog states it plainly before they send. Treat the dialog's wording as a
promise that must keep matching the form's settings: if the restriction is ever
lifted or tightened, update the wording in the same change.

If the storage schema changes incompatibly, migrate it or deliberately increment the versioned key.

## 13. Likely next steps

Recommended order:

1. ~~Instructor review of the existing §1.1–1.2 bank.~~ Done; the bank grew from 53 to 74 items in response.
2. ~~Add or revise questions where coverage is thin.~~ Done for singleton concepts; every concept now has at least two questions.
3. ~~Add course presets (“Homework 1: §§1.1–1.2”).~~ Dropped deliberately — see §7.
4. Improve second-stage “Why?” coverage. Coverage is 100/487 overall, and **every
   difficulty-3 item has one** — treat that as the standing rule when adding hard
   items. It had quietly lapsed for six items across §§1.4–1.7 before being caught
   and fixed; a claim in this document that it held was wrong at the time.
5. ~~Add a developer-only question browser / filter page for reviewing the bank.~~ `viewer.html`.
6. Add lightweight within-session resurfacing of missed concepts.

### Deferred deliberately, in rough priority order

These were identified in review before the first public release and held back to
keep it shippable. None is a defect; each is a real improvement.

- **More second-stage prompts.** Coverage is 100/487, so a twelve-question session
  meets about two and a half. Several exam-central concepts have none at all:
  `linear-transformation` 0/6, `onto` 0/5, `one-to-one` 0/5, `linear-independence`
  0/5, `function-vocabulary` 0/7, `standard-matrix` 1/8. Strengthen those first
  rather than chasing a uniform percentage.
- **Ask the student to pick a counterexample.** Section 1 lists producing a
  counterexample as a target habit, and the app never exercises it — students only
  ever read one. Sanctioned by section 3; needs a new interaction type.
- **Review-your-misses on the results screen.** Explanations are described as part
  of the practice but vanish on Next, and the results screen shows concept bars
  rather than the questions themselves.
- **A concept-first sampler.** The current sampler weights *questions*, so a
  concept with eight questions gets four times the exposure of one with two, and
  weakness weighting multiplies that rather than correcting it. Choosing a concept
  first, then a question within it, matches the model section 2 describes and
  makes within-session resurfacing natural. Reasoning performance is already
  recorded per concept (`whySeen` / `whyMissed`) and feeds `conceptWeakness`.
- **Concrete items in §§1.1–1.2.** Only 19 of 487 statements display an actual
  matrix, and §1.1, §1.2, §1.7 and §1.8 have none. §1.2 is the worst case: it is
  about echelon forms and pivots, and a student never sees one. Section 3 already
  sanctions small displayed matrices for identifying a pivot or a free variable.
- **Bundle MathJax locally.** It loads from a CDN; if that is blocked the app is
  unusable. There is now a warning banner when it fails to arrive, which is the
  cheap half of the fix.
7. ~~Only after the pedagogy feels right, expand to §§1.3+.~~ §§1.3–1.5 and §§1.7–1.9 added.

Difficulty is bottom-heavy (199 / 251 / 37 across levels 1–3), though far less so
than it was, and level 2 is now the largest group. This is deliberate for §1.1,
which is genuinely easy material, and has been accepted. Revisit it if later
sections inherit the same shape without the same excuse.

`viewer.html` is the developer question browser. Keep using it for editorial
review before and after validator changes.

### Student-facing text is not developer-facing text

The app's copy was originally written in the register of this document, which made
it read as a pitch to a colleague rather than instructions to a student. The tell is
grammatical: the student was never the subject of a sentence. "These questions are
designed to…", "The app deliberately uses…", "It remembers…". Rewriting so the
student is the subject — "You'll see a statement and decide…" — fixes most of it.

Two related rules:

- Internal vocabulary must not reach the interface. `core`, `hypothesis`,
  `difficulty 2/3`, and raw `concept` slugs are our categories, not a student's.
  Concept slugs get written-out labels in `concept-labels.js`, which the app and
  `viewer.html` both load so they cannot drift apart. The map is a deliberate
  partial override: most slugs title-case into good English and need no entry.
  Add one when a new tag would not. The viewer lists the fall-throughs so they can
  be skimmed, and shows the student-facing label when you hover a concept tag.
- The title says "True/False Practice" on purpose. It names the format and bounds
  the claim, so that doing well here is not mistaken for being finished. The results
  screen repeats the point, since that is where overconfidence actually forms.

## 14. Things to avoid

- Turning the app into a graded homework platform.
- Randomly generating mathematical statements at runtime.
- Using an LLM to decide truth values live.
- Excessively tricky omitted-hypothesis questions.
- Copying textbook prose/problems.
- Treating raw accuracy as mastery without looking at concept tags.
- Adding login/backend infrastructure without a clear pedagogical need.
- Reimplementing Anki-style scheduling.
- Over-animating a tool whose central task is careful reading.

## 15. Testing

Run:

```bash
npm test
```

before committing question-bank changes.

The validator is intentionally simple. It should grow as repeated content errors reveal useful invariants to enforce.
