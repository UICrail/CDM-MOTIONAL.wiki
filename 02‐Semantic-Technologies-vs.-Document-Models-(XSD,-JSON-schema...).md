# Problem statement
Document models result in data being delivered in files, often of type *.xml or *.json. Each file can be seen as a document, the IT version of a book or a ledger.

These files follow a document model (XML Schema definition, or JSON Schema) that foresees that atomic data are contained in (nested) containers. These containers can be construed as books, chapters, sections, paragraphs, etc., mimicking paper books, folders, or similar familiar ways of setting up documentation. The top-down perspective is dominating, although there are definitely crosslinks: for instance, between the main book part and its various indexes and reference tables. Main drawbacks are:
* it is difficult to make sense of a particular piece of information without considering ___the whole___ document;
* it is difficult to refer to other documents, as information elements have no global identifier.

Admittedly, books and magazines have ISBNs and ISSNs, making formal cross-references possible at book level, but no lower. This is however the first step that ultimately led to semantic technologies (RDF, OWL, SHACL, and the Semantic Web).

Semantic technologies emphasize traceability: each atomic piece of information can be linked with the context that would provide its full meaning, so the perspective is reversed. The onus is on the user to navigate these links, as required by her or his use case, to get sufficient information about the context. To facilitate this task, the structure of the graphs they have to navigate (A-box or assertions-box) is made publicly available (T-box or terminology-box).

For instance, a book of quotations may have a chapter called "quotations from the Great Helmsman", containing a list of quotations. It may also have a separate chapter called "index of authors", with an entry ("the Great Helmsman") linked with said quotations chapter. Different books of quotations exist that are however hard to link - there is no simple answer to "what is a complete list of quotations by person X ?". Multiple queries against multiple books would need to be launched and summarized.

Semantic technologies would consider publishing two or more ontologies instead of a book:
* one (or more) ontology of authors (with "the Great Helmsman" included in at least one of these), and
* one or more ontology of quotations.
Each quotation would be traceable to its author via an explicit link (an RDF property, such as "hasAuthor").

To compile all quotations by "the Great Helmsman", a preliminary step is needed, namely to align all authors ontologies, declaring for instance that "the Great Helmsman" and "President Mao Zedong" are the _same_ author. This preliminary step would also be needed when compiling quotations from books, so what's the difference? The difference is, in the case of semantic web technologies, we can formally express, once and for all, that the two names refer to the same person. Other data crawlers (human as well as machines) will be able to draw consequences.

# Technical consequences
## Addressability
The most fundamental feature of semantic technologies is that everything can be designated by a URI (in the shape of 'http://example.org/fleet#some_locomotive'). This ensures addressability from anywhere.

Setting up URI schemes to avoid naming collisions is a necessary precaution. Conversely, if (mainly for historic reasons) the same thing is represented by two or more URIs, the RDF/OWL formalism allows to state this.

Entities that do not need to be directly addressable can be encoded as blank nodes, not consuming any URI. Example: the coordinates of a point location only make sense if that point was defined beforehand (e.g. as "the location of balise 714"). To retrieve the coordinates, knowing the balise is essential. The coordinates have no personality on their own that would deserve URIs to make them accessible.

## Containment relationships
In JSON or XML, the typical construct is "some container contains another container etc. that contains a list of elements". No container(s), no element.

In RDF, the corresponding construct is inverted: "some element (or container) is included in a container". The element is directly accessible but, if the reference to the container is missing, some information might be missing. The user must decide whether this information is necessary for his particular usage and draw consequences: incomplete information may be usable, or not.

Formally, SHACL shapes can ensure completeness for particular use cases a priori, which allows to rationalize workflows. Multiple SHACL shapes can be defined on top of a __single__ set of data, matching multiple use cases: this makes the creation of multiple documents (or databases) unnecessary.

Creating data subsets remains possible, but only if needed, e.g. for storage space issues. But creating ad hoc subsets results in duplicates and raises sync issues, while semantic technologies would consider the WorldWideWeb as a single dataspace (with _virtually_ unlimited capacity) without duplicates, ideally (___no waste___ of resources).

Example: in the CCS/TMS model, track edge geometries are in containers. The container bears information such as a version timestamp that is applicable to each contained element. In the CDM, the version time stamp may then be referred to by each geometry element, via a property "trackEdgeGeometryContainerTimeStamp", a sub-property of "hasTimeStamp". This is, by the way, an example of a sub-property being defined to introduce a narrower meaning: nearly anything can have a timestamp, and the timestamp has no intrinsic meaning except that it refers to a date and time...

# Non-technical consequences

Of course the "narrower meaning" needs to be documented, preferably by copying the definition found in the original model. Identifiers tend to be long, but that's to avoid confusion or name collisions, rather than making them self-explanatory.

No matter how sophisticated, models (or ontologies) should be thoroughly documented, preferably on the Web and not behind a paywall. Good examples can be found in EULYNX DataPrep, IFC 4.3, TRANSMODEL, ... and **this is precisely a major reason why these models were chosen** to become part of the CDM as a "federated model".