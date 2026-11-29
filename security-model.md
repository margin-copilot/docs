# Security model

How a user's identity travels through Margin Copilot, and what each service checks. Code: `shared` (token check, request context, OBO), `orchestrator`, `data-agent`. Setup: app registrations and managed identities from scripts in the infra repo; every name is configurable (D-026).

## One request, end to end

```mermaid
sequenceDiagram
  autonumber
  participant U as User (web app, MSAL sign-in)
  participant E as Entra ID
  participant O as orchestrator (external ingress)
  participant A as data, policy or action agent (internal ingress)
  participant R as Azure SQL, AI Search or proposals-api
  U->>E: sign in (MFA), token for orchestrator / access_as_user
  U->>O: POST /chat + token (aud = orchestrator)
  O->>O: check signature, issuer, tenant, aud, scp, azp
  O->>E: OBO: user token + managed-identity assertion
  E-->>O: token for the agent (same user)
  O->>A: A2A SendMessage + new token (aud = that agent)
  A->>A: same checks, caller stored for this request
  A->>E: data and action agents: OBO for Azure SQL or proposals-api
  A->>R: SQL as the user (RLS), Search filtered by the token's groups, or a pending draft
  R-->>A: rows, clauses or the draft
  A-->>O: AgentReply (validated: fields, size)
  O-->>U: answer
```

The policy agent reads AI Search with its own identity, always filtered by the caller's groups from the validated token (below). The approvals screen calls proposals-api directly with a token for proposals-api, which reads tier and price from Azure SQL with its own OBO token for the user (D-039).

## What every service checks

The `shared` token check is the only one in the project:
- The signature is RS256 against Entra's published keys.
- The issuer is our tenant's v2 issuer, and `tid` matches.
- `ver` is 2.0.
- `aud` is this service's app ID.
- `scp` contains `access_as_user`.
- The calling app (`azp`) is on this service's allow-list: the client app for the orchestrator, the orchestrator for the data-agent.

The issuer is checked before any key lookup, so a foreign token never makes us fetch keys. An untrusted token gets 401; a trusted token with the wrong scope or caller gets 403.

## Tokens never travel further than one hop

Each service exchanges the incoming token for a new one addressed to the next service (OBO), so a stolen token only works where it was meant to go. Azure SQL tokens are handed to the database driver and never parsed.

## No secrets

Each confidential app authenticates to Entra with a federated credential that trusts its own user-assigned managed identity (issuer = the tenant's v2 endpoint, subject = the identity's principal ID, audience `api://AzureADTokenExchange`). There are no client secrets or certificates.

## The caller inside a service

`AuthMiddleware` stores the validated caller and token in a request-scoped context variable. a2a-sdk (from 1.2.3) runs the agent executor inside a copy of the request's context, so a tool reads the caller with `current_request()`, and concurrent requests never see each other. Authorization facts come from the validated token only, never from the message or a model.

## Data: region security in Azure SQL

Sales data lives in an Azure SQL free-offer database on an Entra-only server (no SQL passwords). T-SQL row-level security filters every user, the admin included.
- **The policy:** `rls.region_policy` filters every regional table (`fact_sales`, `supplier_costs`, `promotions`, `price_history`, `competitor_prices`).
- **How it filters:** the function `rls.fn_region_filter` keeps a row only if the caller's sign-in name (`ORIGINAL_LOGIN()`) maps to that region, or to `*`, in `rls.user_region`.
- **The mapping:** built from settings at load time, so no tenant UPN is in the repo.
- **Users and roles:** each test user has a database user in `pricing_readers`, which reads `dbo` and is denied the `rls` schema.
- **Connections:** clients connect with their own Entra token, and pooling is off, so one user's connection is never reused for another. The firewall admits the laptop's current IP and the data agent's outbound IPs (the run_sql section below, D-034).
- **Proof:** `evals/live/rls_check.py` signs in as three users and compares what each sees.
- **Residual risk: inference through errors.** RLS filters rows, but a crafted query can still raise errors that reveal values in rows the filter hides. Microsoft documents this; for example, a divide-by-zero on a hidden row. A test user with direct SQL access can try it today. From milestone 4, `run_sql` returns a generic error and never passes SQL error text to the model or the user (eval case A-20), and milestone 11 tests it adversarially.
- **Reference tables:** `dim_region` and `dim_store` carry `region_id` but aren't filtered; region and store lists aren't sensitive. Every other `dbo` table with `region_id` is filtered automatically (`rls.regional_tables()`).

## Data agent: run_sql

