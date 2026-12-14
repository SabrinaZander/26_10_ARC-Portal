---
title: 'ARC-Portal-Hackathon report'
title_short: 'ARC-Portal'
tags:
  - ARCs
authors:
  - name: Sabrina Zander
    affiliation: 1
    orcid: 0009-0000-4569-6126
    role: Organization, Documentation, Writing – original draft
  - name: Dominik Brilhaus
    orcid: 0000-0000-0000-0000
    affiliation: 2
    role: Conceptualization, Writing – review & editing
  - name: Kevin Frey
    orcid: 0000-0002-8510-6810
    affiliation: 3
    role: Developer
  - name: Caroline Ott
    orcid: 0000-0003-1512-9504
    affiliation: 3
    role: Developer
  - name: Dennis Psaroudakis
    orcid: 0000-0002-7521-798X
    affiliation: 4
    role: Conceptualization, Software
  - name: Daniel Arend
    affiliation: 5
    orcid: 0000-0002-2455-5938
    role: Conceptualization, Writing – review & editing
  - name: Patrick König
    orcid: 0000-0002-8948-6793
    affiliation: 5        
    role: Developer, Writing – review & editing

affiliations:
  - name: MibiNet
    index: 1
  - name: CEPLAS
    index: 2
  - name: CSBiology
    index: 3
  - name: SNP2Prot
    index: 4
  - name: Leibniz Institute for Plant Genetics and Crop Plant Research (IPK) Gatersleben, Germany
    index: 5
    ror: 02skbsp27
date: 15 October 2026
cito-bibliography: paper.bib
event: ARC-Portal Hackathon
biohackathon_name: "ARC-Portal Hackathon"
biohackathon_url: ""
biohackathon_location: "Erkrath, Germany"
group: ""
# URL to project git repo --- should contain the actual paper.md:
git_url: https://github.com/SabrinaZander/26_10_ARC-Portal
# This is the short authors description that is used at the
# bottom of the generated paper (typically the first two authors):
authors_short: Zander \emph{et al.}
---

# Introduction

## 1.1 Background

Annotated Research Contexts (ARCs) are currently distributed across a central DataHUB (PLANTdataHUB, Freiburg) and several on-premise instances (HHU, UoC, RPTU, IPK and others). The existing access layer is a customised GitLab interface. For users that are not specifically trained to work with ARCs and the DataHUB (e.g. PIs, journal reviewers or external collaborators), it is complex and confusing: finding and managing ARCs and user groups requires GitLab knowledge, there is no search across instances, and the scientific metadata search inside an ARC (samples, processes, protocols, ontology terms) can not be implemented with GitLab alone.

## 1.2 Goals

The hackathon brought together developers, data stewards and infrastructure providers to design and prototype a unified, intuitive ARC Portal. Existing tools (ARCWebView, ARChigator, ARC Metadata Registry) should be integrated into one coherent platform offering:

* federated search across all DataHUBs,
* single sign-on via Keycloak,
* user-friendly visualisation of ARC content,
* a user-friendly experience with no prior knowledge of ARCs or GitLab required.

Expected outcomes defined in the application:

- a working prototype of the ARC Portal aggregating ARCs from all DataHUBs,
- a prioritised feature roadmap,
- documentation (user, admin and developer) including a sustainability and open-source maintenance concept,
- this hackathon report.

### 1.3 Preparation and format

