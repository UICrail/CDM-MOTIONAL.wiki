... A few preliminary thoughts ...

# Formal checking
## Consistency, coherence

Ontologies must be checked for consistency and coherence, i.e. absence of logical contradictions and possibility to create non-empty instances of what is being modelled. This is usually done with a reasoner. HermiT and Pellet (built into Protégé 5.x) are commonly used for such checks.

## OWL2 profile checking

Ontologies are usually developped using OWL2 profiles (subsets and precautions for use). OWL2 Full is most expressive, but not decidable.
OWL2 DL is often used as it is decidable, but with exponential complexity. OWL RL, a subset of OWL2 DL, is obviously decidable but guarantees polynomial complexity.

Checking conformance with a particular profile can be done with the [OWL API](https://owlcs.github.io/owlapi/). Other tools (OWL2 DL reasoners such as HermiT and Pellet; EDDY software...) do not completely satisfy.

## OOPS!
<... introduce OOPS! >

OOPS! delivers a diagnosis with several levels of warning, called "pitfalls". Pitfalls are classified as "important", "minor"...

While all identified pitfalls are worth considering, whether they should be corrected for "certifying" an ontology is an open question. Two concrete examples:
* missing annotations, though ranked "minor", is actually severe in an environment where ontologies are shared to a broad community and their shared understanding may be safety-relevant.
* missing domain or range in properties, though ranked "important", is not relevant when the concerned properties only introduce semantic distinctions but share exactly the same domain and range defined in their common super-property.

## ROBOT

ROBOT is ["a tool for working with Open Biomedical Ontologies (OBO)"](https://robot.obolibrary.org/). Some of its capabilities are relevant here.

ROBOT was especially designed to use multiple ontologies, or ontology extracts, and combine them into an "application ontology": this is close to CDM use cases.

# Semantic checking

An English sentence can be correct but meaningless. A famous example is ["Colorless green ideas sleep furiously."](https://en.wikipedia.org/wiki/Colorless_green_ideas_sleep_furiously).

No _reasoner_ can detect nonsense. AI tools might detect nonsense: for instance, ChatGPT 4o correctly diagnoses the above example as grammatically correct but meaningless. Closer to our domain, ChatGPT4o recognizes "A signal has a group of default aspects" as _probably meaningful, depending on the context (rail, electronics, software)_, which demonstrates some finesse. It seems possible to use ontology translations in plain English (e.g. using Fluent Editor (available in the Microsoft Store; free; by Cognitum) and feed it to AI.

Awaiting setup and certification of such testing tools (and even after that), we rely on expert opinion.

# Any opinion, ChatGPT 4o ?
<img width="713" alt="image" src="https://github.com/user-attachments/assets/9dc08602-725b-4d9b-9749-43497f6f848e" />

Interestingly, some toolsets (such as ROBOT) were not detected.

