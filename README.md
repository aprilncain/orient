# ORIENT: Tracing Sociotechnical Modelling Decisions in the Space of High-Risk AI

<i>April Cain. MSc dissertation, Data and Artificial Intelligence Ethics, University of Edinburgh (2026).</i>

📄 **[Download the A2 visualisation (PDF)](ORIENT_Visualisation_A2.pdf)**

![ORIENT star map](orient_map.png)

## What ORIENT is

ORIENT is a visual framework created to support technical teams in examining the rationale behind decisions made when building high-risk AI systems. Inspired by cartographic representations of stars, planets and comets, it challenges the conventional scientific ideals of 'value-neutral objectivity' and 'instrumental rationality', by centering the relationship between social position, power and knowledge production.

## Why it exists

With the enactment of the EU AI Act in 2024, many sociotechnical systems, including essential services, education, employment, law enforcement, migration, and the administration of democratic processes, have been categorised as high-risk. Providers must document "the formulation of assumptions... with respect to the information that the data are supposed to measure and represent" (Article 10(2)(d)), yet the Act does not provide practitioners with implementable frameworks for meeting these conditions. Given the lack of ethics training within computer and data science curricula, it can be difficult for engineers to engage with the epistemological, political or metacognitive side of their work.

ORIENT was designed as a hands-on, participatory exercise to help technical teams meet these requirements: a boundary object, sufficiently structured to coordinate discussion, but sufficiently flexible to accommodate different disciplinary perspectives, interpretations and forms of knowledge.

## The four axes

ORIENT is structured around a four-axis taxonomy of power:

| | Axis | What it maps | Source |
|---|---|---|---|
| I | **Institutional Power** | The institutional body asking for the algorithm, and the process it seeks help with | EU AI Act, Annex III |
| II | **Algorithmic Function** | What the algorithm is functioning as, by underlying operation type | EU AI Act, Annex III; computer science literature |
| III | **Identity Markers** | The dimensions along which people can be marginalised | GDPR special category data; Equality Act protected characteristics; community-authored terminology |
| IV | **Data Provenance** | The type of data a function draws on, and whether it may correlate with a protected characteristic | Developed through the design process |

The structure resonates with Patricia Hill Collins' matrix of domination (2000). ORIENT's axes were derived independently from the AI pipeline and the AI Act, and the connection was identified afterwards, lending the taxonomy additional grounding in critical race and feminist scholarship.

## How to use it

Print ORIENT at A3 or A2 (A1 for larger teams or more complex systems), and use it as soon as a brief is received, upstream of any design decisions.

1. **Locate your system.** Who are we working for? What are we calculating? Is this a high-risk system? What problem are we solving? What domain are we operating in?
2. **Trace connections across all four quadrants by hand.** What model should we use? What is the algorithm functioning as? What are we trying to measure or classify? What data will we use? Who will be affected by these outputs?
3. **Check every Latent Risk marker.** Direct identifiers, proxy identifiers and aggregate data are marked with a cluster of stars, because their connection to an identity marker is not immediately visible and must be actively traced.
4. **For each connection, ask:** is this an assumption, or do we have evidence to support this assertion?

Repeat the exercise when refining decisions, checking assumptions, and ensuring the system is designed in accordance with the law.

## Visual encoding

Institutions, algorithmic functions and identity dimensions are treated as fixed stars: points that exist independently of any one system, but which only form a legible shape once a line is drawn between them, by the practitioner's own design choices. Every path a team draws is an *asterism*, unique to their system and their reasoning. Position on the map carries no meaning.

| Marker | Meaning |
|---|---|
| Star | Top-level category |
| Small dot | Sub-category |
| Cluster of stars | Latent Risk: surface neutrality conceals a heightened likelihood of correlating with a protected identity marker |

The monochrome palette and restrained layout are deliberate, sitting closer to a technical instrument than a piece of art, after the visual precedent of W.E.B. Du Bois's data portraits (1900).

## Evaluation

ORIENT was trialled in a facilitated session with three technical employees (two AI engineers and a software engineer) at a health technology company, using a live project. Tracing from the Latent Risk clusters surfaced several data fields that could function as unintentional proxies for protected characteristics, and participants converged, unprompted, on a 'question-first' approach to data collection. Their feedback led to two design changes: removing the grid overlay, which was read as a coordinate system, and adding an explicit legend.

## What building it revealed

- **Algorithmic function and disciplinary power.** Stripped of institutional language, the bare vocabulary of high-risk functions (identification, categorisation, profiling, detection, control) began to resemble an apparatus of observation, correction and control, in correspondence with Foucault's account of disciplinary power.
- **The impossibility of neutral classification.** Position, proximity, order and grouping all communicate relationships, even where none is intended. ORIENT asks practitioners to interrogate classification while being a classification system itself.
- **From epistemology to hermeneutics.** Participants read meaning into the map's grid even after being told it carried none. Following Gadamer, interdisciplinary disagreement may arise not only from differences in what people know, but from how disciplinary training structures what they are able to see.

## Next

The current form of ORIENT is a printed diagram completed by hand. A natural next step is an interactive digital version, in which teams' traced asterisms could be recorded, compared across sessions, and analysed in aggregate, alongside the physical form, which keeps the exercise slow, collaborative and accessible to non-technical participants.
