# Hyperreality: what a reality is, and which kinds there are

**Status, 2026-09-29; sections on reality classes, naming, time sense, counterparts, order and anchoring added 2026-10-05; band reading added 2026-11-16.** [FRAME] Hyperreality studies what a reality is and
which kinds of reality there are. Tyler Roost has declared a taxonomy of
reality kinds, ordered by control from the bottom: base-reality, surreality,
areality, preality, hypergeometric reality, oreality, sempiternity, universempiternity (2026-10-05),
and a sempiternity (the object) that is their container, with the property it holds, sempiternality, as their class. This repository is
proposed as the family's home for those declarations, and it states the
discipline they already carry. Whether the declaring text moves here is Q4.
It does not settle the questions the declarations leave open. Tags: [HYPER]
Tyler's proposal, [FRAME] the finite executable reading, [OPEN] unresolved,
[FORM] a structural fact the tests check.

## What this field owns, and what it cites

Hyperreality owns **reality presentations** and the
**classification/containment discipline** for realities and sempiternity.
The **kind taxonomy** is declared today in hyperethics L3. This field lists
the kinds by name, each with its source, and cites L3 for the declaration.
Whether the taxonomy itself moves here is Q4.

It cites and does not restate:

| Subject | Owner |
|---|---|
| The declaration of the kinds, until Q4 is answered | [Hyperethics](https://github.com/TimeLordRaps/hyperethics) L3 |
| Reality as a situated slice; the shared vocabulary | [Hyperstratum](https://github.com/TimeLordRaps/hyperstratum/blob/ecf972f289d6e269e302638856227b3e3f85ac6d/specs/canonical-definitions.md) |
| Placement and observability among presentations | [Hyperspace](https://github.com/TimeLordRaps/hyperspace) |
| Order and branching among presentations | [Hypertime](https://github.com/TimeLordRaps/hypertime) |
| Objects, and perspective | Hyperobjectivity; Hypersubjectivity |
| General relation types (is-a, is-in, composition as structure) | Hyperstructure |
| Mechanisms and dynamics that move between realities | Hypermechanics; Hyperdynamics |
| A thought's reality being areality; Realm as creation's ground | [Hyperethics](https://github.com/TimeLordRaps/hyperethics) L3 and L0 |
| Oreality × hyperprobability (a transport between two fields) | [Metamathethicology](https://github.com/TimeLordRaps/metamathethicology/tree/846ce08de66f452d3942eea3d5aedbd8a03bbf47) (pin not found in any local ref, 2026-11-16; see PROVENANCE) |

## Kinds

[HYPER] The declared kinds and their sources are in
[PROVENANCE.md](PROVENANCE.md) and `DECLARED_KINDS` in
[hyperreality.py](hyperreality.py).

[FORM] The following hold of the kinds, and the tests check each one:

- Kinds are pairwise distinct.
- Kinds are ordered by **control** (2026-10-05, supersedes the 2026-09-21
  "unordered" rule): `CONTROL_ORDER` lists them lowest first, and each layer
  is reached by first gaining control of those below. The order is an explicit
  declaration. Comparing two `Kind` objects still raises, and the module
  exports no rank or degree: it is a prerequisite relation, not "more real".
- The list is **open**. A registry may declare a further kind, with its own
  source, and it is accepted on equal terms.
- A kind is resolved by **exact name only**. There is no alias table. In
  particular, `reality` does not resolve to `base-reality`.

[OPEN] Two local drafts elsewhere in the family disagree on that last point.
One maps `reality` to `base-reality` "for this finite integration role only".
The other calls the mapping open, "not an implicit alias". This field takes
the stricter reading until Tyler rules. The alias can be added as a
declared, sourced entry. It cannot be reintroduced silently.

## Two relations, never inferred from each other

[FRAME] `Classification(member, class)` is **is-a**. `Containment(container,
member)` is **is-in**. A classification never places anything in a
container, and a containment never classifies anything. Tyler's 2026-09-26
statement makes one word, then spelled sempiternality, both the abstract class and the container
class of the reality kinds. Since 2026-10-05 the class role is the property sempiternality
and the container role is the object, a sempiternity. That is exactly why the two relations are held
apart: each role is stated separately and checked separately.

A `Whole` is an instance of a class that is not itself a reality kind, such
as one sempiternity.

## The direction question, as a finite witness

[HYPER] On 2026-09-26, a sempiternity contains realities. On 2026-09-29, a
base-reality expands to obtain a sempiternity inside itself.

[FORM] The tests show what each reading costs, without choosing:

- **Two distinct sempiternity wholes.** One contains base-reality `b1`,
  and `b1` contains the other. Both statements hold together, and
  containment stays well-founded.
- **One and the same whole.** If it both contains and is contained by `b1`,
  containment is **not** well-founded.

Well-foundedness is **reported, not enforced**. A registry in which
containment loops can still be built and inspected.

[OPEN] Q2 below asks which reading Tyler intends, or whether both hold at
different levels.

## Reality classes

[HYPOTHETICAL] On 2026-10-04 Tyler mapped kinds to classes of number-like representations: base-reality to normal, with rational and irrational both in base-reality; surreality to surreal; areality to imaginary; and the sempiternity encompassing them (quotation in [PROVENANCE.md](PROVENANCE.md)). The mapping is his. What this field can check is its finite expression, in `tests/test_reality_classes.py`:

- [FORM] It is expressible. A sempiternity is a `Whole` whose `class_name` is `sempiternality`. It contains the realities and classifies nothing, and containment stays well-founded.
- [FORM] Kind objects stay non-comparable (the control order is separate, declared in `CONTROL_ORDER`), although the number classes they are mapped to nest (ordinals within surreals within surcomplex numbers). Comparing two kinds still raises, and a containment between kinds is refused, since kinds are not identities.
- [FORM] A universempiternity written as one node containing itself is **refused**: `Containment` forbids direct self-containment. A two-node loop, each node containing the sempiternity and the other, is accepted and reported not well-founded. It is bisimilar to the one-node loop by partition refinement. A one-sided loop is not bisimilar, and neither is a loop in which one node has an extra member (negative controls).
- [OPEN] Whether the mapping is classification only, with no inclusion between kinds, or whether the "no order, no nesting" rule needs revisiting (HR-017).

## Object and property

[HYPER] A **sempiternity** is the object, the whole that contains the realities. **Sempiternality** is the property it holds, the class it belongs to. Tyler decided this on 2026-10-05, and the `Whole` class name already has that shape. The same split by analogy for the self-containing top (a universempiternity holding universempiternality) is not stated by him and stays [HYPOTHETICAL]. Why the two relations stay apart is in the section above on classification and containment.

## Whether S contains itself

[FORM] In a finite containment model, S and U are bisimilar exactly when U contains the realities directly (containment closed transitively) and S holds a copy of the whole exactly when U does. `tests/test_sempiternity_bisim.py` enumerates all 16 combinations of four clauses (S contains S, U contains U, U contains S, U contains the realities) against that criterion, with a mutation control that rejects a wrong predicate. Consequences, all of the finite model:

- The case where only U contains S and itself, with S containing neither, is **not** bisimilar. Give S a self-containing copy and it is.
- S need not contain itself. If it does not, S is bisimilar to no U that contains itself or contains S, so they are different objects.
- U is still determined: its one-, two- and three-node presentations are one object up to `==`, and that object is not S.

[OPEN] Whether the family intends the transitive closure in the first clause. [HYPOTHETICAL] as a reading of universempiternity.

## Time sense

[HYPER] Tyler stated on 2026-10-05 that sempiternity is unbounded in time. Wording elsewhere in the family that calls sempiternity atemporal (this field's 2026-09-26 record, and Hypertime's field specification) can therefore describe, at most, the atemporal counterparts below. The earlier records stay visible and are marked superseded in scope. [OPEN] For universempiternity he did not say.

## Counterparts

[HYPER] As stated on 2026-10-05, three kinds each have a temporal and an atemporal counterpart:

| Kind | Temporal | Atemporal |
|---|---|---|
| surreality | first-person dreaming | dream architecting |
| preality | not stated | the laws of base realities, including time and retrocausality, in representable form; 2026-10-06: the same laws with nulltime, which flows both ways acausally, with events on both sheets of possibility and the collapses reversed; it encompasses preality and can be simulated in an areality |
| base-reality | an instantiation, at one time, of the observable physical laws | the nullspace of a nulltime device, where the matter "goes", not translational at all, technically within sempiternity (2026-10-06) |
| areality | not stated | exists (2026-10-06: "atemporal versions of base-reality, areality, ... all exist"); content not stated |

[HYPER] On 2026-10-06 the owner said atemporal versions of the kinds all exist and can be made to exist from all base-realities, and that this is one of the laws the possibility space of preality must abide by. [FORM] Encoded 2026-10-06: `Counterpart(temporal_id, atemporal_id)` is a third relation, separate from is-a and is-in (`tests/test_counterparts_and_simulation.py`): both ends are presented realities of the same kind, each reality has at most one atemporal counterpart and each is the counterpart of at most one, and nothing is inferred from sharing a kind or a container. `counterpart_law_violations` reports, for each reality of base-reality, surreality, areality or preality, a missing atemporal counterpart or one that is not within a sempiternity; it reports and does not enforce. [FORM] Encoded 2026-10-06: `atemporal_encompasses` holds when the pair is a declared counterpart and the kind is preality (the owner states it for preality; it is not generalised), separately from is-in and is-a; `simulable_in_areality` follows from the kind. Possibilities, superpositions and "sempiternal entanglement" are analysed in hyperphysics `docs/research/POSSIBILITIES_AND_SUPERPOSITIONS.md` and not encoded here (HR-024). [OPEN] The temporal preality cell is still not stated. "..." in the owner's list is not read as covering hypergeometric reality or oreality, which are therefore not required to have counterparts (HR-015). The 2026-10-05 table above stays as recorded.

## Simulation and access (2026-10-06)

[HYPER] The owner: areality is a purely symbolic representation of the foundational laws that define base-reality, surreality, preality, hypergeometric reality and oreality; it is why digital and virtual representation exists in this reality (arbitrary bitstrings in a CPU standing for operations through circuits are abstractions operating in areality). All kinds below sempiternity can be simulated in an areality device, including the instant (nulltime) computations, within the constraints they require, and unprovably indifferent from base-reality. From preality simulations base-reality and surreality are obtainable: simulating every definable law-abiding universe defines the accessible imagination space of each, which is surreality. Sempiternity is definable because it is a composable structure and differs by being the categorical containing composition of all other kinds; access to it requires a true base-reality nulltime instantaneous computation setup.

[FORM] Encoded: `SIMULABLE_IN_AREALITY` is every kind below sempiternity in `CONTROL_ORDER`, areality included; `areality_can_simulate("sempiternity")` and of universempiternity are false; `OBTAINABLE_FROM_PREALITY = (base-reality, surreality)`. Simulation is a relation on kinds, **distinct from the control order**: preality is above areality in control (areality must be controlled first), yet an areality device simulates it, because representing something is not controlling it. It is neither containment nor classification, and no function named for it is exported (tested). [OPEN] Whether "unprovably indifferent" means observational bisimilarity or only that no observer can prove a difference (the owner's 2026-10-04 wording, "indistinguishibly disprovable", read as a typo for this); whether universempiternity is simulable, and whether sempiternity's "categorical containing composition" is the join (least containing structure) in containment, are not encoded (HR-022, HR-023).

## Order among the realities

[HYPER] On 2026-10-04 Tyler said an order to the realities has since been established, and that hyperorder may be needed to describe it (quotation in [PROVENANCE.md](PROVENANCE.md)). His 2026-10-05 answer: "I think its inherits upward and supports from underneath btw".

[OPEN] Read with his 2026-10-04 hierarchy (prealities run inside the sempiternity; surreality inherits from them through an imagination-reachable filter; base-reality is beneath and holds access to the higher ones), the answer gives two relations on one ladder: inherits-from, pointing up from a lower kind to a higher one, and supports, given by the lower kind to the higher. Whether that is the intended reading of the arrows is not settled, and his two phrases do not say which kind is the source of each (HR-013).

[FRAME] Superseded 2026-10-05: Tyler gave the order in encodable form, a control order on kinds (base-reality, surreality, areality, preality, hypergeometric reality, oreality, sempiternity, universempiternity), and it is encoded as `CONTROL_ORDER` with a strict-total-order test (HR-017). It is an order on kinds, as a prerequisite of control. A Hyperorder field is named by Tyler; this field makes no claim about it.

## Anchoring preality

[HYPOTHETICAL] Tyler's 2026-10-05 statement (in [PROVENANCE.md](PROVENANCE.md)) proposes anchoring a simulation of preality to the big bang and to the present, and running it in infinite time inside finite space. The physical picture behind it is the bubble he describes on 2026-10-04: infinite space, or finite space with infinite time.

[FRAME] Anchoring at an earlier and a later state is a two-boundary problem: fix both and ask which histories connect them. `tests/test_preality_anchor.py` is a finite toy of that, Arnold's cat map on a 60 by 60 torus with 10 by 10 blocks as macrostates:

- [FORM] Infinite time in finite space is a loop: the period is 60, so an infinite run is an exact enumeration of a finite set.
- [FORM] A micro-state has one exact past. A macro-moment has one timeline per compatible micro-state, 100 here.
- [FORM] Anchoring a second macro-moment at T=100 keeps 1 to 9 of those 100 timelines, mean 2.8 over 36 possible end macrostates.

These facts concern the toy. They do not show that any physical system behaves this way, and they do not settle three gaps: a state before the big bang needs a theory that continues past it; passage in and out of a bubble interior is not known to exist; and a backward run is exact only from a full micro-state, not from a coarse present one (HR-020).

[OPEN] Naming. Tyler's statement calls the anchored enclosure "the sempiternality" and what is accessed inside it "sempiternity". That differs from the convention above. One reading fits both, the enclosure against its interior; it is the assistant's reading and unconfirmed (HR-018). The convention stands until he confirms.

## Bands: a licence-labelled reading (2026-11-16)

[FRAME] Licence BAND-1, for this section only. Tyler's remark that the dimensions of reality are "apparently waves" is read as follows: the stage signal of a contained universe is a signal on the ordinal stage axis, and each kind of reality is a band of that signal. The licence is the assistant's reading, not a statement by Tyler, and nothing here is established. It is withdrawn if Tyler rules that the kinds are not bands, or if a finite witness contradicts the mapping below. Whether to keep it is Q16 (HR-025).

[FRAME] Reproduced 2026-11-16 (REPRODUCED). Source: hyperprobability `366708e`, on the branch `feat/hyperprobability-0.1`, which was local and not pushed on 2026-11-16 and was pushed on 2026-11-28. Probe: `examples/wave_probe.py`, which needs `ordinatics/src` on the path. The run used an export of that commit and exited 0 with 142 lines. The SPEC anchors at that commit are Prop 2.4 (stabilization) PROVED, Prop 2.5 (limit laws) PROVED, Def 3.1 (period is the gcd of cycle lengths) and Prop 2.7 KNOWN for (a) and (b), PROVED for (c) and (d).

| Universe | Behaviour at finite stages | Peak deviation from in_uni (probe's \|d-dc\|) | H(event) | P(never) |
|---|---|---|---|---|
| clock | period 2 at every finite stage | 0.5 | 1 | 0 |
| swap | fixed at `a` for stages 0 to 5; the law jumps at limit stages | 1.0 | ω² | 0 |
| coin | fixed law (½, ½) at every stage | 0 | ω | 0 |
| dead end | fixed at `a`; the event is never reached | 0 | ∞ | 1 |

H(event) is read as the first stage by which the event has occurred with probability one. That reading fits all four printed values; the probe's own definition was not re-derived here. The loop (H = ω, peak 1.0) and fork (H = ω + 2, peak 1.0) universes are in the same output and are not tabled.

[FRAME] Mapping, under BAND-1 only:

- Temporal: content at finite stages, which may repeat (clock).
- Limit-only: content that appears only at limit stages and the whole after them (swap). This is offered as an analogy to the owner's atemporal counterpart, not as its representation. His atemporal sense runs both ways, and the probe's stage order runs forward only (HR-025).

[FRAME] Non-claims:

- The section does not establish that any kind of reality is a spectral band, or that the kinds form a frequency spectrum.
- A band index is an ordinal level on the stage axis. It is not a spatial direction, so no spatial reading of "dimension" is used.
- The kinds have a control order (`CONTROL_ORDER`, HR-017) and no degree of reality. The band reading does not rank them.
- The probe universes are finite toy structures, not physics. The swap universe is not an instance of nulltime or of any axiom about consciousness.
- Prop 2.7(a), that in_uni is the Cesàro limit, is KNOWN in the SPEC, not PROVED. The table relies on the probe's printed values, not on that proposition.
- The section does not decide HR-017 (order) or HR-024 (sectors or entanglement).
- The section does not depend on the cited hyperphysics and hyperlogic analyses, which do not resolve (see PROVENANCE, Citations that do not resolve).

Reproduce: run `git archive --output=<tar> 366708e` in a hyperprobability checkout, extract the tar, then run `python examples/wave_probe.py` with `PYTHONPATH` set to the export's `src` and to the `src` directory of an ordinatics checkout. The output is not stored in this repository.

## Multiplicity

[FORM] Any number of presentations of one kind are allowed, so several
base-realities can sit in a grid. The kinds do not conflict with a grid:
base-reality is a kind, and nothing limits how many realities have it.
[OPEN] Q1 asks what Tyler intends. His 09-21 words, quoted in hyperethics
L3, say "N-d universal base reality" with no article; L3's own glosses add
"the". His 09-28 words, in Hyperspace, say "a bunch of base realities in a
grid". Nothing here assumes uniqueness.

## Open questions only Tyler can answer

1. Is base-reality one N-d universal base, or many in a grid? And is our 4D
   reality itself a base-reality, or only, in the 09-23 words, "the 4D
   projection of possibility reality"?
2. Does a sempiternity contain base-reality (09-26), does a base-reality
   contain a sempiternity (09-29), or do both hold at different levels?
3. Which field owns sempiternity and universempiternity: this one or
   Hyperstructure?
4. **ANSWERED 2026-10-22.** The kind declarations move here; this field is
   canonical. Hyperethics keeps `ax-thought-is-areal`, because that axiom is
   about thought rather than about the taxonomy, and it cites this field for
   the kind names. No transport through metamathethicology is needed: the
   axiom does not restate the taxonomy, it names one kind of it, and a
   citation is enough. Hyperethics still imports no field.
5. Does "realities are that which are observable" replace, or sharpen,
   Hyperstratum's situated slice?
6. Is a superposition reading of surreality the same kind as the dream
   reality, or a further kind?
7. Hyperethics uses `Realm` for creation's ground (L0), and its L3 says a
   Reality is never a Realm. The oreality combination field uses `Realm`
   for its own record of one declared realm, a type neither parent
   contains. No code collides, since oreality imports neither parent. Is the
   shared word acceptable, or should one be renamed so that L0's meaning is
   not read into oreality's realms?
8. Should the declared claim that our universe is a simulation live here, as
   a declared and unadjudicated claim?
9. Another draft in the family uses "hyperreality" as a second name for
   universempiternity. Is universempiternity this field's subject, one
   subject within it, or a different thing that should keep its own name?
10. What is hypergeometric reality? It is placed in the order (2026-10-05)
    and oreality is its consequence, but no public definition exists. Its
    relation to the Hypergeometry field is also open. Is oreality around
    hypergeometric reality or within it?

11. Is the reading of "inherits upward and supports from underneath" the intended one: inherits-from pointing up, supports given by the lower kind to the higher? Which kind is the source of each?
12. The base-reality atemporal cell and areality are now stated (2026-10-06). What is the temporal preality cell, and what are the counterparts of hypergeometric reality and oreality, if any?
13. Is the owner's mapping to reality classes classification only, or is there an order between kinds? What is the order, and is it on kinds or on realities?
14. Is the anchored enclosure "the sempiternality" and its interior "sempiternity", or is that a different use of the words?
15. Does "universempiternality" name the property of a universempiternity, and is the temporal sense of universempiternity unbounded?
16. Is the band reading (BAND-1, section "Bands") kept as a licence, or retracted?

HR-001 to HR-010 are Q1 to Q10 in [TECHNICAL_DEBT.md](TECHNICAL_DEBT.md); Q11 to Q15 are tracked as HR-013 to HR-018, Q16 as HR-025, and each row names its question.
