# Building Automotive Search That Separates Relevance from Fitment

*A technical walkthrough of semantic retrieval, vehicle-aware filtering, and evidence-based fitment.*

An automotive parts query often contains several questions at once: “What part
does the customer mean?”, “Which vehicle are they working on?”, and “Does this
part actually apply to that vehicle?” Treating these as one semantic similarity
problem is risky. A brake pad may be an excellent text match and still be the
wrong part for a particular engine, trim, or brake system.

This article describes a non-production search architecture that keeps those
decisions separate. A sentence encoder helps retrieve relevant products;
structured catalog relationships constrain eligibility; and the API explains
how much fitment evidence is available.

> **Scope and anonymization.** Infrastructure names, URLs, artifact names, and
> identifiers in illustrative examples are fictional. No catalog or vehicle-data
> source is specified or supplied; the schemas define the required shape, not a
> feed, dataset, or standards implementation. The screenshots are redacted
> captures of real non-production UI tests: their queries, filter selections,
> displayed counts, and messages are observed, not fictional. They are not
> evidence of physical fitment.
> The system described is a trial, not a production-readiness or fitment-accuracy
> certification.

## The design in one picture

![System architecture showing the UI, API, terminology and embedding services, search artifacts, and offline release pipeline.](images/blog-system-architecture.svg)

The runtime has four principal responsibilities:

1. **The UI** submits product text and refinements, then presents products,
   filters, interpretation, and fitment notices.
2. **The search API** validates the request, protects exact identifiers,
   resolves vehicle context against catalog records, retrieves candidates,
   applies constraints, ranks, groups, paginates, and formats the response.
3. **The embedding service** maps the product phrase to the same vector space
   as precomputed catalog vectors. This helps identify relevant product
   language; it does not identify a vehicle or prove fitment.
4. **The optional terminology service** proposes catalog-backed spelling and
   terminology interpretations. The API validates any proposed rewrite and
   retains control of the search and fitment decisions.

The offline release pipeline builds the catalog snapshot, vector and lookup
indexes, and associated metadata as a matched, immutable release. It is not
invoked as part of each search request.

## Architecture components: what matters and why

The diagram groups several internal structures into an “immutable search
release.” They perform different jobs; none should be mistaken for a single
all-purpose model. The table traces their inputs, outputs, and contribution.

| Component | Input → output | Why it matters | Boundary |
|---|---|---|---|
| UI and protected entry point | Customer text and selected filters → search request; API response → product cards and explanations. | Makes vehicle context, filters, alternatives, and uncertainty visible. An authenticated entry point can restrict who reaches the trial UI. | The UI's conversational formatting and rule-based filter extraction are not a generative search agent or a fitment verifier. |
| Search API and request parser | Request text, filter expressions, optional vehicle reference → validated query, protected identifiers, and product/vehicle intent. | It is the coordination and policy boundary: it determines which services are called and how their outputs may be used. | Parsing alone cannot establish that an engine, trim, or exact configuration is correct. |
| Vehicle resolver and configuration lookup | Recognized vehicle terms or a vehicle reference → catalog base-vehicle IDs and related configurations. | Connects customer vehicle wording to structured identities before retrieval. | Resolution depends on the available catalog and supported parser behavior; ambiguous text must not silently become a specific configuration. |
| Product and application catalog | Product, variant, vehicle, and application records → structured lookups and response data. | Supplies identifiers, attributes, and the direct application evidence needed for fitment status. | A catalog link can be incomplete or lack restrictions. Source quality and physical compatibility remain separate concerns. |
| Vehicle eligibility index | Base-vehicle identity → allowed product/vector rows; configuration mappings → candidate application checks. | Efficiently narrows vehicle-scoped search without asking an embedding model to understand vehicle IDs. | A family-level row match is not automatically an exact-configuration fit. |
| Optional terminology SLM and reviewed terminology | Product phrase → candidate canonical term, correction, clarification, or alternatives. | Helps interpret aliases and mistakes that ordinary string matching may miss. | Proposals are catalog- and policy-validated; the service is not the vehicle resolver or fitment authority. It is optional in deployment but synchronous when invoked. |
| Product encoder | Product phrase → normalized query vector in the same space as catalog vectors. | Captures product-language similarity beyond exact token overlap and provides a semantic scoring feature. | It is neither the vehicle/fitment model nor a dedicated cross-encoder reranker. Matching model and vector identities is mandatory. |
| Lucene HNSW vector index and row mapping | Query vector and optional allowed rows → approximate candidate row IDs and similarity signals. | Avoids an exhaustive vector scan and connects retrieved vectors back to product records. | Approximate and bounded retrieval can omit relevant products; the index cannot guarantee exact totals. |
| Filter, ranking, and variant grouping | Retrieved rows plus structured constraints → eligible, scored, grouped product results. | Applies hard filters, combines semantic and lexical evidence, and selects a response product/variant. | Ranking only orders eligible candidates. It cannot grant fitment or recover candidates missing from retrieval. |
| Response, facets, and cursor | Ranked window plus request context → page, approximate facets/totals, notices, fitment labels, and continuation token. | Makes the output usable and explains its confidence and limits. | A cursor continues a bounded result window, not the entire catalog; counts are not inventory or audit totals. |
| Offline build and release pipeline | A defined catalog snapshot and model choice → validated, versioned search artifacts. | Keeps catalog rows, vector identities, indexes, policies, and serving model compatible and rollbackable. | Artifact integrity does not prove that the catalog is complete, the data rights are sufficient, or relevance improved. |

### Which component is most relevant?

That depends on the question being answered. There is no single “most
important model” for the whole system:

1. **For safety and `FITS` claims, application data and exact-configuration
   validation are decisive.** The API must enforce direct product/variant links
   and communicate uncertainty. If those links or required restrictions are
   absent or wrong, no encoder or SLM can repair the evidence at query time.
2. **For recall and language relevance, the encoder, HNSW candidate index,
   and lexical ranking work together.** The encoder represents product
   language, HNSW finds a bounded set of candidates, and the ranker orders
   eligible candidates. An item missed by HNSW cannot be rescued downstream.
3. **For vehicle-specific results, the resolver and eligibility mappings are
   essential.** They establish catalog-backed scope before a result is treated
   as vehicle-related. A position, brand, or price filter does not substitute
   for that scope.
4. **For understandable spelling and ambiguity handling, the optional
   terminology service and API validation are relevant.** They can improve
   interpretation, but a proposal is not an authoritative vehicle or fitment
   decision. Their latency and failure behavior affect the user experience.
