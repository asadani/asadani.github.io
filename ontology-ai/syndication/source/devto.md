---
title: "Ontology in AI: The Meaning Your Company Already Has"
published: false
description: "Most organizations have pieces of a domain model scattered across systems. See how ontology-based AI projects make that meaning usable, layer by layer."
canonical_url: https://tech.anujsadani.in/ontology-ai/
cover_image: https://tech.anujsadani.in/ontology-ai/assets/ontology-ai-hero.png
tags: ai, ontology, knowledgegraph, engineering
---

*AI is making the definitions and relationships already embedded in company systems useful across data, documents, and tools.*

Ask finance what a “customer” is. Then ask product, sales, and the CRM. You may get four answers, each correct in its own context.

That is not a sign the company has no model of its business. It has several: database schemas, product catalogs, policies, workflows, and definitions carried by people who know how the systems fit together. The meaning is there, but often scattered and difficult for software to reuse. AI is bringing that hidden layer into view because agents need to interpret terms, find relevant evidence, query data, and choose actions across systems.

An ontology is one way to make that shared meaning explicit. It is not a magic layer that every company can switch on, and most organizations do not have one complete, formal ontology. They do have pieces of one.

## 1. What does “ontology” mean?

An ontology is an agreed model of the important things in a subject area, the relationships between them, and sometimes the rules that apply. It gives people and software shared meanings for domain terms.

For an online shop, the things might be `Customer`, `Order`, and `Product`. A customer places an order; an order contains products and belongs to one customer. The model may also say that every order has a date and that an order cannot belong to two customers at once.

```text
Customer --places--> Order --contains--> Product
```

A fact list might say “Mira placed order 104.” A knowledge graph stores facts as connected entities and relationships. An ontology describes the types of entities and relationships, what they mean, and possibly the constraints they should follow. The ontology is the model; a knowledge graph can hold facts organized by that model. Products often combine the two, but they solve different problems. Neither one guarantees that its facts are true or complete.

## 2. Where does ontology show up in engineering?

In technology and engineering, an ontology is a domain model shared across systems. It can define concepts such as `Pump`, `Sensor`, `Assembly`, `Requirement`, and `Test`; describe how a pump is part of an assembly; and state that a test verifies a requirement.

That model can sit above separate databases, APIs, documents, and engineering tools. One system may call something a “part,” another a “component,” and a third may use a product code. A shared model can map those local names to the same concept and make their relationships explicit. Engineers can then integrate information, query across systems, check records against agreed constraints, and trace a value back to its source.

Many organizations have fragments of this model already. The schema says what a database can store. A business glossary says what a metric means. A workflow encodes a sequence of responsibilities. A policy describes what is allowed. A domain expert knows why a field called `status` means something different in two services. Together, these fragments form a practical, implicit ontology, but they are rarely aligned or maintained as one artifact.