- **Who reads:** the user. The data agent exchanges the caller's token for Azure SQL (OBO) for every query, so RLS filters by the signed-in user. The data agent's own identity calls only the model (Foundry, keyless) and never the database.
- **What it may run:** margins through one tested, parameterized query (`margin`); anything else as one SELECT, parsed with sqlglot and checked against the eight pricing tables, with no impossible date literals, comments, control characters or T-SQL keywords as names (`domain/sql_guard.py`). The database is the second layer: test users hold only SELECT on `dbo` and are denied the `rls` schema.
- **No shared connections:** pooling is off, and every query opens and closes its own connection with its own token.
- **Errors:** errors raised while reading rows (divide by zero, conversions) reach the model and the user only as `query failed`. Errors raised before any row is read (syntax, unknown names) go back to the model, matched as whole known messages, because their text names only what the query wrote. Logs keep the exception type for queries, and the text of connect failures (server, client IP, error number). The residual risk of inference through errors (above) remains: error vs no error is one bit per query (milestone 11).
- **Region awareness:** a query run as the user finds the regions RLS shows. The model is told them, and code sets the refusal label from them and the facts the model reports (`domain/refusal.py`). It's a label, never a permission: the rows are filtered by the database either way.
- **Agent output is untrusted:** the reply travels as the shared `AgentReply` contract, and the orchestrator validates it (fields, refusal values, 4,000 characters). Anything else becomes a 502.
- **Network:** the SQL server admits the laptop and the data agent's outbound IPs (181 shared platform addresses, D-034); never "Allow Azure services".

## Policies: group trimming

- **Who reads:** the policy agent's own identity reads the AI Search index (Search Index Data Reader), always filtered by the caller's groups from the validated token (D-037). Search is keyless (`disableLocalAuth`); the admin who pushes the corpus holds the only write roles.
- **The filter:** `group_ids/any(g: search.in(g, '<ids>', ',')) and is_fixture eq false`. Group IDs reach it only after GUID parsing, so nothing else reaches OData. Test fixtures (TEST-01, milestone 11) never reach production queries.
- **Restricted documents:** PP-05-N (North supplier terms) is indexed for the North and pricing directors, PP-06 (margin floors) for directors only. Managers don't learn they exist: a question about them gets "no policy you can open covers that".
- **The model can't widen access:** it sees only the clauses the filter returned, and code drops any citation it wasn't given (at most 12 kept). Code maps the model's `found_policy` to the refusal, and an answer whose citations were all dropped becomes "no policy you can open covers that" (`no_data`). A token whose group list overflowed gets nothing (`no_access`).

## Proposals: drafts and approvals

- **Agents only draft.** The action agent's app is on proposals-api's draft allow-list only. Listing, approving and rejecting accept only apps people use (the web app and the CLI). The orchestrator's app may only check rules (`/rules/check`, D-047), which creates nothing. Each route group has its own instance of the shared token check, so an agent's token never reaches a decision.
- **Every fact behind a decision is verified by proposals-api (D-039):**
  - role and region come from the `groups` claim;
  - tier and current price come from Azure SQL, read as the user;
  - the percent is computed exactly, and the approver needed is stored at draft time.
- **Fail closed:**
  - a group overage, no region group, or two region groups without the directors group get 403;
  - a price row-level security hides is "no current price", never a fallback;
  - another region's manager learns nothing about a proposal, not even whether it exists.
- **One decision per proposal:** a decided proposal answers 409, and every update carries the entity's ETag, so two people can't decide it at once.
- **Storage is keyless:** shared keys are off, and only proposals-api's identity (Storage Table Data Contributor) can touch the `proposals` table.
- **Known limits:**
  - approval changes the proposal's status, not prices in the database;
  - the price is the one at draft time;
  - PP-04 §2.2 (30-day rule), §2.3 (reason code), §3.1's price index and PP-07's Ramadan rules (no Tier A increase even with the director, dates and Tier C capped at +5%) aren't checked by code. The approver checks them.

## Web app

- **A public client:** the SPA holds no secret. Sign-in is an MSAL redirect with PKCE; tokens live in `sessionStorage` and end with the tab (D-042).
- **One token per service:** chat uses a token for the orchestrator, the approvals screen one for proposals-api. The browser never holds a token for an agent, and the web app can't create drafts: it's on proposals-api's review list, never the draft list.
- **No hidden frames:** silent renewal uses the cached and refresh tokens only, then a redirect, so the CSP allows no frames at all (`frame-ancestors 'none'`, no `frame-src`).
- **CSP and plain text:** scripts and styles load only from the site; the page connects only to Entra and the two APIs' exact origins, written into the CSP at build time (D-042, D-046). Answers and proposal fields render as text, never HTML or Markdown, so an agent's output can't inject markup.
- **CORS is a convenience:** the orchestrator and proposals-api allow exact origins (the site and local development) for `GET`/`POST` with `Authorization` and `Content-Type`. It lets browsers call; it doesn't protect anything. The token check does.
- **The deployment token is never stored:** the deploy job signs in through GitHub OIDC, reads the token, masks it and passes it to the pinned CLI in the environment; the infra repo's `deploy-web.sh` does the same from a laptop.