5. **For reproducibility and operating the system, the matched release and
   deployment controls are foundational.** A strong model with mismatched
   vectors or stale vehicle mappings is not a coherent search release.

For example, `2020 Honda Civic brake pads`, `Front`, and `$50 maximum` invokes
the API to parse the request, the resolver and vehicle index to establish
family scope, the encoder and HNSW to retrieve product candidates, and the
filter/ranking layer to retain and order eligible results. The response layer
then reports `MAY_FIT` because year/make/model alone is not an exact
configuration. If the optional terminology service is not called, the other
responsibilities still remain necessary.

## Data contracts: define the shape, not the source

The following is a **conceptual schema**, not the physical database schema,
an ingestion specification, or a claim that data is available. Field names and
examples are illustrative; real implementations must validate types,
relationships, market applicability, ownership, permissions, and quality.

| Entity | Conceptual fields | Purpose |
|---|---|---|
| Product | `product_id`, `sku`, `part_number`, `title`, `description`, `brand`, `category`, `price`, `attributes` | Product identification, retrieval text, display and filters. |
| Product variant | `variant_id`, `product_id`, `sku`, `attributes` | A sellable variant associated with a product family. Preserve its own application evidence. |
| Base vehicle | `base_vehicle_id`, `year`, `make`, `model` | Identify a vehicle family independently of product wording. |
| Vehicle configuration | `config_id`, `base_vehicle_id`, `engine`, `submodel`, `body_style`, `other_qualifiers` | Distinguish configurations within a vehicle family when catalog data supports them. |
| Application | `product_or_variant_id`, `config_id`, `position`, `notes`, `restrictions` | Link the **specific returned product or variant** to a configuration and preserve application qualifications. |
| Search release | `release_id`, `catalog_version`, `encoder_id`, `vector_identity`, `index_identity`, `checksums` | Bind catalog rows, model, indexes and policy into a reproducible release. |

For example, the following records use invented IDs and only illustrate
relationships. They do not assert that a real vehicle accepts a real part:

```json
{
  "product": {
    "product_id": "DEMO-100",
    "sku": "DEMO-100",
    "part_number": "EXAMPLE-001",
    "title": "Ceramic Brake Pad Set",
    "brand": "Example Parts",
    "category": "Brake Pads",
    "price": {"amount": 39.99, "currency": "USD"},
    "attributes": {"quality_rating": "4", "position": "front"}
  },
  "base_vehicle": {
    "base_vehicle_id": "VEHICLE-DEMO-1",
    "year": 2020,
    "make": "Honda",
    "model": "Civic"
  },
  "configuration": {
    "config_id": "CONFIG-DEMO-1",
    "base_vehicle_id": "VEHICLE-DEMO-1",
    "engine": "2.0L",
    "submodel": "Sport",
    "body_style": "hatchback"
  },
  "application": {
    "product_or_variant_id": "DEMO-100",
    "config_id": "CONFIG-DEMO-1",
    "position": "front",
    "notes": [],
    "restrictions": []
  }
}
```

In a real integration, an application link must come from an appropriate
authoritative process. The schema alone does not establish a source, license,
accuracy, completeness, availability, pricing, or current compatibility.

## Models: what is trained, served, and trusted

The implementation has distinct model roles; “the model” is not a single
repository of product and vehicle data.

| Model or component | Inputs and output | Use and limits |
|---|---|---|
| Sentence embedding encoder | Product text offline, or the isolated product phrase at request time → normalized 384-dimensional vector. | Captures product-language similarity for retrieval and scoring. It does not contain authoritative vehicle applications, check restrictions, or decide fitment. |
| Optional terminology SLM | Query plus supplied automotive terminology → proposed canonical terms, corrections, ambiguity and alternatives. | Helps interpret language, but its proposals require catalog and policy validation. Vehicle candidates are hypotheses, not configuration IDs or fitment evidence. |
| Optional character-level intent veto | A proposed spelling edit and its context → veto decision. | A separate experimental safeguard for certain edits, not the terminology SLM and not a vehicle resolver. Its synthetic prototype is not production-approved. |
| Linear ranking policy | Eligible candidate signals such as semantic and lexical evidence → ordering score. | A scoring policy, not a generative model or a guarantee of application. The default event feature weights are zero, not evidence of a behavior-trained ranker. |

### Encoder choice, training, and inference

The documented full-catalog training recipe defaults to the
`sentence-transformers/all-MiniLM-L6-v2` sentence encoder; the starting
checkpoint can be overridden. It constructs synthetic query/target pairs:
the query is derived from the first eight normalized product-title tokens;
the target combines title, description, brand, and category. It uses
`MultipleNegativesRankingLoss`, so other targets in the same batch act as
negatives. The reference defaults are one epoch, batch size 16, and AdamW at
`2e-5`. These are a reproducible baseline, not recommended universal
hyperparameters. Vehicle and application records are not training examples.

The deployed canary accepts a pinned 384-dimensional encoder identity. A
weight hash alone does **not** prove which recipe or dataset produced it; the
trainer default is not proof of that deployed checkpoint's ancestry. Bind the
exact weights, tokenizer, configuration, preprocessing, catalog rows, and
vector-generation job with independently trusted provenance.

Offline, encode every product text using the selected encoder and retain a
stable ID beside each normalized float32 vector. Online, encode only the
product phrase with the same encoder and preprocessing; the Java encoder
mean-pools and normalizes its output and has a 256-token limit. The resulting
vector is compared with the indexed product vectors. If the checkpoint,
tokenization, text preparation, dimension, or row mapping differs, rebuild or
reject the release rather than silently compare incompatible vectors.

Title-derived synthetic queries overlap their targets and can create false
in-batch negatives for related products. The recipe is not proof of a relevance
gain: evaluate on independently judged, held-out query/product pairs, include
hard negatives, prevent product-family leakage, and compare with lexical and
previous-model baselines. Measure candidate recall and final ranking separately;
evaluate fitment against application evidence independently.

### Terminology SLM configuration and data

The terminology service's default model setting is `qwen2.5:3b`; without a
configured model endpoint it uses deterministic catalog-only matching. A
checked-in deployment example instead configures `llama3.2:latest`. These are
configuration examples, not proof of the currently loaded model or its
training lineage. A mutable tag is not an immutable model identity: pin and
verify the actual model digest, tokenizer, serving configuration, and policy
before a controlled release.

