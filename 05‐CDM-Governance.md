# Introduction

The Conceptual Data Model (CDM) design approach is based on a federation of models in order to leverage existing work, limit data silos and facilitate in general interoperability. Within that federation, models may have roles of different nature and levels of implication. The present document outlines the principles of governance within the Conceptual Data Model (CDM) and Standard Operation Procedures (SOPs) to manage the evolution of the CDM, at the level of expressiveness of the CDM model as a whole (such as request for extensions) or at the level of evolution within the federation (i.e. adding or removing model(s) within the federation).

The Conceptual Data Model (CDM) is intended for use in a various set of circumstances; in particular, there is no intention to preclude its use in a commercial setting or in a private setting with proprietary extensions. Likewise, the terms of use of the CDM shall not foresee at the level of the model itself any requirement for certification of an implementation leveraging CDM elements.

# Status

This document shall be considered a **Draft**.

# Federation of models: types of models
 
Within the CDM, two types of models coexist:
* Participating model: a model actively developped to support the needs of the Conceptual Data Model (which does not necessarily imply the model is solely used or developped for CDM purposes)
* Referred model: a model that is used within the CDM to express concepts serving the expressiveness of the model but that is purely referred to (in particular, it is not expected that development of the CDM would entail direct communication with the model owner)

# CDM Governance: Standard Operation Procedures (SOPs)

## Model Contribution SOP

* **Purpose**: Establish guidelines for entities contributing models to the federation.
* **Scope**: Applies to any entity contributing a model to the federation, either directly or via intermediaries.
* **Procedures**:
    * **Onboarding**: Define criteria and procedures for onboarding models, including format, accuracy, and update frequency requirements.
    * **Model Integration Standards**: Set requirements for interoperability (e.g., data schemas, APIs) to ensure seamless model integration.
    * **Model Validation and Verification**: Outline standards for validating contributed models against operational requirements to maintain federation quality.
    * **Opt-Out Process**: Specify how entities can opt-out of contributing models, including procedures for model withdrawal, data cleanup, and impact assessment.

### Model Onboarding

* **Semantics**: The CDM embraces a semantic approach, models available in the form of ontology shall be preferred.
* **Open Licence**: The CDM promotes unhindered usage of the model and a cornerstone of this strategy is the usage of Open Licences (see [OSI-approved licences](https://opensource.org/licenses)). Particular attention shall be given to possibility to produce derivatives and to allow unhindered commercial usage as, otherwise, such restrictions woould hinder respectively extensions required by CDM or commercial usage of the CDM.
* **Long term**: Usage of the CDM is expected to take place over a long period of time. Models considered for federation into the CDM shall be associated with long term organizations (even though the requirement for an open licence somehow mitigates the possible impact of the lifecycle of source organizations).

### Model Integration Standards

* **Semantics**: The CDM embraces a semantic approach, candidates for participation to the federation shall have an emphasis on strong semantics.
* **Documentation**: Candidates for participation to the federation shall exhibit efforts towards thoroughly documenting the models. This may take multiple forms: documentation of the model concepts, sample datasets, sample supporting code, ...
* **Standards / model reuse**: Candidates for participation to the federation shall favour documented reuse of other standards as compared to reproduction / copy of other standards or models.

### Opt-Out Process

* **Heads-Up**: Although participation to the CDM as a _Participating Model_ is voluntary, candidates for participation to the federation shall provide advance notice as early as possible if considering to opt-out from the federation.
* **Change of licence**: A _Participating Model_ switching away from an _Open Licence_ would de facto signal it is opting out of the federation. The mandatory usage of an _Open Licence_ when joining the federation shall mitigate the impact of such change: this would in particular protect usage _till-date_ of the CDM but would need to be assessed for CDM evolutions.

## Model Update and Maintenance SOP

* **Purpose**: Ensure that models within the federation remain current and consistent with real-world conditions.
* **Scope**: Applies to entities responsible for maintaining and updating their models.
* **Procedures**:
    * **Scheduled Updates**: Define update intervals for each model to ensure information relevance (e.g., quarterly, bi-annually).
    * **Ad-hoc updates**: Provide a protocol for unscheduled updates.
    * **Version Control**: Implement version control procedures to track changes, validate updates, and avoid conflicts among models.

### Scheduled Updates

### Ad-hoc updates

### Version Control

## Dispute Resolution SOP

* **Purpose**: Resolve disputes among federated entities regarding model contribution, data usage, or model accuracy.
* **Scope**: Applies to any conflicts or discrepancies that arise within the federation.
* **Procedures**:
    * **Dispute Logging and Reporting**: Define a protocol for logging disputes, including the details of the issue, involved entities, and supporting data.
    * **Mediation Process**: Outline a step-by-step process for mediating dispute.
    * **Escalation Framework**: Include escalation paths if issues cannot be resolved at lower levels, specifying timelines for each stage of the dispute.

### Dispute Logging and Reporting

### Mediation Process

### Escalation Framework

## Model Lifecycle and Decommissioning SOP

* **Purpose**: Govern the end-of-life procedures for models that are outdated, redundant, or no longer accurate.
* **Scope**: Applies to all models scheduled for removal or replacement within the federation.
* **Procedures**:
    * **Decommissioning Criteria**: Define criteria for decommissioning a model (e.g., accuracy thresholds, redundancy).
    * **Notification and Impact Assessment**: Require entities to provide advance or monitor notice of decommissioning plans, along with an assessment of the impact on federation operations.
    * **Model Preservation or Archiving**: Outline procedures for archiving models.

### Decommissioning Criteria

### Notification and Impact Assessment

### Model Preservation or Archiving