## Warm-up at sign-in

- **Authenticated like a chat turn:** the web app's `POST /warm` carries the user's orchestrator token and goes through the same token check as `/chat`. The orchestrator wakes the data agent with an OBO token for the data agent (one hop), and the data agent's `POST /warm` sits behind its own token check (D-044).
- **The user's own access:** the data agent's warm-up runs the region query as the user, the same query every turn starts with, so RLS applies and a user without database access only gets a logged error type.
- **Nothing comes back:** the orchestrator answers `202 {}` at once and the data agent `204`; results and errors stay server-side, logged by type only. The other agents only get an unauthenticated card fetch, which starts their containers.
- **Not an amplifier:** each call needs a valid token, and one warm-up runs at a time per orchestrator replica; a call while one runs does nothing.

## Streaming (D-045)

- **The same token check, before the stream:** `/chat` with `Accept: text/event-stream` goes through the same middleware; a bad token is still 401/403 and a bad body 400/413, as JSON, before any event.
- **The token stays in a header:** the web app reads the stream with `fetch` and the `Authorization` header, never the browser's `EventSource`, which would put the token in the URL.
- **No new data:** `step` events carry only fixed stage names. `lead` is the data agent's reply after the shared contract's validation (at most 4,000 characters), the same text the final answer leads with; the web app shows it as text. The composed part appears only in `done`, after the number check.
- **Errors:** an `error` event carries only the messages and statuses the JSON reply would have had. A 5xx-class failure marks the request failed in traces, without content.

## Fast lane (D-047)

- **The same token checks:** a fast question arrives at `/chat` and passes the orchestrator's check like any other. The tool routes sit behind each service's own shared check: the data agent's `/tools/margin` and `/tools/margin-change` accept the orchestrator, as its A2A route does. proposals-api's `/rules/check` has its own allow-list, `RULES_CALLERS` (the orchestrator), and an orchestrator token reaches nothing else there.
- **OBO for both hops, SQL as the user:** the orchestrator exchanges the user's token for the data agent's or proposals-api's scope, and each service exchanges again for Azure SQL, where RLS filters every row. No service identity reads user data.
- **The region in the question is a filter, never authorization:**
  - the data tools set `no_access` from the regions the database shows the user;
  - `/rules/check` takes role and region from the token's groups (D-039). A region the token doesn't cover gets 200 `refusal: no_access` before any lookup, so another region's tier and price are never read. A token without a pricing role gets 403.
- **Replies are untrusted:** the orchestrator reads at most 64,000 bytes, validates the reply against the `shared` contract (no unknown fields, bounded numbers and lists), and falls back to the LLM path otherwise. Requests are capped at 4,096 bytes with no unknown fields.
- **Only clauses everyone may read:** the fixed sentences quote only `audience: all` policies (PP-02, PP-03, PP-04), so a fast answer never carries a restricted clause. Numbers come only from the tool reply, the question or a quoted clause; a test checks every sentence shape for numbers no tool gave (D-011).
- **No content in spans:** `orchestrator.fast` records the shape and why it fell back; tool calls log the service, status or error type only.
- **The warm-up's check:** `/warm` sends proposals-api a fixed rules check with the user's OBO token. It reads nothing back and stores nothing.

## Conversations

- **Ownership is structural:** turns are stored under the validated token's `oid` (PartitionKey), so a query can only read the caller's own conversations (D-041).
- **One answer for every miss:** an unknown, someone else's, malformed or expired conversation ID gets 404 `conversation not found`, which reveals nothing.
- **History only from the store:** the body accepts `question` and `conversation_id` only. A follow-up is rewritten into a standalone question, and the agents enforce RLS, group trimming and approval rules on that question as on any other.
- **What's kept:** each turn's question and answer. A conversation can be continued for 7 days; its turns stay in the table until a cleanup job exists (the data is synthetic). The orchestrator's identity holds Storage Table Data Contributor on this table only.

## Composed answers

- **The data reply is shown as written:** when a question needs the data and policy agents, the data agent's reply leads unchanged and the composer writes only the policy part (D-040).
- **Numbers come from the agents:** the composer's part may only contain numbers that appear in the replies or in what the user typed (a follow-up's rewritten question doesn't count), and only clause IDs the replies cite. Code checks this, retries once, and otherwise shows the replies side by side.
- **A refusal isn't buried:** when the data agent refuses with `no_access`, its reply answers the turn alone. The data agent sets that label in code, from the regions the question names against the regions the database shows the user (D-013).
- **Code sets the labels:** citations, `agents` and `refusal` come from the agents' replies, never from the composer.