The bundled terminology examples are a small synthetic and source-checked
alias starter, not a complete industry dataset or evidence of model training.
The exporter prepares supervised examples; it does not train the SLM. At
inference the service can propose ranked terms and correction spans from the
supplied lexicon; the API validates proposals before use. For example, `break
pads` may become `brake pads`, while `dog bone` may require a clarification.
Protect exact identifiers and vehicle spans. An eligible request first runs a
search and then may synchronously invoke the optional SLM; an accepted rewrite
can require a second pass. This separation is important for latency and for
distinguishing a language proposal from authoritative catalog evidence.

## Index-building specification: data and segregation

![Separate product vector, vehicle eligibility, and payload structures feeding the search API.](images/blog-index-segregation.svg)

The conceptual entities above are the **input contract**. No actual provider,
source files, ingestion connector, or data source is specified here. An
implementation should first establish a coherent, validated snapshot with
stable product and variant identities, product text and filter attributes,
vehicle family and configuration identities, and direct application links.
If source extracts are not point-in-time consistent, resolve that limitation
or record and validate the cross-entity consistency before publication.

| Structure | Data used to build it | Lookup / role at request time |
|---|---|---|
| Product snapshot and row mapping | Product/variant IDs, catalog payloads, and stable product order. | Hydrate response records and map each vector row back to its intended product. |
| Shared semantic index | Normalized product vectors generated from product title, description, brand and category with the pinned encoder; corresponding product IDs. | A single Lucene HNSW inner-product index supplies bounded approximate candidates. This trial does not build a separate vector index per vehicle. |
| Vehicle/configuration and application lookup | Base vehicle, configuration-to-family links, and product/variant-to-configuration applications. | Resolve a family, validate a supplied exact configuration, and check direct product or variant application evidence. |
| Vehicle candidate structure | The application links projected through configuration-to-family mappings and aligned vector row IDs. | A compressed sparse row layout maps a vehicle-family ID to an offset range of allowed vector rows; it narrows candidates without embedding the vehicle. |
| Identifier and lexical structures | Normalized SKU/part identifiers and searchable product text, aligned to product identities. | Support exact-identifier protection and lexical evidence alongside semantic candidate retrieval and ranking. |
| Ranking and response projections | Row-aligned product text/features, ranking policy, price, attributes and catalog fields. | Score, group, filter and hydrate eligible candidates; facets and totals in the Java path are approximate over its candidate window. |

The repository also builds a separate facet-group artifact for its publication
workflow and can generate filter projections or attribute postings. The Java
search path computes its facets from the bounded candidate window and does not
use those optional filter projections/postings; do not assume every published
artifact is consulted by every runtime.

### Build sequence and invariants

1. Validate unique and stable IDs, configuration-to-family relationships,
   product/variant application references, required product text, and field
   types. Define how missing, duplicated, stale, and restricted applications
   are handled; do not convert absent data into positive fitment.
2. Select and pin the encoder; generate product text consistently and encode
   products in stable order. Store each ID and vector together in the same
   ordering. Check count, dimension, finiteness, normalization, uniqueness,
   and model identity.
3. Build the shared HNSW index, preserving the source vector row for each
   indexed entry. Build configuration, application, identifier and vehicle
   CSR structures from the **same snapshot and row mapping**; build ranking and
   payload projections against that ordering.
4. Validate that every CSR offset is monotonic and in bounds, every row refers
   to an existing product vector, and every application used for an exact-fit
   claim belongs to the actual returned product or variant. Verify index
   metadata, counts, dimensions, and snapshot/index parent identity. Java
   validates the Lucene commit's source fingerprint; the Python materializer
   alone does not independently inspect Lucene vector content.
5. Publish the release immutably with generation-pinned objects and independent
   trusted hashes. Bind snapshot, index, vector-producing encoder, and policy
   together; validate trusted builder provenance, not just self-reported
   metadata. Make the new release visible only after validation.

For illustration, a release descriptor could record `release_id`,
`snapshot_digest`, `index_digest`, `encoder_digest`, `vector_dimension`,
`row_count`, `policy_digest`, and `builder_attestation`. These are conceptual
fields, not a claim that a single physical file with this exact schema exists.
Keep old releases available for rollback and compatible continuation cursors.

## From request to results

![Sequential component flow from request parsing through vehicle scoping, vector retrieval, filtering, scoring, pagination, and fitment labeling.](images/blog-request-flow.svg)

Consider `2020 Honda Civic brake pads`, optionally with a brand and price
filter. The important detail is not just which components exist, but **the order
in which their decisions interact**.

### 1. Parse the request and protect identifiers

The API keeps the original query and checks for exact identifiers such as SKU
or part number before treating text as a vehicle. It resolves recognized
year/make/model against the vehicle catalog and separates the remaining product
phrase, `brake pads`. Vehicle qualifiers, such as engine, trim, submodel, and
body style, are useful only when they can be resolved unambiguously using
supported catalog data and resolver behavior. An interpretation hypothesis is
not a validated configuration.

The user interface does not have to ask the user to type an internal
configuration ID. In the described implementation, however, free-text
year/make/model resolves a vehicle family, and qualifiers do not themselves
establish an exact configuration. An integration can supply an exact
configuration through the API contract; it must belong to the resolved
vehicle. Automatically resolving a unique configuration from customer-supplied
qualifiers is a future enhancement, not a guarantee of this trial. Until such
resolution is validated, the system must not invent an ID or claim an exact fit.

### 2. Interpret the product phrase, not vehicle compatibility

For eligible free-text searches, an optional terminology SLM may propose that
`break pads` means `brake pads`, or offer alternatives for an ambiguous phrase.
The API accepts only validated catalog-backed terms and source-span
replacements, subject to confidence and safety checks. It protects identifiers
and vehicle spans. The original query remains visible, and `correctedQuery`
reports a correction only when it is actually used.

The API first performs a search, then invokes the SLM on eligible requests. The
current policy does not apply the same automatic SLM rewrite to suggestion
or filtered requests. An accepted rewrite may trigger another search pass.
Low-confidence, ambiguous, or invalid interpretations must not become
unqualified corrections or fitment claims.

There is a practical cost: when configured, the terminology call is
synchronous on the eligible request path. A small non-production sequential
probe observed about 8–9 seconds for SLM responses and about 9 seconds for
vehicle-plus-product searches through a local port-forward. This is diagnostic,
not a production benchmark or percentile guarantee. Measure end-to-end and
per-stage latency under representative load, including queues and cold starts,
before setting an SLO; assess safe caching or a faster model without weakening
interpretation safeguards.

