# Awesome-Ontology-Application-SDK

# Top Ontology Application SDK Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Type-Safe SDKs, GraphQL Engines & Self-Hosted Data Access Layers*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Ontology Application SDKs**. These tools generate type-safe client libraries from data models—turning object types, relationships, and actions into SDKs that applications can call directly—so developers work with domain concepts rather than raw tables or API endpoints.

**Examples** include Palantir OSDK, Apollo GraphQL, Prisma, Hasura, Supabase JS, Firebase SDK, Stripe SDK, Twilio SDK, Databricks SDK, OpenAI SDK, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the ORM, GraphQL, and backend-SDK layers**, though the tools solve different problems. **Prisma** is the established open-source ORM with a schema modeling language and auto-generated type-safe client . **Hasura** turns PostgreSQL schemas into GraphQL APIs with declarative permissions . **Supabase JS** provides an isomorphic client combining Auth, Database, Storage, Functions, and Realtime . **foundry-ontology-open** is the only project explicitly mirroring Palantir's Ontology architecture—Object Types, Link Types, Action Types, and Functions—with OWL/SHACL export and an MCP server . The gap versus SaaS is **ontology-native SDK generation**—Palantir OSDK generates type-safe SDKs from your specific Ontology with object queries, link traversal, action execution, and real-time subscriptions .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir OSDK (Ontology SDK)](https://www.palantir.com/docs/foundry/ontology-sdk/overview/)**  
  Generates **type-safe SDKs** from your Ontology—available via **npm for TypeScript, pip/Conda for Python, Maven for Java, and OpenAPI spec for any other language** . **Core capabilities**: object queries with filtering, sorting, pagination; link traversal; action execution; **real-time subscriptions** . **`@osdk/client`** has no UI dependency and works in any browser or JavaScript runtime with `fetch`—create a client with `createClient` and call `client(Employee).fetchPage()` . **`@osdk/react`** provides Ontology-aware caching: objects cached by type and primary key, actions report added/modified/deleted objects for automatic cache updates, optimistic updates roll back on failure, and `streamUpdates: true` keeps lists live over WebSocket . **Server-side usage**: `createConfidentialOauthClient` with client credentials grant acts as the application's service user . **Functions**: TypeScript v1/v2, Python, and Ontology SQL—query objects, traverse links, create/update/delete objects, call external APIs . **Best for**: Foundry customers wanting generated SDKs from their Ontology with real-time subscriptions and Ontology-aware React caching.