Formal technologies can make the model portable and machine-readable. [RDF](https://www.w3.org/TR/rdf11-concepts/) represents linked statements. [OWL](https://www.w3.org/TR/owl-primer/) gives classes and relationships formal meaning that a reasoner can use. [SHACL](https://www.w3.org/TR/shacl/) checks graph data against stated shapes and constraints. These standards are useful when the job requires interoperability or formal checks. A team can also start with a simpler vocabulary and typed relationships; the important part is agreeing what the terms mean and connecting them to real systems.

## 3. Why is AI making this layer visible now?

A conventional application usually has code that already knows which database field to read or which service to call. The business meaning may be buried in that code, in a configuration file, or in the memory of the engineer who built the integration.

A language model changes the interaction. A user can ask for “active customers” without naming a table or field. An agent may need to find the right definition, follow a relationship, retrieve evidence, query a database, or call a tool. If each system uses its own vocabulary, the model has to infer whether “account,” “customer,” and “organization” refer to the same thing. Similar wording is not a reliable contract.

An ontology can supply that contract: what an entity is, which terms are aliases, how it relates to other entities, what a metric means, or which action applies. The model can then use those definitions as context. The ontology does not replace the language model or execute the database query. It helps connect the user’s words to the system’s data and capabilities.

That is the newly visible layer. Ontologies are not new, and companies did not lack domain knowledge before AI. What is new is the pressure to expose that meaning in a reusable form that an AI system can retrieve and act on across boundaries.

## 4. What kinds of ontology-based AI solutions are being built?

The projects are not all doing the same thing. Their role depends on which layer they serve.

**Model authoring and governance.** [Microsoft Ontology Playground](https://github.com/microsoft/Ontology-Playground) (~3.2K GitHub stars) helps people explore and visually edit ontologies. [Open Ontologies](https://github.com/fabio-rovai/open-ontologies) (~3.2K) focuses on validating, reasoning over, and reviewing changes to formal models. These tools help teams define and maintain shared meaning.

**Learning a model or extracting facts.** [AutoOntic](https://github.com/screemix/AutoOntic) (~20 stars) starts with typed statements and induces canonical entity and relation types, a hierarchy, and connection constraints. [Ontology Anything](https://github.com/gogoymh/ontology-anything) (~400) extracts schema-grounded entities and relationships from documents and media, with source provenance. [OntoCast](https://github.com/growgraph/ontocast) (~275) extracts RDF facts from documents against an ontology. These projects reduce manual structuring work; they do not remove the need to review extracted meaning.

**Graph construction and grounded answers.** [KnowledgeGraphBuilder](https://github.com/DataScienceLabFHSWF/KnowledgeGraphBuilder) (~6 stars) uses an ontology, documents, and optional competency questions to build and validate a knowledge graph; its companion [GraphQAAgent](https://github.com/DataScienceLabFHSWF/GraphQAAgent) explores ontology-informed GraphRAG. [TrustGraph](https://github.com/trustgraph-ai/trustgraph) (~3.5K) uses ontologies to guide extraction, ground graph retrieval, and apply policies to agent queries. These projects focus on turning connected facts into useful, traceable context.

**Semantic access to business data.** [NVIDIA Auto Ontology](https://github.com/NVIDIA/auto-ontology) (~20K) maps business language to database concepts such as tables, columns, metrics, and joins so agents can ground questions and generate checked queries. [AWS Context Ontology Accelerator](https://github.com/aws/context-ontology-accelerator) (~1.5K) provides ontology-based semantic context for AI answers and decisions over organizational data. This layer answers, “What does this business term mean in our data, and how should I query it?”

**Enterprise context systems and ontology runtimes.** [Semantica](https://github.com/semantica-agi/semantica) (~15K) describes a graph-native semantic layer with ontology, provenance, and context for enterprise AI. [Utopia](https://github.com/deeplethe/utopia) (~8.7K) combines an ontology workbench, document-derived facts, graph reasoning, and ontology-guided database queries. [Jonex](https://github.com/yuezhiai/jonex) (~2K) combines multimodal document processing with ontology-based knowledge compilation and search. [BKN Foundry](https://github.com/openbkn-ai/bkn-foundry) (~2.3K) turns ontology-driven business semantics into runtime data, logic, actions, and governance services. These are broader applications built around an ontology, rather than ontology files alone.

**Ontology drafting and graph infrastructure.** [Helix Foundry](https://github.com/HelixDB/helix-foundry) (~2.5K) lets an agent draft an ontology over connected company data, then loads it into a graph for exploration and cited questions. [Omnigraph](https://github.com/ModernRelay/omnigraph) (~3.5K) is a graph database whose typed ontology constrains writes and supports retrieval and versioning. Omnigraph is related infrastructure: its central job is graph storage, with an ontology as part of the data model.

**Domain reference models.** The [IOF ontology](https://github.com/iofoundry/ontology) (~200 stars) provides shared manufacturing concepts. It is a domain model that AI systems could use, not itself an AI agent product. Names can mislead too: [ontio/ontology](https://github.com/ontio/ontology) (~900) is a blockchain implementation, unrelated to domain ontologies for AI.

These star counts are approximate GitHub snapshots checked on December 13, 2026. Stars help discover projects; they do not show whether a project is accurate, mature, or right for a particular system. The more useful comparison is the problem each layer solves.

## 5. What does an ontology not solve?

An ontology can make meanings explicit. It cannot make those meanings correct by itself. If Finance and Product disagree about “active customer,” the model needs a decision about scope and ownership. If source data is stale, an elegant graph can preserve stale facts. If a tool has weak authorization, a model that describes the tool’s intended use does not enforce access controls.

The distinction between an ontology and an AI product matters here. Some projects generate candidate models; some use a reviewed ontology to extract facts; some add an ontology layer to data access; others expose ontology-grounded context to agents. A project’s README may say “ontology,” but that does not mean it builds all those layers or supplies a formal reasoner.

I have tested one narrow version of the tool-routing idea in [Auto MCP Ontology](https://github.com/asadani/auto-mcp-ontology). It maps concepts, actions, relationships, and guarded workflows to tools on configured MCP servers. In its small demo, a CRM lookup resolves a customer before a billing tool retrieves that customer’s invoices. The prototype uses hand-authored JSON mappings and lexical BM25 retrieval; it does not generate ontologies or use an RDF/OWL reasoner. I documented the experiment in a [case study on MCP tool routing](https://tech.anujsadani.in/mcp-ontology-routing/).

The early demo results are not proof of a general advantage. A 12-query pilot was authored with knowledge of its mappings. On a larger public routing benchmark, a fixed taxonomy ablation raised top-one accuracy by 1.39 percentage points, but the paired result was inconclusive: the exact McNemar p-value was 0.143 and the operation-cluster bootstrap interval ranged from −0.40 to +3.17 points. The result says the ontology contribution still needs a stronger independent test. It does not say that all ontology-based systems fail or that every AI agent needs one. For the broader retrieval problem, see [Tool Selection at Scale](https://tech.anujsadani.in/tool-selection-at-scale/) and the site's [MCP 101 guide](https://tech.anujsadani.in/mcp-101/).

## 6. Where should a team start?

Start with a disagreement or integration problem that already costs time. Pick one term that crosses two systems, such as `customer`, `account`, or `order`. Write down what each system means by it, how those concepts relate, and which definition a particular task should use.

Then choose the layer that addresses the problem. A visual editor helps people agree on the model. Extraction helps turn documents into candidate facts. A graph layer supports connected retrieval. A semantic data layer maps questions to tables and metrics. An agent runtime can connect domain meaning to tool actions and checks.

Measure whether that layer improves a real outcome: fewer ambiguous queries, less hand-written mapping, more traceable answers, fewer wrong tool calls, or less time reconciling systems. Keep an owner for the model and a way to review changes. Otherwise the ontology becomes another stale schema.

The opportunity is not that AI has discovered organizations have meaning. Organizations have always had it. AI makes the cost of leaving that meaning scattered more visible, because now software is expected to move across the boundaries people learned to navigate informally.

*AI disclosure: An AI assistant helped draft and organize this post using the linked project documentation and repository pages. This draft is awaiting author review.*