### 3. Encode product language and retrieve candidates

The embedding service encodes the isolated product phrase, not the vehicle ID.
Product vectors were generated offline using the **same pinned encoder
release**. For normalized vectors, their dot product is a semantic similarity
signal. In this implementation, the documented encoder produces
384-dimensional vectors.

The vector index uses Lucene HNSW approximate nearest-neighbor search rather
than scanning every product vector at request time. Its result is a bounded
candidate set. Exact identifier matches can contribute candidates too, subject
to vehicle scope. A relevant product omitted during approximate retrieval
cannot be recovered by a later ranking or pagination step.

### 4. Apply vehicle scope and other hard constraints

The vehicle index maps a base vehicle to eligible product-vector rows using a
compact, compressed sparse row (CSR) structure. Think of it as an offset
array plus a contiguous row array: looking up a vehicle yields a range of
candidate rows without joining the entire catalog on every request.
Configuration lookups and direct product/variant application links provide
additional checks. Brand, category, price, and other supported attributes are
filters, not score bonuses.

An explicit configuration is strict: a config that does not belong to the
resolved vehicle is rejected; a valid exact scope with no matches does not
silently become a catalog-wide search. The implementation can perform a
bounded, disclosed fallback for an empty automatically resolved vehicle-family
search. Fallback results must not be presented as confirmed fits.

### 5. Rank only eligible products

The current ranker is a transparent linear combination:

```text
relevance = semantic_weight × semantic_similarity
          + lexical_weight  × lexical_relevance
          + event_feature_terms
```

Lexical relevance rewards matching product text and identifiers; semantic
similarity helps when query language differs from catalog text. The current
event-feature weights are zero: clicks, carts, and purchases are **not** an
active learned ranking signal in the described release. Products and variants
are grouped and ordered after eligibility checks. A high score cannot turn an
ineligible application into a fit.

This distinction also answers a common modeling question. A bi-encoder is a
reasonable candidate-retrieval component and a source of semantic features,
but it is **not** a separately trained cross-encoder reranker or a fitment
model. Its usefulness must be demonstrated against a lexical baseline and the
starting encoder on judged customer queries.

## Fitment is an evidence contract

| Status | Meaning in this design | What it does **not** mean |
|---|---|---|
| `UNKNOWN` | No reliable vehicle scope or insufficient application evidence, including catalog-wide results or dropped scope. | The part definitely does not fit. |
| `MAY_FIT` | The resolved year/make/model identifies a family, but an exact configuration has not been established. Ask for more details. | The part is verified for a particular engine or trim. |
| `FITS` | An exact catalog configuration is selected/resolved, belongs to the vehicle, and the returned product or selected variant has a direct application link to it. | An independent physical fitment, restriction, safety, warranty, or installation guarantee. |

A parent or sibling variant's application link is not enough to assert
`FITS` for the returned item. For an exact-config request with no eligible
application, return no matching products rather than broadening silently.
`fitment_verified` is true only when every returned product meets the
implementation's catalog-link rule; it should not be read as a physical
compatibility certification. In practice, application notes, position,
restrictions, catalog quality, and downstream verification still matter.

## Pagination, totals, and facets

In indexed-only mode, the API retrieves a candidate window, validates and
filters it, scores and groups eligible products, then sorts the result groups
before slicing the first page. The documented trial limits this indexed
window to at most 100 distinct vector candidates. Consequently:

- `totalSize` and facet counts describe the processed candidate window and can
  be approximate, not exhaustive catalog counts.
- Filters are hard constraints within the processed candidates, but they
  cannot recover matching products that approximate retrieval omitted.
- A continuation token resumes the same ranked window; it is not a request for
  a fresh ANN search. It binds the request and release, is signed, and has a
  limited lifetime. Query, vehicle, filters, facets, and page size must remain
  consistent.
- Paging through the entire window does not guarantee that all matching
  catalog products have been found.

These are design trade-offs, not just UI details. Measure candidate recall,
filter selectivity, facet accuracy, and latency with representative workloads.

## An illustrative API request

The endpoint and vehicle reference below are fictitious. This example follows
the application-facing request shape; it is not a managed commerce API
contract. The UI can send vehicle text directly, while an integration that
already has a resolved exact configuration can provide the vehicle refinement.

```http
POST https://search.example.com/products/search
Content-Type: application/json
```

```json
{
  "query": {"text": "brake pads", "maxRows": 10},
  "refinement": {
    "vehicle": {
      "vehicleSpec": "https://catalog.example.com/vehicles?baseVehicle=VEHICLE-DEMO-1",
      "vehicleConfigId": "CONFIG-DEMO-1",
      "type": "vehicle"
    }
  },
  "filter": "price: IN(*,50)",
  "facetFilters": [{"key": "brands", "values": ["Example Parts"]}]
}
```

For family-only search, omit the exact configuration and provide supported
year/make/model context. A valid exact configuration with a direct application
link may produce `FITS` under the catalog contract; family-only results remain
`MAY_FIT`. A product-only search has `UNKNOWN` fitment. In all cases, preserve
the original query, interpretation, approximation notices, and any relevant
product application restrictions.

## OpenAPI specification: product search

The following **OpenAPI 3.0.3** contract documents the Java search endpoint
described in this article. Copy the complete YAML block into an OpenAPI-aware
editor to render interactive documentation. The server and examples are
fictional; authentication and gateway policy depend on the deployment and
must be specified by its operator. The browser UI uses a proxy path
`/api/products/search`, while this contract describes the backend's
`/products/search` endpoint. This is not a Google Retail API contract.

The definition describes the supported request shape and principal response
fields; catalog-derived product values may be arbitrary JSON or null. Unknown
product fields are permitted for compatibility. Search engines and releases
can differ: consult the running service's generated `/v3/api-docs` and Swagger
UI at `/swagger-ui/index.html` for the deployed version. Neither this
illustrative specification nor the examples guarantee catalog availability,
physical fitment, or a particular result count.

