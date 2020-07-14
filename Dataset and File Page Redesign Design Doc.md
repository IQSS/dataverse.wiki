This document serves as an outline to capture requirements and establish goals at the start of a project that has UI and/or is complex.

It is a working doc for inputs, and for reference throughout the project. At the beginning it serves as a questionnaire for a stakeholder kickoff, and then as a design brief for the team, outlining goals. This content will live in the Dataverse Project Wiki (<https://github.com/IQSS/dataverse/wiki>).

# DISCOVERY

## Problem Statement

The current dataset and file pages are not scalable to support near term future workflows for TRSAs, Differentially Private Data, and Sensitive Data. Additionally, the dataset and file pages should be revisited to provide a better user experience, as the current pages are a result of years of adding new buttons and bolting on functionality. This refresh is to both set us up for future success through easier scaling, and to address some accumulated cruft of design decisions over the past several years.

## Primary Objective

Finish the outstanding items for the dataset redesign in 3 months.

## Key Results

- Support of Records in TRSAs on File Page and Dataset Page
- Support of Differentially Private Records on File Page and Dataset Page
- Support of Previews higher up on the File Page

## Considerations

We've done a good job delivering the dataset and file redesign incrementally, but it's time to finish. This represents an opportunity to implement a much better user experience and put the Dataset and File pages on much better footing for years to come.

### Why now

We have several workflows (TRSA, Sensitive Data) that rely on this, so we need to finish this up before moving on those projects. Also, there's a lot of momentum behind previewers and it'll be good to get those higher on the page to encourage further development.

### Context & Current Situation

The [Mockups](https://www.sketch.com/s/6734aea3-8d97-47ef-896e-1d834ee2a3c4/a/4KZgLZ) give a good idea of what's desired. There needs to be some discussion around the remaining individual items:

- [Preview Button and Display](https://github.com/IQSS/dataverse/issues/6919)
- [Kebabing](https://github.com/IQSS/dataverse/issues/6605)
- [Filter/Search/Facet Reorg](https://github.com/IQSS/dataverse/issues/6065),(https://github.com/IQSS/dataverse/issues/4122)

### Implications

*List constraints/issues/blockers. Include our internal goals/constraints, and special considerations. These may not be known until later in the design process.*

**Possible implications checklist (if and how changes might impact other aspects of the application):**

- *Search?*
- *Metrics/reporting?*
- *Security?*
- *Harvesting?*
- *Storage*
- *APIs*

## Key Stakeholders

*People in the Dataverse Community who care about this work, and why they care.*

## Key Users

*One, two, or more user types we are designing this particular functionality for. This is intended to capture user types by role, (curator, etc) and MAY include specific people if relevant/applicable/known. End users and other users should be included (researchers, curators, system administrators, stakeholders, for example).*

## Key Scenarios

*There are current state scenarios, informed by user research, and future state scenarios. Some projects start with future state scenarios that are created to address business goals (basic, MVP-level format: When [situation] I want to [motivation/action] so that [result expected]), and discovery needs to work backwards from them to validate/adjust and elaborate for actual users, to see how business goals fit user expectations.*

*Current state scenarios are based on what we know/have learned from user research. Typically, 3-5 short stories of what users want to do, in the context of the design project. These are current state situations that can be developed from task analysis, interviews, or other user research. Scenarios must include actual or archetypical user context. They are based on real situations that we know about directly from research.*

## Technical Considerations

*What changes will we need to make or otherwise keep in mind as we design and implement this?*

## Dependencies

*If there are other issues that need to be completed to support this, list them here. Some of these may be able to be implemented independently.*

## Supporting information

*List of related issues, related docs, brief research, links to research docs.*

# Design and Implementation Plan

## Design: UX Concept and Flow

## Design: Content and UI Details

## Implementation and QA
