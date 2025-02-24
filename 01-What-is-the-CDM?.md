# What is the CDM?

## ... a name

CDM stands for Conceptual Data Model, in the sense of Europe's Rail MOTIONAL project.

All initials should be taken with a pinch of salt: [[link to dedicated page]].

## ... a project

The CDM is work in progress under MOTIONAL WP30, with delivery expected M40.

As per Grant Agreement, the CDM is expected to serve use cases from FP1 (MOTIONAL) and all other FPs, as well as System Pillar use cases. These use cases are collected under MOTIONAL WP 26.

## ... and a product

Imagine there were a "download CDM" button on your user interface. Expect to get, as an outcome of MOTIONAL:
* a set of model files (hereafter called CDM participants), and links between models; 
* a reminder of licensing conditions for each of the participants;
* a set of sample data files illustrating how the participants work together;
* a set of sample constraint files tailoring the model to a particular application (a set of use cases).

Above all, CDM will come with a governance scheme that is necessary for a federated model to further develop and expand.

# CDM history

CDM has come a long way; milestones were the Shift2Rail projects In2Rail (ca. 2018) and LinX4Rail (ca. 2023).

The In2Rail CDM ws a specification rather than a model, and suggested using railML as a basis.

LinX4Rail was the first project adopting a federated architecture; most models used UML as a modeling language, others using JSON schema or RDF/OWL. Ontologies were extracted from these models and allowed, for the first time, to represent the models in a uniform way and to establish semantic links between models (see Ontorail.org).

# CDM characteristics

## Federation

The CDM is a federation of open, free-license models suitable for railway business purposes. A first selection of models was performed under the Shift2Rail project.

When no suitable models are available, MOTIONAL develops small additional models to be integrated in the federation.

Besides, existing models in the federation generally require "linking models" or "adapters" to be used jointly. These adapters are also part of the CDM, to be developed in MOTIONAL.

## Scope

The CDM aims at potentially covering all business capability levels, from components and subsystems through infrastructure, network operations and maintenance, commercial operations, etc. Current focus is on subsystems and networks. Operations is considered by integrating the main concepts defined in TAF, TAP, and OPE TSIs.

Railway domains already covered are railway infrastructure and signalling (latter quite throroughly). The linking with IFC provides BIM integration. Partial coverage of 

## Depth

The CDM makes extensive use of ontologies that are fundamental to engineering, such as:
* W3C Time
* QUDT, UCUM for quantities and units
* W3C SOSA/SSN for observation, sampling, and actuation
* OGC GeoSPARQL for geographic data
* ...

## Technology

### Components

CDM is based on proven technologies that are suitable for information definition and sharing in an open world:
* RDF, RDF/OWL for expressing models and data;
* SHACL for expressing constraints independently of models, as constraints are often product-, project-, or application-specific;
* Various equivalent serialisation formats, either text or (compressed) binary, such as RDF-Turtle, [HDT](https://www.rdfhdt.org/what-is-hdt/), etc.

### Modular design

Using a coordinated set of "small" vocabularies (called ontologies) describing concepts and their relationships, instead of one monolithic model (UML-style) will help addressing a variety of use cases without bloat: users can freely select the vocabularies relevant to their use cases without ever losing consistency of the model. Information (data and their semantics) can be exchanged precisely in a given context without carrying unnecessary information.

[[to technology page, supporting the case for semantic web]]

# CDM is explicitly rooted in industry standards

Time will tell if CDM can establish itself as an industry standard. Rather than postulating that the outcome of MOTIONAL CDM should be pushed through standardization bodies in order to become the nth data model standard, our attitude is as follows:
* CDM federates a set of domain models, some of which are already standards (IFC:...; TRANSMODEL:...).
* CDM re-uses open standard models whenever available and suitable (see above under "depth"), without alterations.
* CDM "new" models are built using industry standards whenever suitable, e.g. EN15380 (rolling stock description), ISO19148 (linear referencing)...
* Last but not least, **all standard usage or re-use is made explicit in the model itself**, hence facilitating model documentation, maintenance, and governance.

# CDM components

The first attempt to federating models for the purpose of railway engineering occurred under the Shift2Rail LinX4Rail. Members are all open models that can be used free of charge, under various licensing conditions (such as EUPL 1.2). Members models keep their autonomy. These were:
* EULYNX DP 1.2, for signalling (class A and class B systems)
* ERA Vocabulary (now ERA Ontology, current version 3.1.0 being reviewed)
* IFC, IFC Rail (EN17632) for BIM aspects
* RSM (RailSystemModel, by UIC), as the "skeleton and glue" for all other models
* TRANSMODEL (EN12896), for passenger operations

The list may be extended, according to the encountered use cases. This is where the RDF/OWL formalism is invaluable.

# CDM usage

## a source model for platform-specific models
Ontologies and sets of ontologies (such as the CDM) are often used as a semantic reference for human designers. A better, but less widespread usage is to use ontologies as sources for automated model generation and transformation into platform-specific models, if such models are needed.

## an intermediate model for data exchange
As demonstrated in the CHIMERA project, ontologies can be used to translate data from one legacy format to another legacy format. Legacy formats need not be replaced if and when there is no obvious benefit of doing so, or if IT resource scarcity would hinder the change. The CDM can therefore be embraced progressively; there is no need to rewrite existing software at once.

## a model for data exchange
Data resting on concepts expressed in the CDM can be serialized using any of the standard formats: RDF/XML, RDF Turtle, HDT (binary, compressed), etc.

# CDM status
As of today (9 July 2024):
* Fundamental CDM parts (topology, localisation, geometry, referencing systems), inherited from LinX4Rail, have been reviewed and found broadly adequate. Minor improvement points have been listed.
* In line with EU policies, adoption of semantic technologies is on the way. RSM is being entirely rewritten, switching from UML to RDF/OWL.
* The rolling stock domain is under scrutiny, in response to multiple use cases from FP5. The rolling stock model structure is already in place (with typology, topology, geometry, components, and requirements being described independently from each other) and some ontologies are already available.
* The operations part of the CDM (a package in RSM) was derived from TAF, TAP, and OPE TSIs in the course of the LinX4Rail works, and has been shared with the European Railway Agency for their perusal.
* Fundamental engineering notions (quantities, units, metrology...) were examined, and corresponding vocabularies are either imported (when publicly available) or created.
* External ontologies such as GeoSPARQL (for geographic data) and SOSA/SSN (for measures) have been linked with CDM/RSM by means of lightweight adapters. Adapters are small "ontologies linking ontologies" using the same formalism (RDF/OWL).
* Experimental use of IFC data, both in STEP format and in RDF format, has started.
* Deliverables D30.1 and D30.2, both expected to be delivered on MOTIONAL month 40, are under development (mainly as GitHub repositories). They will be submitted by the end of July 2024 as a "50% milestone", as requested by the Project Management Office.

# CDM Verification and validation
See [[04 Verification and validation]]

# CDM Governance
See [[05 CDM Governance]]