```yaml
openapi: 3.0.3
info:
  title: Automotive Product Search API
  version: "1.0"
  description: Illustrative contract for the trial Java search adapter.
servers:
  - url: https://search.example.com
paths:
  /products/search:
    get:
      operationId: searchProductsGet
      summary: Search using a query string
      parameters:
        - in: query
          name: q
          required: true
          schema: {type: string, minLength: 1, maxLength: 200}
          description: Must contain at least one ASCII letter or digit.
        - in: query
          name: limit
          schema: {type: integer, minimum: 1, maximum: 200, default: 10}
        - in: query
          name: offset
          schema: {type: integer, minimum: 0, maximum: 10000, default: 0}
        - in: query
          name: pageToken
          schema: {type: string, minLength: 1, maxLength: 8192}
          description: Opaque token for the same query and release.
      responses:
        "200":
          $ref: "#/components/responses/SearchSuccess"
        "422":
          $ref: "#/components/responses/InvalidSearch"
        "503":
          $ref: "#/components/responses/Unavailable"
    post:
      operationId: searchProductsPost
      summary: Search with vehicle, filters, and facets
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/SearchRequest"
            example:
              query:
                text: 2020 Honda Civic brake pads
                maxRows: 10
              filter: "price: IN(*,50)"
              facetFilters:
                - key: attributes.position
                  values: [Front]
              facetSpecs:
                - facetKey:
                    key: price
                    intervals:
                      - {minimum: 0, maximum: 50}
      responses:
        "200":
          $ref: "#/components/responses/SearchSuccess"
        "422":
          $ref: "#/components/responses/InvalidSearch"
        "503":
          $ref: "#/components/responses/Unavailable"
components:
  responses:
    SearchSuccess:
      description: Search result; totals and facets can be approximate.
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/SearchResponse"
          example:
            query: 2020 Honda Civic brake pads
            vehicle_scope: 2020 Honda Civic
            vehicle_resolution_error: null
            fitment_verified: false
            fitment_status: MAY_FIT
            notice: Vehicle family only; exact fitment is not verified.
            totalSize: 1
            totalSizeIsApproximate: true
            facetsAreApproximate: true
            rowOffset: 0
            snapshot_product_count: 100
            snapshot_truncated: false
            facets:
              - key: attributes.position
                values:
                  - {value: Front, count: 1}
            products:
              - id: DEMO-100
                title: Example brake pad set
                brandName: Example Parts
                position: Front
                priceInfo: {price: 39.99, currencyCode: USD}
                fitment_status: MAY_FIT
            query_interpretation:
              message: Vehicle family recognized; exact fitment is not verified.
              interpreted_attributes:
                vehicle: 2020 Honda Civic
                product_query: brake pads
              alternate_searches: []
    InvalidSearch:
      description: Invalid request, filter, vehicle selection, or continuation token.
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/ErrorResponse"
          examples:
            searchError:
              value: {detail: "Invalid search request"}
            validationError:
              value:
                detail:
                  - type: missing
                    loc: [body, query, text]
                    msg: Field required
                    input: null
    Unavailable:
      description: Search dependency unavailable or capacity exceeded.
      headers:
        Retry-After:
          description: Present on capacity exhaustion; normally 1 second.
          schema: {type: string}
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/ErrorResponse"
          example: {detail: Search capacity exceeded}
  schemas:
    SearchRequest:
      type: object
      required: [query]
      properties:
        query:
          $ref: "#/components/schemas/SearchQuery"
        refinement:
          $ref: "#/components/schemas/Refinement"
        filter:
          type: string
          minLength: 1
          maxLength: 4096
          description: Supply here or in query.filter, not both.
        facetFilters:
          type: array
          maxItems: 50
          items:
            $ref: "#/components/schemas/FacetFilter"
        facetSpecs:
          type: array
          maxItems: 50
          items:
            $ref: "#/components/schemas/FacetSpec"
    SearchQuery:
      type: object
      required: [text]
      properties:
        text:
          type: string
          minLength: 1
          maxLength: 200
          description: Must contain at least one ASCII letter or digit.
        maxRows: {type: integer, minimum: 1, maximum: 200, default: 10}
        rowOffset: {type: integer, minimum: 0, maximum: 10000, default: 0}
        summarizedLimit: {type: integer, minimum: 1, maximum: 1000, default: 100}
        pageToken: {type: string, minLength: 1, maxLength: 8192}
        filter: {type: string, minLength: 1, maxLength: 4096}
        storeNum: {type: string}
        customerType: {type: string}
        channel: {type: string}
        companyCode: {type: string}
        spellCheckApplied: {type: string}
        customerNumber: {type: string}
      description: Store and customer context fields are accepted but do not constrain search.
    Refinement:
      type: object
      properties:
        vehicle:
          type: object
          properties:
            vehicleSpec:
              type: string
              description: Vehicle reference containing a baseVehicle identifier.
              example: "https://catalog.example.com/vehicles?baseVehicle=12345"
            vehicleConfigId:
              type: string
              minLength: 1
              maxLength: 128
              description: Exact catalog configuration; must belong to the resolved vehicle.
            type: {type: string, default: vehicle}
    FacetFilter:
      type: object
      additionalProperties: false
      required: [key, values]
      properties:
        key: {type: string, minLength: 1, maxLength: 128}
        values:
          type: array
          minItems: 1
          maxItems: 256
          items: {type: string}
      description: Values for a key are ORed; different keys are ANDed. Use filter for price.
    FacetSpec:
      type: object
      additionalProperties: false
      required: [facetKey]
      properties:
        facetKey:
          type: object
          additionalProperties: false
          required: [key, intervals]
          properties:
            key: {type: string, enum: [price]}
            intervals:
              type: array
              minItems: 1
              maxItems: 40
              items:
                $ref: "#/components/schemas/PriceInterval"
    PriceInterval:
      type: object
      additionalProperties: false
      description: Finite numbers; at most one lower and one upper bound, ordered.
      properties:
        minimum: {type: number}
        exclusiveMinimum: {type: number}
        maximum: {type: number}
        exclusiveMaximum: {type: number}
    SearchResponse:
      type: object
      properties:
        query: {type: string}
        correctedQuery:
          type: string
          description: Present only if a validated correction or interpretation was used.
        vehicle_scope: {type: string, nullable: true}
        vehicle_resolution_error: {type: string, nullable: true}
        fitment_verified: {type: boolean}
        fitment_status:
          $ref: "#/components/schemas/FitmentStatus"
        notice: {type: string, nullable: true}
        totalSize: {type: integer, format: int64}
        totalSizeIsApproximate: {type: boolean}
        facetsAreApproximate: {type: boolean}
        rowOffset: {type: integer}
        nextPageToken: {type: string}
        snapshot_product_count: {type: integer, format: int64}
        snapshot_truncated: {type: boolean}
        facets:
          type: array
          items:
            $ref: "#/components/schemas/Facet"
        products:
          type: array
          items:
            $ref: "#/components/schemas/Product"
        query_interpretation:
          $ref: "#/components/schemas/QueryInterpretation"
    FitmentStatus:
      type: string
      enum: [FITS, MAY_FIT, UNKNOWN]
      description: Catalog evidence, not a physical compatibility guarantee.
    Facet:
      type: object
      properties:
        key: {type: string}
        values:
          type: array
          items:
            type: object
            properties:
              value: {type: string}
              interval:
                $ref: "#/components/schemas/PriceInterval"
              count: {type: integer, format: int64}
    QueryInterpretation:
      type: object
      properties:
        message: {type: string}
        interpreted_attributes:
          type: object
          additionalProperties: {type: string}
        alternate_searches:
          type: array
          items: {type: string}
    Product:
      type: object
      description: Catalog-sourced fields may be arbitrary JSON or null.
      additionalProperties: true
      properties:
        id: {}
        name: {}
        title: {}
        uri: {}
        partNumber: {}
        sku: {}
        pla: {}
        plaName: {}
        brandName: {}
        itemTypeCode: {}
        qualityRatingCode: {}
        qualityRatingDescription: {}
        position: {}
        mxpWasApplied: {type: boolean, nullable: true}
        imageLinks:
          type: array
          nullable: true
          items: {}
        vpNotes:
          type: array
          nullable: true
          items: {type: string}
        attributes:
          type: object
          nullable: true
          additionalProperties:
            type: array
            items: {type: string}
        application:
          type: object
          nullable: true
          properties:
            fitmentStatus: {}
            generalNotes:
              type: array
              nullable: true
              items: {type: string}
            perCarQty: {type: integer, nullable: true}
        similarity: {type: number, format: double, nullable: true}
        ranking_score: {type: number, format: double, nullable: true}
        matching_vehicle_config_ids:
          type: array
          nullable: true
          items: {type: string}
        linked_vehicle_configs:
          type: array
          nullable: true
          items: {}
        fulfillmentInfo: {}
        localInventories: {}
        customFulfillmentPlaceIds: {}
        priceInfo: {}
        fitment_status:
          $ref: "#/components/schemas/FitmentStatus"
    ErrorResponse:
      type: object
      required: [detail]
      properties:
        detail:
          oneOf:
            - type: string
            - type: array
              items:
                type: object
                properties:
                  type: {type: string}
                  loc:
                    type: array
                    items: {}
                  msg: {type: string}
                  input: {}
                  ctx: {type: object, additionalProperties: true}
```