Before the event, a schematic concept sketch illustrated the envisioned portal (Figure \ref{fig:concept}), and
the concept was split into five sub-projects (milestones in the [`ARC-Portal` repository](https://github.com/nfdi4plants/ARC-Portal/milestones)):

![Schematic concept sketch of the ARC Portal prepared before the hackathon, with the four portal sub-projects and the existing components they should build on. \label{fig:concept}](./figures/concept-sketch.png)


1. ARC Portal main page
2. ARC search plugin
3. ARC dashboard
4. ARC explorer view
5. Docs and roadmap

The event consisted of an introduction and group formation on day 1, five code sessions over the
three days, a documentation session per project and a final wrap-up and roadmap session.

During the project discussion on day 1, the participants consolidated the five planned
sub-projects into **three working groups**, based on the number of participants and their
expertise:

| Working group | Planned sub-projects covered | Results |
|---|---|---|
| **1. User stories** | requirements for all sub-projects; input for 5 (Docs and roadmap) | Section 2.1 |
| **2. Backend and API** | 2 (ARC search plugin), metadata search backend | Section 2.2 |
| **3. Portal UI** | 1 (Main page), 3 (ARC dashboard), 4 (ARC explorer view) | Section 2.3 |

Documentation and roadmap (sub-project 5) were not handled by a separate group but by each group
in the documentation session on day 3 and in the joint wrap-up.

The scope was also narrowed deliberately for the time available: the prototype targets the central PLANTdataHUB plus one additional DataHUB instead of all DataHUBs, and single sign-on via Keycloak was postponed (see Section 3).

# Results

The user stories group documented its results in the existing `ARC-Portal` repository. The
backend/API group and the UI group created three new repositories:

| Repository | Focus | Technology | State after the hackathon |
|---|---|---|---|
| [`arc-portal-backend`](https://github.com/nfdi4plants/arc-portal-backend ) | Architecture of the metadata ingestion and query backend | Documentation (architecture, roadmap) | Architecture and roadmap only; no code yet (intentionally) |
| [`arc-portal-api`](https://github.com/nfdi4plants/arc-portal-api) | Read-only REST API over ARC RO-Crate metadata in a triple store | Python 3.12, Litestar, Apache Jena Fuseki, MCP | Implemented and tested against an example ARC |
| [`arc-portal-ui`](https://github.com/nfdi4plants/arc-portal-ui) | Portal frontend: DataHUB dashboard, ARC dashboard, provenance explorer | React 19, TypeScript, Vite, Primer React, `@nfdi4plants/arctrl`, `@nfdi4plants/arc-web-view`, ELK | Working prototype, deployed via GitHub Pages


```mermaid
flowchart LR
    subgraph today["State after the hackathon"]
        UI["arc-portal-ui<br/>(browser)"] -->|GitLab REST API| GL["DataHUBs<br/>(GitLab)"]
        UI -->|"RO-Crate export<br/>(arc-ro-crate-metadata.json)"| GL
        API["arc-portal-api<br/>REST + SPARQL + MCP"] --> F[("Fuseki<br/>example ARC")]
    end
    subgraph planned["Planned (arc-portal-backend)"]
        EX["arc-export +<br/>update events"] --> BR["Broker"] --> BE["Backend<br/>ingestion worker"] --> F2[("Fuseki / TDB2<br/>all ARCs")]
    end
    UI -.->|not yet connected| API
    F -.-> F2
```


### 2.1 User stories



They cover three personas: 

  - external users (e.g. journal reviewers and collaborators): no ARC and DataHUB knowledge, no direct DataHUB interaction, no DataHUB account
  - group heads (e.g. PIs of research groups and consortium speakers): basic or no ARC and DataHUB knowledge, little DataHUB interaction, DataHUB account, limited time, no tool installation
  - ARC users, incl. data stewards: trained on ARC and DataHUB usage, DataHUB account

Although most user requirements can be assigned to several persona groups, this should help exemplify the needs and interaction with the platform. 


| US#  | Persona             | Story | Coverage after the hackathon |
|-----|---------------------|-------|-----------------------------|
US01 | As an external user | <li> I want to see one ARC in a nicely presented (README with clickable links, process graphs, easy file browsing/download). </li> <li> I want to follow a one-click link (e.g. in a publication) to reach an interactive ARC view </li> | **Prototype (UI):** ARC dashboard with investigation dashlets, embeddedARC Web View and provenance explorer. Note from the discussion: most of US2 belongs into the ARCWebView itself, so it can be reused e.g. in Invenio/ARChive. **EDIT:** ARCWebView was updated with a graph view and possible synchronisation between graph- and file view. | 
US02 | As an external user | I want to click-download all dataset, protocol files and metadata related to a selected set of samples. | **Not covered.** API `files` and lineage-aware sample queries are a possible basis. |
US04 | US03 | As a group head     | <li> I want to see who in the consortium (CEPLAS, MibiNet, ...) created ARCs for their project. </li><li> I want to find all ARCs of my group (all visibilities, all DataHUB instances, by group membership). | <li> **Partial (UI):** organisation browser with "Your organisations", "Your repos" filter after login; two DataHUBs supported. </li> <li> **Not covered.** API has `persons`/`organizations` endpoints that could support it. Discussion: possibly a plugin for supervisors; search by user name vs. creator still open. (https://github.com/nfdi4plants/arc-portal-ui/issues/40) </li> |
US04 | As a group head     | I want a list of all ARCs that person XY contributed to (by DataHUB member name or ISA contact). | **Partial (API):** `GET /arcs?person=<name or ORCID>` filters by ISA contacts. Not in the UI yet. (https://github.com/nfdi4plants/arc-portal-ui/issues/41) |
US05 | As a group head     | I want a list of all ARCs that are published om ARChive with a DOI. | **Not covered.** API exposes `publications`; a DOI filter and ARChive link are missing. |
US06 | As an ARC user      | <li> I want to see all ARCs related to my research topic of interest. </li><li> I want to search ARCs by metadata such as organism or method, and see *where* in the ARC the match was found. </li> | **Partial:** API offers full-text search, facets and ISA-aware filters (organism, measurement technique, factor, characteristic, parameter). UI search is still limited to GitLab project name, path and description. |
US07 | As an ARC user      | I want to host ARCs on different DataHUB instances and overlook all of them in one place (one login, all instances). | **Partial (UI):** multi-DataHUB, multi-account support; one login per DataHUB (token), not yet SSO. |
US08 | As an ARC user      | I want to get a graphical (clickable) overview of how items in the ARC are connected. | **Prototype (UI):** provenance explorer (ELK graph, breadcrumbs, expandable nodes, zoom). |
US09 | As an ARC user      | I want to trace back the origin of selected datasets. | **Partial:** provenance explorer (UI); lineage-aware filters (API); "paths from input samples to results" is a core use case of the backend design. |
US10 | As an ARC user      | <li> Visually follow the development of my ARC over commits (growing tables, process graph, validation results). </li><li> I want to recognized what (metadata) changed between one commit and another. </li>| **Not covered.** Historical graph browsing is explicitly deferred in the backend



### 2.2 Backend, database and API

#### 2.2.1 `arc-portal-backend`: architecture

https://github.com/nfdi4plants/arc-portal-backend 

The backend group produced an architecture and roadmap for a **metadata-centric** portal backend
that searches the scientific metadata *inside* ARCs (going beyond repository metadata in the
DataHUB). By design decision, no code was written yet; the documentation explicitly states that
it does not authorise implementation.

**Product focus:** scientific metadata search and ARC exploration, for example:

| Capability | Example question |
|---|---|
| Search scientific metadata | Which samples have a watering-exposure value of "12 days drought"? |
| Combine conditions | Which metabolite extraction processes use ribitol as the internal standard? |
| Explore provenance | Which sample went through which process and protocol, and what did it produce? |
| Compare ARCs | Which ARCs use the same annotated protocol or ontology term? |
| Show statistics | How many samples are recorded for each treatment? |
| Inspect metadata coverage | Which processes have no recorded protocol? |

Users work with filters, tables and relationship views; the backend translates them into SPARQL.
Embeddings, historical graph browsing and a separate analytics service are deferred until a
concrete need is demonstrated.

**Initial architecture (deliberately small):**

- Existing `arc-export` produces RO-Crate snapshots per ARC commit and announces *metadata update
  events*.
- Snapshots are retained in existing durable storage (for replay and recovery).
- One durable broker buffers update events (reuse an existing broker; otherwise NATS JetStream as
  provisional candidate, Kafka as alternative).
- **One backend application** with one sequential ingestion worker plus the query API.
- **Apache Jena Fuseki / TDB2** stores the current RDF, revisions and receipts.
- Everything is delivered via **Docker Compose** (local and cloud), with structured logs, basic
  metrics and database inspection from the start.

**Correctness principles:** stable ARC identity independent of repository URL, assertion
ownership per ARC, atomic commit of graph changes + source revision + receipt, safe handling of
duplicates, delayed events and crashes, authorisation for private sources. Atomic replacement of
an ARC's graphs is the baseline; source-local RDF diffs are a candidate if measurements justify
them. A shared terminology was defined (RO-Crate snapshot, metadata update event / ID, metadata
ingestion, ingestion lag; "publication" reserved for ARChive).

**Implementation roadmap** (discussion summary of 13 October 2026, `plans/implementation-roadmap.md`;
proposal, implementation not yet started). First useful milestone: *start Fuseki with Docker
Compose, import two real ARC RO-Crate ZIPs and run metadata queries against them.* The roadmap
defines five work packages, each with a smallest useful scope and completion evidence:

| Work package | Smallest useful scope | Completion evidence |
|---|---|---|
| **WP1 Fuseki Compose foundation** | Pinned Fuseki version, persistent TDB2 storage, health checks, query/update endpoints, browser inspection; local and cloud configuration documented. | Insert/query a small graph, restart, verify persistence; inspect graph and logs. |
| **WP2 Reusable RO-Crate ZIP importer** | Containerised CLI around a reusable ingestion function: exporter ZIP plus explicit ARC identity/revision in, atomic whole-ARC replacement of that ARC's metadata. | Import two ARCs; update A without changing B; repeated update is harmless; malformed input is rejected without damage; relative identifiers resolve correctly. |
| **WP3 DataHUB package notification** | After a successful export-package upload, send a small package-reference notification; develop against a mock receiver first. | Reference resolves to the expected ZIP; download with backend-owned credentials; retries reuse the update ID; failures visible and retryable. |
| **WP4 Query prototypes and fixtures** | Two pinned real ARC snapshots, explicit seed command (using WP2), small set of SPARQL queries with expected results. | Treatment filtering, sample/process/protocol traversal, shared ontology annotations across ARCs, a count or coverage query. |
| **WP5 Durable ingestion** | One persistent queue and one sequential worker calling the same importer; retries, duplicate handling, revision eligibility, inspectable failures. | Duplicate delivery, crash/restart, lost commit response, unavailable package or Fuseki, malformed input and delayed older updates are handled; old notifications never replace newer metadata. |

Key clarifications from the roadmap discussion:

- **Package references instead of re-uploading ZIPs:** each ARC's export ZIP is already stored in
  its GitLab package registry, with the Git commit hash as package version. The export job only
  notifies the backend *after* a successful upload (DataHUB instance, project, ref, commit,
  package coordinates, checksum, metadata update ID); the backend downloads the ZIP with its own
  read credentials. Retention, cleanup and duplicate-upload behaviour of the registry still need
  to be verified, since a commit-hash version does not guarantee identical bytes.
- **Named graphs and IRIs:** one named graph per ARC allows querying, replacing or removing one
  ARC independently. Relative RO-Crate identifiers (e.g. `#Sample1`) must be resolved against a
  stable, source-specific base IRI (proposed basis: DataHUB instance plus immutable project ID),
  not against a versioned package URL or a temporary directory. Shared absolute IRIs (ontology
  terms, ORCIDs) are kept, which enables cross-ARC comparisons.
- **Parallel work:** WP1 to WP5 can start in parallel using fixtures, mock receivers and stub
  importers, once a small shared contract is agreed (two pinned fixtures, one example
  notification, identity/base rules, importer inputs/outputs).
- **Recovery terminology:** retry, event replay, snapshot re-import and database rebuild are
  distinguished explicitly; none of them means re-running an experiment or creating a new export.
- **Deferred optimisations:** source-local RDF diffing, batching, skipping superseded snapshots
  and parallel workers are only added when measurements justify them.

#### 2.2.2 `arc-portal-api`: REST API on the triple store

https://github.com/nfdi4plants/arc-portal-api

The API group implemented a working **read-only REST API** (Python, Litestar) on top of a Fuseki
triple store containing ARC RO-Crate metadata.

- **ISA-aware endpoints** for ARCs, studies, assays, workflows, runs, samples, processes,
  protocols, files, persons, organisations and publications, per ARC and globally, with filters
  and pagination.
- **Lineage-aware filters:** a sample matches a factor/characteristic filter if it *or any
  ancestor* in the process chain carries the value (e.g. extracts inherit the organism of their
  source).
- **Discovery:** full-text search across entity types and filter facets for UIs.
- **Guarded SPARQL proxy:** only `SELECT`/`ASK`/`CONSTRUCT`/`DESCRIBE`, no updates or `SERVICE`,
  enforced limits, common prefixes predeclared, several result formats.
- **Agent / chatbot support:** an LLM-oriented SPARQL guide rendered for the current store, live
  vocabulary, tested natural-language-to-SPARQL examples and an **MCP server** (`/mcp`), so that
  e.g. Claude Code can query ARC metadata directly.
- OpenAPI 3.1 with interactive docs, Docker image, central `config.yaml`, pytest suite that runs
  offline against an in-memory rdflib snapshot in three graph layouts (default, named, two ARCs
  mixed), plus optional live tests.

**Current data basis:** one example ARC (`Facultative-CAM-in-Talinum`, from QuARC) loaded into the
default graph of a Fuseki test instance, with IRIs resolved against a local file path. The
recommended target layout is one named graph per ARC with a stable base IRI (e.g. the repository
URL).


### 2.3 Portal UI (`arc-portal-ui`)

https://github.com/nfdi4plants/arc-portal-ui

#### UI Development and Design Decisions

Development of the user interface (UI) began in parallel with work on the user stories, backend, and database. Consequently, the results of these workstreams were not yet available when UI development started. To account for these uncertainties and enable progress during the hackathon, the UI team adopted a flexible, prototype-oriented approach based on three core design principles:

1. **Minimize dependencies on unfinished infrastructure.** Since the planned backend APIs and database structures were not yet available, the UI prototype was designed to operate independently of them. Instead, the application interacted directly with the GitLab API, reusing existing authentication logic based on personal access tokens (PATs). As the prototype was implemented as a frontend-only application without a dedicated backend, PATs were stored in the browser. Users were explicitly informed about the associated security risks and the lack of production-level security guarantees. This approach was considered acceptable for the scope of the hackathon prototype but was not intended for production use.

2. **Make informed assumptions about user requirements.** Without finalized user stories, the UI team focused on anticipated use cases and functionality that could reasonably be expected to remain relevant. This allowed initial UI development to proceed independently while leaving room for adjustments as requirements became clearer.

3. **Prioritize reusability and integration with existing tools.** Technologies and dependencies were selected with the goal of reusing existing functionality and enabling future integration with tools such as ARCigator and ARCWebView. The main technologies included:
   - **React:** For implementing the component-based user interface.
   - **Primer Product UI:** For styling and reusable UI components.
   - **ARCtrl:** For parsing and processing RO-Crate JSON data and metadata.

These decisions allowed the UI team to make progress despite incomplete requirements and infrastructure. The resulting prototype provided a foundation for evaluating UI concepts and integrating outcomes from the other workstreams as they became available.

**ARC dashboard (entry page)** (Figure \ref{fig:datahub})

- Most-starred public ARCs, server-side search (project name, path, description) and an
  organisation (GitLab group) browser incl. subgroups, with paging, loading, empty, error and
  retry states.
- **Multi-DataHUB, multi-account:** PLANTdataHUB (official) and `gitlab.plantmicrobe.de` are
  configured; further instances can be added in configuration. (RPTU was removed due to CORS
  restrictions.)
- **Optional login** with a GitLab personal access token per DataHUB: shows private and internal
  ARCs, "Your organisations", filter presets ("your repos", "most starred"), star/unstar and a
  "Starred" filter. Tokens are sent only as `Authorization: Bearer` headers.
- Responsive ARC list, favourite groups, repository counts per DataHUB and group.

![DataHUB dashboard (entry page) without login: ARCs per DataHUB, organisation browser, repository filters and server-side search. \label{fig:datahub}](./figures/ui-01-datahub-dashboard.png)

**ARC dashboard (one ARC)** (Figures \ref{fig:graphview} and \ref{fig:webview})

- ARC data store on top of `@nfdi4plants/arctrl`: fetches
  `isa_arc_json/0.0.1/arc-ro-crate-metadata.json` from the DataHUB, parses it and exposes plain
  data to React components via selectors and hooks (investigation, studies/assays, people,
  annotations, provenance).
- Investigation header and dashlets (counts of studies, assays, runs, workflows, publications,
  people; pop-up dashlets), investigation context menu.
- Embedded **ARC Web View** (`@nfdi4plants/arc-web-view`); selecting an assay, study, run or
  workflow opens its folder in the Web View.
- **Provenance explorer:** provenance index built from the parsed ARC, ELK-based graph canvas
  with breadcrumbs, expandable nodes, zoom and accessibility support (addresses US8/US10).
- Several dashboard layouts (classic, scrolling, split, tabbed, stacked, circular, combined)
  explored in **Storybook** with the bundled Talinum ARC; the scrolling dashboard was chosen for
  the application.
- Loading screen ("ARC-Wizard").
- Tests with Vitest and React Testing Library (no live GitLab needed), lint, build, GitHub Pages
  deployment.

![ARC dashboard of the public ARC "Facultative CAM in Talinum triangulare": header with investigation menu and provenance explorer (Graphview) showing how studies, assays, workflows and runs are connected; edge labels give the number of connections. \label{fig:graphview}](./figures/ui-02-arc-dashboard-graphview.png)

![Embedded ARC Web View in the same ARC dashboard: folders and files of the ARC with download links. \label{fig:webview}](./figures/ui-03-arc-dashboard-webview.png)


# Discussion

The original plan of five sub-projects, integration of all DataHUBs and single sign-on via
Keycloak proved too ambitious for a three-day event. Consolidating the work into three groups
allowed each group to reach a working result instead of five partial ones. Integrating all
DataHUBs would have required coordination with every infrastructure provider on CORS, access and
accounts, which was not possible during the event, and SSO depends on authorisation decisions
that are still open. Both remain goals of the project and are part of the plan in Section 4.

The three groups worked in parallel on different layers of the portal, and their results
complement each other but are not yet connected. The UI uses only the GitLab API and the RO-Crate
export of each ARC. It can therefore browse ARCs across DataHUBs and visualise a single ARC, but
it cannot search the scientific metadata across ARCs. The API can answer exactly these questions,
for example which samples carry a certain factor or which ARCs a person contributed to (US03, US0410), but so far only for one example ARC. The backend architecture finally describes how all
ARCs would get into the triple store. The hackathon thereby made an important distinction
explicit: discovery at repository level (names, groups, stars, visibility) can be done directly
against GitLab, while metadata-centric search over samples, factors, protocols, ontology terms
and provenance requires an ingestion pipeline and a graph database. Both serve different user
stories, and the portal needs both. Connecting the three pieces is therefore the central next
step.

The missing link between them is ingestion. Today, data is loaded into Fuseki manually and with
machine-dependent IRIs. A reliable path from an ARC commit via `arc-export` into named graphs
with stable IRIs, which also handles deletions, force pushes and private ARCs, is the main
technical risk of the project and is addressed by work packages WP2 to WP5 of the backend
roadmap. A helpful finding of the discussion is that the export ZIPs already exist in the package
registry of each ARC, versioned by commit hash, so that the backend can fetch them by reference
instead of requiring a second upload. Whether ordinary Fuseki handles snapshot replacement, blank
nodes and the targeted scale of more than 100 million triples acceptably has not been tested yet.

Closely related are the questions of access. As an interim solution for the postponed SSO, the
prototype uses one GitLab personal access token per DataHUB. Once private ARCs are included in the metadata
search, the backend must also ensure that users only see metadata they are allowed to see; this
cannot be derived from the uploaded metadata alone and needs to be decided early. Federation
raises a similar issue: direct browser access requires each GitLab instance to allow the portal
via CORS, which is why the RPTU instance had to be removed from the prototype. Connecting all
on-premise DataHUBs therefore requires either coordinated CORS configuration with the
infrastructure providers or a server-side component.

The goal of integrating existing tools into one access layer was only partly reached. The UI
builds on arctrl and the ARC Web View, and the backend design reuses `arc-export`, whereas
ARChigator, the ARC Metadata Registry and other DataPLANT components such as ARCSearch,
DataHubClient and Keycloak are not used yet.

> [How should the arc-portal-ui reuse ARChigator or metadata registry for a portal like view? These are specialized views not meant to be reusable](/ZTKOZau9RCGLYnGYRxvINw)


The discussion of the reviewer
story (US01) also showed that most visualisation features belong in the ARC Web View itself, so
that they become available in other places such as Invenio and the ARChive, while the portal
embeds the Web View. A smaller point concerns result quality: the UI currently treats every
repository as an ARC, so a simple check, for example for the presence of an RO-Crate export,
would keep non-ARC repositories out of the results.

Beyond the original goals, the API group added an MCP server and an LLM-oriented SPARQL guide,
which make the ARC metadata directly usable by chatbots and agents. This could open metadata
search to users who cannot or do not want to work with filters or SPARQL. To become a community
project, however, the code itself needs to be open: apart from `arc-portal-ui`, the repositories
are currently private, and making them public and adding licences is a prerequisite for shared
maintenance. Several user stories are not covered yet, namely consortium and person views in the
UI (US03, US04), a DOI or publication filter (US05), the download of files for selected samples
(US02) and the history and comparison of commits (US10). User and admin documentation and the
hand-over of responsibilities are also still open; these points are taken up in the plan.


## Acknowledgements

DA and PK were supported by the German Research Foundation (DFG) within the project “Establishment of the National Research Data Infrastructure (NFDI)” in the consortium FAIRagro (www.fairagro.net, project number 501899475) and DataPLANT(https://www.nfdi4plants.de/, project number 442077441).

