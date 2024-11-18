# Introduction

The Conceptual Data Model (CDM) design approach is based on a federation of models in order to leverage existing work, limit data silos and facilitate in general interoperability. Within that federation, models may have roles of different nature and levels of implication. The present document outlines the principles of governance within the Conceptual Data Model (CDM) and Standard Operation Procedures (SOPs) to manage the evolution of the CDM, at the level of expressiveness of the CDM model as a whole (such as request for extensions) or at the level of evolution within the federation (i.e. adding or removing model(s) within the federation).

# Status

This document shall be considered a Draft.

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

## Model Update and Maintenance SOP

* **Purpose**: Ensure that models within the federation remain current and consistent with real-world conditions.
* **Scope**: Applies to entities responsible for maintaining and updating their models.
* **Procedures**:
    * **Scheduled Updates**: Define update intervals for each model to ensure information relevance (e.g., quarterly, bi-annually).
    * **Ad-hoc updates**: Provide a protocol for unscheduled updates.
    * **Version Control**: Implement version control procedures to track changes, validate updates, and avoid conflicts among models.

## Dispute Resolution SOP

* **Purpose**: Resolve disputes among federated entities regarding model contribution, data usage, or model accuracy.
* **Scope**: Applies to any conflicts or discrepancies that arise within the federation.
* **Procedures**:
    * **Dispute Logging and Reporting**: Define a protocol for logging disputes, including the details of the issue, involved entities, and supporting data.
    * **Mediation Process**: Outline a step-by-step process for mediating dispute.
    * **Escalation Framework**: Include escalation paths if issues cannot be resolved at lower levels, specifying timelines for each stage of the dispute.

## Model Lifecycle and Decommissioning SOP

* **Purpose**: Govern the end-of-life procedures for models that are outdated, redundant, or no longer accurate.
* **Scope**: Applies to all models scheduled for removal or replacement within the federation.
* **Procedures**:
    * **Decommissioning Criteria**: Define criteria for decommissioning a model (e.g., accuracy thresholds, redundancy).
    * **Notification and Impact Assessment**: Require entities to provide advance or monitor notice of decommissioning plans, along with an assessment of the impact on federation operations.
    * **Model Preservation or Archiving**: Outline procedures for archiving models.