### Request and response semantics

- **Filtering:** `facetFilters` combine values within a key with OR and
  different keys with AND. The `filter` expression supports `ANY` for brands,
  categories and attributes, and `IN` for price. Price bounds are inclusive
  at the lower end and exclusive at the upper end unless `i` or `e` is specified.
  Malformed or unsupported constraints return 422 rather than being ignored.
- **Vehicle scope:** A supplied configuration must belong to the resolved
  vehicle. An exact application link can support `FITS`; family-only scope
  yields `MAY_FIT`, while insufficient evidence yields `UNKNOWN`. Read the
  notice and per-product status, especially if a family search falls back.
- **Pagination:** Indexed search uses a bounded candidate window, not a full
  catalog scan. A `nextPageToken` continues that window; retain the same query,
  vehicle, filters, facet specifications, page size and summary settings.
  Tokens expire and incompatible or invalid tokens return 422. Counts and
  facets are approximate in this mode.
- **Errors and optional fields:** `detail` is a string for search errors and
  an array for request validation errors. The service can return 503 when
  unavailable or overloaded; capacity exhaustion includes `Retry-After`.
  Corrected text, pagination tokens, and interpretation are omitted when not
  provided. Product payloads vary with the snapshot.

## Conversational orchestration and an agentic evolution

The current UI calls its conversational helper a search agent, but its behavior
is **rule-based orchestration**, not an autonomous planner. It maintains
conversation and filter state, extracts supported refinements, invokes the
search API, and displays interpretations, clarification choices, results, and
fitment notices. Selecting an alternative issues a new search. The optional
terminology SLM proposes product-language interpretations; it does not plan
tool calls or determine fitment. The API remains responsible for validation,
retrieval, filtering, and evidence-based fitment.

### A proposed bounded agent

A future agentic layer could decide which permitted action to take next while
retaining explicit state and deterministic authority boundaries. This is a
**proposed design, not an implemented capability**:

| Tool or state | Responsibility and boundary |
|---|---|
| Conversation state | Retain original text, interpreted product, vehicle evidence, chosen filters, unresolved questions, release identity, and pagination cursor. Preserve provenance and distinguish customer selections from model hypotheses. |
| Interpret and resolve | Propose product terms and vehicle candidates using approved services. A resolver returns supported identities or ambiguity, never an invented exact configuration. |
| Search and refine | Submit typed requests with validated filters to the existing search API; show the actual applied constraints, including an explicit no-results outcome. |
| Clarify | Ask a targeted question or offer catalog-backed alternatives when multiple meanings or configurations remain. A suggestion becomes a new search only after user selection. |
| Check evidence | Read API application evidence and notices; only the deterministic fitment contract can assign a status. Neither a model nor a plausible vehicle description proves fitment. |
| Continue | Use a cursor only with the same search parameters and release, and retain approximation notices across pages. |

For example, the agent could first identify a product phrase and tentative
vehicle family, call the resolver, and either search within the supported scope
or ask for clarification. It could then apply a user-confirmed filter, call the
API again, and explain the returned evidence. If a tool fails, it should report
the failure rather than manufacture results; if exact evidence is absent, it
must not promote `MAY_FIT` or `UNKNOWN` to `FITS`.

Practical controls include an allowlist of read-only tools, typed inputs and
outputs, access scoped to the user's permissions, bounded steps and retries,
request deadlines, traceable decisions, and a latency budget. Model-generated
text is untrusted input, not authorization or catalog evidence. Evaluation
should measure wrong-filter applications, ambiguity handling, fitment-label
integrity, and end-to-end latency—not just conversational fluency.

## Live search scenarios

These are real UI searches against a non-production deployment on December 7,
2026. Each search returned HTTP 200; counts are approximate and reflect that
release and candidate window, not a benchmark. Product cards, price
distribution, unrelated facet groups or options, and a catalog identifier were
hidden or redacted for publication; the conversation was expanded to reveal alternatives.
The visible queries, selected filters, labels, and result messages are live
observations. Data and model outputs may change between runs.

### Product-only search