## Telemetry

- **What is recorded:** durations, counts (rows, clauses, model calls, tokens), labels (route, agent, refusal, cold start) and error types, across one trace per chat turn (D-043).
- **What never is:** questions, answers, prompts, instructions, tool arguments or results, SQL text, SQL rows, tokens or `Authorization` headers. Agent Framework runs with sensitive data off, and a SQL compile error's text stays out of spans. Content tests in the orchestrator, data agent and policy agent, and a live query over every telemetry and log table, check this.
- **Keyless ingestion:** Application Insights accepts only Entra-authenticated telemetry; each app's managed identity holds Monitoring Metrics Publisher. The connection string alone can't send anything.
- **Trace context is correlation only:** a caller's `traceparent` joins its spans to the turn; it never grants anything.
- **Identifiers:** the user's oid appears in Table Storage query URLs (conversations live under it, D-041). It's pseudonymous, and the users are synthetic.
- **Alerts on security signals:** at least 10 rejected tokens or refusals (401/403) on a service's own routes, or SQL the guard rejected, within 30 minutes, email the owner within about 20 minutes (a 15-minute evaluation plus ingestion). A scanner's 401s on other paths of the public ingress don't count.

## Network

All apps share one Container Apps environment with peer-to-peer encryption on. Only the orchestrator and proposals-api have external ingress (people reach them; proposals-api's routes still accept only the allow-listed apps). The data, policy and action agents answer only inside the environment (404 from outside). Container Apps authenticates apps to each other but doesn't authorize them; the token checks above do.

## Deploys (D-046)

- **No stored credential:** each deployable repo signs in to Azure through GitHub OIDC as its own managed identity (`id-<prefix>-gh-<repo>`). Its one federated credential trusts only a push to that repo's `main`, with GitHub's immutable subject (the org's and the repo's numeric IDs), so a repo deleted and recreated under the same name doesn't match.
- **What each identity can touch:**
  - a service's identity: "Container Apps Contributor" on its own app, and the same role on the environment, which there grants only read, join and the name check (nothing on any app);
  - web's identity: "Contributor" on the Static Web App only, to read its deployment token;
  - no role at resource-group or subscription scope, and no role on data (SQL, Storage, AI Search, Foundry).
- **What a compromised repo could do:** change its own app, which runs as that app's own identity with its own roles. That's what a deploy is. The same role also lets it change that app's ingress and scale or delete it; web's identity can change the Static Web App's plan (billing), delete it or reset its deployment token. It can't reach another app or give its app another identity (that needs a role on the identity), and every request still passes the token checks above.
- **No install script next to web's token:** web builds in a job that can't request an Azure token and passes the site on as an artifact; the deploy job installs the pinned SWA CLI with install scripts off, so the only npm code that runs after sign-in is that CLI with its locked dependencies (it downloads and runs Microsoft's deploy client).
- **What CI can't do:**
  - get an Azure token from a branch, a pull request or a fork: the deploy job runs only on a push to `main`, and Entra refuses any other subject (AADSTS700213, shown live);
  - sign in as a test user (MFA, D-019): the gate before a deploy is the CI suite on fakes, and the smoke after it needs no user token;
  - change the infrastructure or assign a role: infra deploys only from the owner's laptop.
- **The logs are public:** tenant, subscription and client IDs, the app, resource group and site names are GitHub secrets, so GitHub masks them; the apps' hostnames and the web origin are masked with `::add-mask::` before use. Each repo's deploy logs were grepped for the real IDs: no match. The deploy action prints the environment's name and location, which aren't IDs.
- **Pinned tools:** actions by exact release tag, the Container Apps deploy action by commit SHA; gitleaks is checked against its SHA-256 in every repo's secret scan.
- **The gate tests the pushed code:** the evals gate installs the service at the pushed commit, from the caller's GitHub organization, and checks that the installed package is that commit before running the suite.

## Tests and the local issuer

`LocalIssuer` signs tokens with a key that lives only in the test process, and services trust it only when `ADAPTERS=fake`. Unit tests cover each rejection case. The live check (`evals/live/identity_hop.py`) proves the deployed path:
- A real user crosses the hop.
- A real token from an unlisted app gets 403.
- A locally signed token gets 401.
- The data-agent can't be reached from outside.

## Known limits

- There is no VNet or private endpoint (cost); every endpoint still requires an Entra token.
- OBO results aren't cached, so Entra is called once per agent call and once per SQL connection: the data agent's `margin_change` opens five connections at once, each with its own exchange.
- The agent card (`/.well-known/agent-card.json`) is served without a token, but only inside the environment (D-028).