- **[Apollo GraphQL](https://www.apollographql.com/)**  
  GraphQL platform with client SDKs, server, and federation. **Best for**: teams wanting a GraphQL client/server ecosystem with caching and state management.

- **[Prisma](https://www.prisma.io/)**  
  **Next-generation ORM** with Prisma Client (auto-generated type-safe query builder for Node.js/TypeScript), Prisma Migrate (declarative data modeling and migration system), and Prisma Studio (GUI to view/edit data) . **Prisma schema** defines data source, generator, and application models—`prisma.config.ts` handles database connection details . **Prisma Client** can be used in any Node.js/TypeScript backend (serverless, microservices, REST, GraphQL, gRPC) . **Important**: The default branch of the Prisma repository now hosts **Prisma Next**, a TypeScript rewrite; the `prisma` and `@prisma/*` packages on npm are published from the v7 line . **Best for**: Node.js/TypeScript developers wanting type-safe database access without a formal ontology.

- **[Hasura](https://hasura.io/)**  
  **GraphQL Engine** that auto-generates queries from your database schema—all tracked tables get query fields under `query_root`, with filters, sorting, pagination, and relationship traversal . **BigQuery support**: GraphQL queries auto-generated from BigQuery schema model . **Helm chart** for Kubernetes deployment with Postgres metadata database . **Best for**: teams wanting instant GraphQL APIs over PostgreSQL/BigQuery without writing resolvers.

- **[Supabase JS SDK](https://supabase.com/)**  
  **Isomorphic JavaScript SDK** combining **Auth, Database, Storage, Functions, and Realtime** . **`createClient(url, key)`** establishes connection; supports UMD, ESM, Deno via JSR, and custom `fetch` implementations . **Support policy**: Node.js Active LTS/Maintenance only; Deno stable/lts; current stable Bun; Cloudflare Workers . **Best for**: developers wanting a unified backend SDK with auth, database, and realtime in one client.

- **[Firebase SDK](https://firebase.google.com/)**  
  Google's app development platform with client SDKs for Auth, Firestore, Storage, Cloud Messaging, and more. **v26** removes deprecated namespaced JavaScript API and aligns React Native Firebase modular types with `firebase-js-sdk` . **Best for**: mobile and web developers wanting Google-backed backend services.

- **[Stripe SDK](https://github.com/stripe/stripe-node)**  
  Server-side Node.js library providing convenient access to the Stripe API . **Type-safe**: `Stripe.CustomerCreateParams`, `Stripe.Customer`, `Stripe.PaymentIntent` types; `autoPagingEach` for iterating paginated results; webhook signature verification . **Best for**: developers integrating Stripe payments with type-safe Node.js bindings.

- **[Twilio SDK](https://github.com/twilio/twilio-node)**  
  Node.js library for Twilio's communications APIs—SMS, voice, and more . **`client.messages.create()`** sends messages; supports **Region and Edge** targeting for global infrastructure (`client.edge = 'sydney'` transforms hostname to `api.sydney.au1.twilio.com`); retry with `maxRetries` . **Critical warning**: **Do not use in front-end applications**—exposes Twilio credentials to end-users . **Best for**: server-side developers integrating SMS/voice communications.

- **[Databricks SDK](https://databricks.com/)**  
  **Python SDK** exposing **WorkspaceClient** (workspace-level APIs: notebooks, jobs, clusters) and **AccountClient** (account-level: users, groups, billing, workspace provisioning) . **Unified Authentication**: reads credentials from environment variables and `.databrickscfg` file, or implicit authentication in notebooks . **Custom HTTP transport**: `http_adapter` for connection pooling . **Bundled** in Databricks Runtime 13.1+ . **Best for**: Python developers automating Databricks workspace and account operations.

- **[OpenAI SDK](https://openai.com/)**  
  Official client libraries for OpenAI's API—chat completions, embeddings, and more. **Best for**: developers integrating OpenAI models with typed client bindings.

## Open-Source GitHub Projects

- **[foundry-ontology-open](https://github.com/cloudbadal007/foundry-ontology-open)**  
  Open-source **Python implementation of Palantir Foundry's three-layer Ontology architecture** (MIT) — with an **OWL/SHACL export bridge that Foundry doesn't have** . **Core models**: Object Types, Properties, Link Types (with cardinality), Action Types, Functions, Roles, Markings, Permissions, and Audit Trail . **Query engine**: `objects(store, "Asset").filter(status="active").navigate("has_sensor_readings").filter(reading_type="vibration").take(10)` — link traversal with filtering . **Action execution**: `ActionExecutor` with validation and `AuditLog` . **Export bridge**: **OWLExporter** (ObjectTypes → owl:Class, Properties → owl:DatatypeProperty, LinkTypes → owl:ObjectProperty), **SHACLGenerator** (Action validation rules → SHACL shapes), and **OntoGuard Bridge** . **MCP server**: `foundry-ontology serve` exposes tools like `list_object_types`, `search_objects`, `get_object`, `get_linked_objects`, `execute_action`, `list_actions`, `describe_ontology` . **Best for**: teams wanting Foundry-style ontology modeling with W3C standards export and AI agent access—**the only open-source project explicitly mirroring Palantir's Ontology architecture**.

- **[Prisma (open-source ORM)](https://github.com/prisma/prisma)**  
  **Open-source ORM** with Prisma Client, Prisma Migrate, and Prisma Studio . **Schema-first modeling**: define application models in `schema.prisma`; `prisma generate` produces type-safe client . **Supported databases**: PostgreSQL, SQLite, and more via `datasource` provider . **`prisma dev`** starts a local PostgreSQL development server without Docker . **Best for**: Node.js/TypeScript developers wanting type-safe database access with migrations and a GUI.

- **[Hasura GraphQL Engine (open-source)](https://github.com/hasura/graphql-engine)**  
  **Open-source GraphQL engine** (Apache 2.0, Community Edition) that turns PostgreSQL/BigQuery schemas into GraphQL APIs . **Auto-generated queries**: `author`, `author_by_pk`, `author_aggregate` fields with `where`, `order_by`, `limit`, `offset` arguments . **Relationships**: nested object queries and aggregation queries generated from foreign keys . **Helm chart** for Kubernetes deployment with Postgres metadata database . **Best for**: teams wanting instant GraphQL APIs with declarative permissions over relational databases.

- **[Supabase JS (open-source SDK)](https://github.com/supabase/supabase-js)**  
  **Isomorphic JavaScript SDK** for Supabase—combines Auth, Database, Storage, Functions, and Realtime . **`createClient(url, key)`** returns a client with typed access to all Supabase services . **Best for**: JavaScript/TypeScript developers wanting a unified backend client with realtime subscriptions.

### Additional Strong Open-Source Options

- **Prisma MCP Server** — Prisma provides an MCP server for AI agents, referenced in the Prisma repository README . **Best for**: teams wanting AI agent access to Prisma-managed databases.
- **Stripe Node SDK** — Open-source (MIT) client library; the Stripe API itself is proprietary . **Best for**: developers wanting open-source client code for Stripe integration.
- **Twilio Node SDK** — Open-source (MIT) client library; Twilio's communications platform is proprietary . **Best for**: developers wanting open-source client code for Twilio integration.

**Frameworks for building custom systems**: For **Foundry-style ontology modeling with W3C export**, **foundry-ontology-open** provides Object Types, Link Types, Action Types, Functions, OWL/SHACL export, and an MCP server—the only open-source project explicitly mirroring Palantir's Ontology architecture . For **type-safe database access in Node.js/TypeScript**, **Prisma** provides schema-first modeling and auto-generated clients . For **instant GraphQL APIs over PostgreSQL/BigQuery**, **Hasura** auto-generates queries from schemas . For **unified backend SDK with auth and realtime**, **Supabase JS** combines Auth, Database, Storage, Functions, and Realtime . **No open-source project matches Palantir OSDK's generated SDKs from a specific Ontology with Ontology-aware React caching and real-time subscriptions** — foundry-ontology-open provides the modeling and export layer, not the generated client SDKs .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Ontology SDK vs. ORM vs. GraphQL engine vs. backend SDK are distinct**: Palantir OSDK generates type-safe SDKs from an **Ontology**—object types, link types, actions . **Prisma** is an **ORM**—schema-first database access for Node.js/TypeScript . **Hasura** is a **GraphQL engine**—auto-generates APIs from database schemas . **Supabase JS**, **Firebase SDK**, **Stripe SDK**, **Twilio SDK**, **Databricks SDK**, and **OpenAI SDK** are **service client libraries**—they wrap proprietary APIs . These solve different problems and are not interchangeable.
- **Palantir OSDK is platform-locked**: It generates SDKs from **your Foundry Ontology**—you must be a Foundry customer to use it . **foundry-ontology-open** is an independent Python library that mirrors the architecture but does **not** generate client SDKs or connect to Foundry .
- **Hasura's managed Cloud has pivoted away from the open-source engine**: Current pricing lists only the newer "DDN" supergraph product—no separate plan for the Community Edition engine . Self-hosting Community Edition is free under Apache 2.0 .
- **Prisma's default branch now hosts Prisma Next**: A TypeScript rewrite; the `prisma` and `@prisma/*` packages on npm are published from the v7 line . Verify which version you are adopting.
- **Twilio Node SDK must not run in browsers**: Doing so exposes Twilio credentials to end-users as part of bundled HTML/JavaScript . Keep it server-side.

---

**Made for application developers, platform engineers, and architects evaluating ontology SDKs and data access layers.**  
Let's be honest about the gap between open-source ORM/GraphQL engines and Palantir's generated Ontology SDKs.