`brake pads` returned approximately 46 catalog-wide results with `UNKNOWN`
fitment. Relevant product language alone says nothing about a particular vehicle.

![Live product-only brake-pad search with unknown fitment.](images/blog-live-product.png)

### Product, position, rating, and price

After searching `brake pads`, selecting **Front**, **Better**, and a maximum
price of **$50** returned about 5 results, still `UNKNOWN`. The submitted
request contained the Front position and Better quality-rating facets and
`price: IN(*,50)`. These are product constraints, not vehicle evidence.

![Live product search with front position, Better quality rating, and a maximum price.](images/blog-live-product-filter.png)

### Vehicle and product

`2020 Honda Civic brake pads` resolved the vehicle family and returned about 77
results with `MAY_FIT`. Year, make, and model do not establish an exact vehicle
configuration.

![Live 2020 Honda Civic brake-pad search with MAY_FIT.](images/blog-live-civic.png)

### Vehicle, position, rating, and price

For the same Civic query, selecting **Front**, **Premium** (the returned
rating-4 facet), and a maximum of **$50** returned about 2 results. The actual
request contained both facet filters and `price: IN(*,50)`; the vehicle status
remained `MAY_FIT`.

![Live Civic search with front, Premium quality rating, and a maximum price.](images/blog-live-civic-filter.png)

### Vehicle, rear position, and price range

For `2020 Honda Civic brake pads`, selecting **Rear** and **$25–$75** sent the
Rear position facet and `price: IN(25,75)`. The UI showed approximately 20
results with `MAY_FIT`. Position does not establish exact compatibility.

![Live Civic search with rear position and a 25 to 75 dollar range.](images/blog-live-civic-rear.png)

### Ambiguous vehicle language

`Touring brake pads` returned catalog-wide suggestions with `UNKNOWN` fitment,
explained that Touring can describe several vehicles, and offered alternate
searches. The suggestions reflect this release and may be incomplete; choosing
one does not prove that a product fits.

![Live ambiguous Touring search showing clarification and alternate vehicle searches.](images/blog-live-touring.png)

### Ambiguous automotive terminology

`dog bone` was interpreted as **engine mount**, with **torque strut mount**
offered as an alternative. The test returned approximately 51 catalog-wide
results with `UNKNOWN` fitment. Interpretations can vary with model output and
available catalog terms.

![Live dog bone search showing its interpretation and alternate terminology.](images/blog-live-dog-bone.png)

### Compact vehicle query and spelling correction

`2020Break Pads2.0lhatchbacksporthondacivic` was interpreted as brake pads for
a **2020 Honda Civic** with requested **2.0L**, **hatchback**, and **Sport**;
the product wording was corrected from `Break` to `brake`. About 77 results
were shown with `MAY_FIT`, along with family-only, engine, body-style, and Sport
alternate searches. The engine was recognized as requested text, but no
engineBase ID was identified in the returned fitment notes; body style was not
independently verified. No exact vehicle configuration was established.

![Live compact Civic search showing correction, qualifiers, uncertainty, and alternate searches.](images/blog-live-compact-civic.png)

### Natural-language rating limitation

`2026 Porsche 911 4 show quality rating brake pads` resolved the **2026 Porsche
911** family and returned approximately 10 results with `MAY_FIT`. However,
the request sent the full text with an empty `facetFilters` array: the words
about quality rating were not converted into a rating filter. This is a
limitation, not a successful rating-filter test. The separate Civic scenario
above demonstrates an actual rating selection through the UI.

![Live Porsche search showing the unfiltered natural-language rating request.](images/blog-live-porsche.png)

### Porsche search with a Worldpac brand filter

The query `2026 Porsche 911 filter by brands Worldpac brake pads` resolved the
vehicle family, but the initial request sent no brand facet: `brands Worldpac
brake pads` remained in the search text. The initial result was approximately
20 matches. After manually selecting **Worldpac** and applying the filter, the
request included `{"key":"brands","values":["Worldpac"]}` and returned about
15 matches with `MAY_FIT`. The screenshot shows the selected filter; other
brand options and product cards are hidden. The brand filter does not verify
an exact vehicle configuration or physical fitment.

![Live Porsche search with Worldpac manually selected as a brand filter and MAY_FIT status.](images/blog-live-porsche-worldpac.png)

### Additional acceptance scenarios

| Scenario | Expected check |
|---|---|
| Exact SKU or part number | Preserve the identifier; do not reinterpret it as a vehicle or rewrite it as a spelling correction. |
| `break pads`, no filters | If a high-confidence, validated catalog-backed correction is accepted and returns results, show the correction while preserving the original query. |
| Ambiguous terminology | Explain the leading interpretation and offer validated alternatives when available; do not present alternatives as fitment proof. |
| Explicit exact configuration with direct application | Only a resolved vehicle, a supplied valid configuration, and a direct link on the returned product or selected variant can support `FITS` in this trial. |
| Wrong configuration or no linked product | Reject a configuration outside the resolved vehicle; return an empty exact-scope result when there are no eligible products. |
| Next page | Reuse the valid continuation token with identical request parameters and release; disclose approximate totals. |
| Configured model/service unavailable | Surface an appropriate error rather than fabricate an interpretation or silently claim fitment. |

## Building and maintaining the release

The offline pipeline has two distinct data paths:

1. Build product-language examples and train or select an encoder. The
   documented trial recipe derives synthetic queries from product titles and
   uses catalog text as positive targets, with in-batch negatives. It is a
   baseline, not evidence of improved customer relevance. Encode catalog
   products using the selected model and build the vector index and row mapping.
2. Independently build vehicle/configuration lookups and product-application
   mappings. These structured links—not encoder training—support vehicle
   eligibility and fitment evidence.

Publish a matched release: catalog snapshot, model identity, vectors, row IDs,
Lucene index, vehicle mappings, ranking policy, and manifests. Verify counts,
dimensions, row alignment, hashes, and the binding between encoder and vector
generation. Serve a pinned release read-only, with readiness checks, canary
validation, and a rollback path.

For illustration only, a deployment might call its project
`example-search-project`, its bucket `gs://example-search-artifacts`, and a
release object `gs://example-search-artifacts/releases/demo-v1/release.json`.
These names are placeholders, not actual infrastructure or source locations.

## Deployment and scalability specification

![Illustrative deployment with a protected front door, replicated search APIs, separate model services, and pinned release materialization.](images/blog-scalable-deployment.svg)

The trial separates the Java search API, embedding workload, and private
terminology service. The UI is reached through a protected front door. The API
loads and searches its own local, read-only index; it is **not** a thin client
of a separately deployed index server. The diagram shows an illustrative
replicated topology, not a claim that autoscaling, sharding, or a particular
capacity is already enabled. The model service and API can be deployed
separately so each can be scaled according to its own workload.

### Deployable boundaries

| Workload | Deployable responsibility | Scale and isolation considerations |
|---|---|---|
| Protected UI / edge | Authenticate users and route requests to the UI and private API. | Scale independently for connections and UI traffic; do not make the internal API or model endpoints public by accident. |
| Search API replicas | Parse and resolve, read the local release, perform HNSW retrieval and structured filtering, rank, paginate, and return fitment evidence. | Each replica needs memory, local storage, startup time, and I/O for a complete compatible index. Adding replicas replicates the index; it is not index sharding. |
| Embedding replicas | Host the pinned sentence encoder and return a vector for the product phrase. | Independently scale compute and concurrency; keep encoder identity aligned with every calling API release. Account for model memory and initialization. |
| Terminology replicas | Optional private service proposes corrections and clarifications on eligible requests. | Scale and set concurrency separately; inference is synchronous and may dominate latency. Overload or failure must not fabricate a successful correction or fitment claim. |
| Artifact build and storage | Build and publish immutable snapshot, model, indexes, manifests, and reviewed policy. | An offline job, not a request-serving path. Restrict publish permissions; serving identities need only the access required to read their pinned release. |

An alternate single-pod arrangement puts the model beside the API and scales
both together. A separate-pod example is experimental: its model and API pods
independently materialize the pinned artifacts, so separating them does not
currently eliminate the model pod's artifact download or storage cost. That
example requires authenticated remote-model configuration and target-cluster
validation before it is usable. Choose the topology based on measured latency,
startup cost, resource utilization, and operational isolation.

### Initialization, routing, and rollout

1. Publish a matched snapshot, model, vector/index release, and separately
   reviewed correction policy. Obtain independent trusted pins for manifest
   digests and object generations; never take the expected pin solely from the
   object being verified.
2. An initializer materializes the pinned snapshot and index, checks sizes and
   hashes, and exposes the finished artifacts read-only. The API validates
   index structure, row identity, snapshot/index bindings, and model identity.
   A manifest is a consistency check, not by itself proof of a trusted build:
   independently verify producer provenance and model/vector binding.
3. A replica becomes ready only after its artifacts and authenticated model
   path are verified. Configure startup, readiness, and liveness probes for
   actual initialization and recovery behavior. Monitor service endpoints as
   well as ready pods; readiness counts alone do not prove traffic reaches
   every replica.
4. Route API replicas to compatible model replicas during rolling updates.
   Incompatible model/vector identities must fail closed, not silently use
   another model. Keep cursor signing keys consistent for replicas handling the
   same release. Route continuation requests to a compatible release or return
   an explicit invalid/expired cursor; never reinterpret an old cursor against
   different search state.
5. Canary the complete release using identifier, product, vehicle, filter,
   fitment, and pagination checks; compare relevance and latency before
   promotion. Retain the previous compatible bundle and routing configuration
   for rollback. Drain old replicas safely and monitor in-flight requests.

Use private network policies, service identity, authenticated encrypted
API-to-model transport, least-privilege storage access, protected signing keys,
and artifact integrity checks. Configure real secrets through the platform's
secret manager, not in manifests or example source code. Define explicit
timeouts, bounded concurrency and queues, overload responses, and retry budgets;
avoid retrying expensive searches indiscriminately.

### Capacity planning and operational signals

Start with measured per-replica peak memory including runtime, loaded index,
model clients and caches; provision ephemeral or persistent storage for the
download, staging, and mounted release. Measure startup and verification under
parallel scale-out, because every new replica may fetch the full bundle. An
initial approximation is `replicas × per-replica index footprint` for local
index storage, plus build/staging headroom; API CPU and model CPU or accelerator
needs must be measured independently.

Load-test the entire authenticated path with representative query mixes:
catalog-wide and vehicle-scoped requests, selective filters, exact identifiers,
SLM rewrites, pagination, cold starts, overload, dependency loss, and rollouts.
Track request rate, error and rejection rates, p50/p95/p99 latency, queue depth,
API and model utilization, artifact materialization time, cache behavior, and
per-stage timing. Autoscale against validated utilization and saturation
signals with a load-tested minimum and maximum, not a guessed throughput target.
Monitor relevance and fitment-label quality separately from infrastructure
health. No sizing or production SLO is asserted by the trial.

### Does every catalog change require retraining?

No. **Refreshing indexes and retraining a model are different decisions.**

| Change | Release action | Retrain? |
|---|---|---|
| Product additions/removals or indexed product text changes | Rebuild the selected catalog's product vectors, row mappings and vector index with the pinned encoder; publish consistent artifacts. | Not automatically. |
| Vehicle/configuration or application links change | Rebuild and validate the corresponding lookup and eligibility mappings against the release. | No; these are structured fitment relationships. |
| Price, availability, or filter-only attributes change | Refresh affected catalog payloads and projections/indexes under the release contract. | Not solely for these fields. |
| New vocabulary or measured relevance degradation | Create representative judged examples, evaluate a challenger against the existing and lexical baselines, and compare quality and latency. | Consider it only if the challenger improves agreed evaluation gates. |
| New encoder selected | Re-encode the full selected catalog and rebuild the vector index and related release identities together. | Already chosen; never mix vector spaces. |

Title-derived synthetic pairs can overlap heavily with their targets and can
mislabel similar variants as in-batch negatives. Before adopting a
fine-tuned model, use held-out judged query/product pairs, keep related product
families out of opposing splits, include difficult negatives, and measure
Recall@K, MRR or nDCG by query type. Evaluate fitment separately against
authoritative application evidence. Retraining cannot repair missing or
incorrect vehicle links.

## Out of scope and production considerations

No data provider, ingestion connector, catalog feed, licensed fitment
standard, or source dataset is specified here. The conceptual schemas are
the boundary of this article's data description.

Before a production launch, independently address source rights and
provenance, catalog freshness, prices and stock, application restrictions,
fitment quality evaluation, security and access control, model and artifact
integrity, load and failure testing, latency budgets, monitoring, and
operational ownership. The trial does not establish a service-level objective
or demonstrate that the model improves relevance for all users.

The central lesson is straightforward: **use ML to find and order relevant
language; use validated structured data to decide what may be shown for a
vehicle; and communicate the limits of that evidence.**
