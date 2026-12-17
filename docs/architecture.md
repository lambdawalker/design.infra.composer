# Architecture

## 1. Intent and status

Build a composition system in which independently maintained repositories declare backend features. An application repository connects them without feature repositories importing one another.

This document records the initial discussion. **Agreed** means explicitly requested or accepted in that discussion. **Recommended** captures additional proposals to carry into design. **Open** means not decided. All Python examples here are pseudocode. The [Go implementation contract](implementation-contract.md) identifies the reference implementation and its verification evidence.

The [Go implementation](https://github.com/lambdawalker/go.infra.composer) provides the composition library, native Pulumi adapter and [teardown coordinator](teardown-and-nuke.md). Hosted configuration and control-plane delivery are tracked in the [roadmap](roadmap.md).

## 2. Independent features and contracts — agreed

Example repositories:

| Repository | Responsibility |
|---|---|
| A | Authentication feature |
| B | Email validation or cryptographic signature feature |
| C | Imports feature packages, resolves requirements, and deploys the composition |

A feature declares offerings and requirements. C passes a matching offering to a consumer. A and B understand shared contracts, not one another's implementation classes.

Recommended contract metadata:

- Stable capability identifier, such as `identity.user-store/v1`.
- Contract version/range and typed fields.
- Behavioral guarantees and required operations.
- Environment, feature-instance, tenant/account, and region constraints where relevant.
- Secret classification and ownership.
- Source location and human-readable reason for requirements.
- Whether a requirement is mandatory, optional, or has an allowed default.

Labels help select providers; labels alone do not establish interface compatibility. Contract definitions should live in a neutral shared package or schema so that neither feature must import the other.

Matching should use explicit binding first, then a unique compatible registered provider, then an enabled fallback. Missing, ambiguous, or incompatible matches are errors. Never choose an arbitrary candidate.

## 3. Separate three kinds of relationship — agreed

| Kind | Meaning | Treatment |
|---|---|---|
| Declaration reference | A feature describes another capability it will use | May point forward before resources exist |
| Deployment prerequisite | A resource must exist/be ready before another operation | Must yield an acyclic executable graph |
| Runtime dependency | Deployed services communicate or use each other's capabilities | Cycles can be intentional |

Recommended: model readiness prerequisites explicitly. Successful creation of a DNS record does not establish public DNS propagation; declare a bounded readiness check when a later step requires resolution.

Do not turn every runtime call into a deployment dependency. Conversely, prerequisites implicit in resource input references must be included in validation.

## 4. Composition lifecycle — agreed model, proposed API

```python
a = Authentication()
b = EmailValidation()
c = Application(features=[a, b])

b.inject(c.getDeclarationsForB(a))
a.inject(c.getDeclarationsForA(b))

c.deploy(environment="qa")
```

Constructors and injection collect declarations and references. They do not create cloud resources or make deployment mutations.

Recommended internal stages:

1. Collect declarations, offerings, requirements, and configuration needs.
2. Apply explicit injections and resolve compatible providers.
3. Expand permitted defaults and recursively resolve their requirements.
4. Expand feature declarations into resources, bindings, and readiness operations.
5. Validate contracts, scopes, ownership, and the resource prerequisite graph.
6. Freeze a resolved plan and produce a Pulumi preview.
7. Execute the validated deployment; verify readiness before activation.

Repeated injection into the same input should fail unless replacement is explicit. Freeze the declaration graph before execution so late mutations cannot bypass validation.

Passing real Pulumi Outputs into resource inputs preserves Pulumi dependency and secret tracking. Do not flatten unresolved outputs into ordinary strings.

Inside `pulumi up`, materialization registers desired resources and Pulumi executes the operations. If the application launches deployment itself, use an adapter such as Pulumi Automation API. Exact public method names remain open.

## 5. Cross references and creation cycles — agreed

Feature-level mutual references are allowed. Resource creation cycles are not.

Recommended decomposition:

| Declaration | Dependencies |
|---|---|
| Authentication core: user store, execution role | Shared foundation |
| Email core: challenge store, execution role | Shared foundation |
| Authentication workflow | Required core interfaces |
| Email validation workflow | Required core interfaces |
| Permissions, subscriptions, integrations | Relevant resources on both sides |

Connection methods must declare real independently managed binding resources where supported. They must not silently mutate properties owned by another Pulumi resource.

Declaring resources in phases is not the same as deploying several times. A single acyclic graph can execute in one deployment.

If two actual resources need each other's generated identifiers at creation, splitting declaration methods does not solve it. Options include an independent intermediary (queue, event bus, or configuration store), a provider-supported identifier known beforehand, or an explicit staged creation/update plan.

Do not assume deferred references, `apply`, or extra `depends_on` edges eliminate a genuine cycle. Do not use previous deployment outputs as a hidden prerequisite for fresh installation.

## 6. Validation and diagnostics — agreed

Validate the expanded resource graph before deployment mutations. Check self-cycles, two-resource cycles, and longer cycles. Topological sorting can establish a valid order; cycle/SCC analysis should produce a useful path.

Example:

```text
DEPLOYMENT BLOCKED [IC_DEPENDENCY_CYCLE]

Authentication.UserPool
  needs EmailValidation.Handler
  because: verification trigger
  declared at: authentication/resources.py:42

EmailValidation.Handler
  needs Authentication.UserPool
  because: USER_POOL_ID configuration
  declared at: email_validation/resources.py:78

Neither resource can be created first.
Suggestion: separate a binding or introduce an independent interface.
No deployment was started.
```

A self-dependency must name the exact resource and declaration and explain that it cannot require itself to exist.

Every diagnostic should include a stable code, concise explanation, affected feature/resource/input, source locations, dependency reasons, and actionable suggestions when known. State whether deployment started and what changed if failure occurs during execution.

Also diagnose:

- Missing provider and why no fallback applies.
- Ambiguous matches, listing candidates and how to select one.
- Incompatible contract version, fields, or scope.
- Invalid/cyclic defaults and their selection origin.
- Duplicate resource/property ownership.
- Missing credentials, rejected credentials, and unavailable targets distinctly.
- Unsupported active-release/configuration combinations.

Report independent failures together without flooding users with consequences of one root failure. Provide human-readable CLI output, nonzero exit status, and structured JSON diagnostics with the same information. Never include secret values.

Preflight guarantees apply only to dependencies represented in the declaration model. Arbitrary deployment hooks are outside that guarantee unless constrained and modeled. Pulumi/provider validation remains a second line of defense.

## 7. Standalone deployment and default providers — agreed

Each feature repository contains:

| Part | Responsibility |
|---|---|
| Reusable feature | Contracts, resources, outputs, and binding declarations |
| Default providers | Dependencies usable for standalone deployment |
| Standalone entry point | Composes the same feature with defaults and exports test interfaces |

Repo C uses the feature package without invoking the standalone entry point. Importing a package must not deploy anything.

A feature may supply a standalone configuration panel. Inside an application, application-owned configuration is the default and the feature panel is not deployed. Both modes use the same exposed property contracts; application integration does not require mounting feature UI or adopting a common JavaScript framework. See [Configuration and administration](configuration-and-administration.md).

Defaults are selected during composition when an input lacks a provider. A configured provider failing at runtime must not silently switch to a test substitute.

Recommended defaults:

- Prefer explicit `None`/missing detection rather than truthiness to decide whether injection was supplied.
- Identify defaults as production-capable or test-only.
- Disable test-only defaults for production unless explicitly permitted by policy.
- Recursively validate defaults; they can introduce new requirements and cycles.
- Include selected defaults and their origins in preview output.
- Use isolated names/state for standalone resources.
- Have test providers implement the same contract and expose controlled test interfaces.

Example: captured email delivery lets a test request a challenge, inspect the message, submit the code, and verify the result without deploying the complete application.

Open: which dependencies get real isolated cloud implementations, emulators, or substitutes in the first standalone profiles?

## 8. Environments — agreed

Support `dev`, `qa`, `prod`, and custom names. An environment is a deployment destination, distinct from a software release.

Each environment resolves a complete context:

- Cloud account/project, region, and credential binding.
- Pulumi backend, project, and stack identity.
- Domain, naming prefix, and resource isolation.
- Feature configuration, runtime configuration scope, and secret bindings.
- Selected and supported releases, routes, and update policies.
- Deployment history and artifact selection.

A separate stack name does not prevent collisions in explicitly assigned cloud names. Validate account/region/names and cross-environment references.

Show application, environment, account, region, stack/backend, and domains before deployment. Production must not silently fall back to development credentials or settings. Explicitly shared credential bindings are allowed.

Recommended: expose deploy scopes for control plane, selected features, or the complete application, while validating prerequisites and ownership across scopes.

Open: one application stack versus multiple coordinated stacks. Repository boundaries do not require stack boundaries. StackReference reads outputs; it does not deploy the source stack. Multi-stack deployment needs explicit orchestration.

### Deployment domain settings

The shared index and every environment have a **Domain** section in Settings.
**Edit domain settings** opens the deployment-wide **Enable custom domain**
checkbox and the DNS settings. An optional Composer domain starts off. In
that state the standard index uses its generated HTTPS endpoint. A manifest that sets `DeploymentDomain`
shows the checkbox checked and read-only because the project requires a domain.
When enabled, the section shows the shared base domain and the selected stack's
derived hostname.

Saving updates the desired deployment domain. Preview shows the DNS and TLS
changes for each stack and apply reconciles them. The broader interface rule
also covers options selected from manifests and other configuration sources.
See [deployment wizard option visibility](configuration-and-administration.md#deployment-wizard-option-visibility--agreed).

### Primary environment and short hostnames

In the Go wizard, a named deployment can give one environment an additional hostname. For example, a project that allows production can serve the same API at both `prod.<domain>` and `<domain>`. Clients using discovery keep the environment URL even if the base domain moves later.

The deployment owns the choice. In **Settings → Domain → Edit domain settings**, select **Primary environment**. The default is **None**. The wizard previews both names and asks you to type the deployment name when changing or clearing the selection. It saves one optional `PrimaryEnvironment` in `~/.infra-composer/<deployment>/domain.json`. Saving changes the desired configuration. The environment stacks apply it on deployment.

#### Hostname contract

For named deployments with a shared index and `DeploymentDomain` enabled, the manifest can opt in with `"EnvironmentHostnames": true`. Assign a distinct base domain to each deployment using short hostnames. Otherwise two deployments with a `dev` environment would both claim `dev.<domain>`.

| Stack | Pulumi `deploymentHostname` | Pulumi `deploymentPrimaryHostname` | Composed input `environmentDomain` |
|---|---|---|---|
| Shared index | `index-<deployment-slug>.<domain>` | Omitted | Inapplicable |
| Environment with short hostnames disabled | `env-<environment>-<deployment-slug>.<domain>` | Omitted | Unavailable |
| Ordinary environment with short hostnames | `<environment>.<domain>` | Empty string | `<environment>.<domain>` |
| Primary environment with short hostnames | `<environment>.<domain>` | `<domain>` | `<domain>` |

With short hostnames enabled, environment names cannot end in a hyphen. Selecting **None** leaves `deploymentPrimaryHostname` empty for every environment. The shared `deploymentDomain` input and the wizard’s `ic:domain` tag always use the configured base domain. The project must explicitly allow `prod` or `production` with `AllowProduction`. Selecting a primary leaves that policy in force.

The consumer’s Pulumi program provisions DNS, TLS and a mapping to the same service for each hostname. It must release the previous base mapping when `deploymentPrimaryHostname` becomes empty. Publish the prefixed URL to discovery. The [email verification host](https://github.com/lambdawalker/go.apexfission.aws.email-verification/blob/6ae170a9295fc2dfa0ebd111e18e2946a00c0cd1/docs/design/deployment-wizard.md#android-demo-endpoint) maps both names to one API stage. Its [sender template](https://github.com/lambdawalker/go.apexfission.aws.email-verification/blob/6ae170a9295fc2dfa0ebd111e18e2946a00c0cd1/deploy.json) appends `environmentDomain` to a mailbox name such as `verify` and preserves an explicit full address.

#### Moving the base domain

1. Save the new selection and refresh each affected CI environment’s copy of the domain record. Review DNS, certificate and sender changes in the previews. Switching from the original naming scheme can replace existing hostnames and certificates.
2. Redeploy the former primary first. Verify that it has released the base hostname and still serves its own hostname. When clearing the selection, stop here.
3. Deploy the new primary. Check HTTPS on both names, the environment URL in discovery and any sender identity that needs verification. Allow for a gap in base-domain service between deployments.

See the [wizard contract](https://github.com/lambdawalker/go.infra.composer/blob/d0df070ff76bee612105d64399f50b25fd34624a/deploycli/README.md#primary-environment-and-short-hostnames), [hostname tests](https://github.com/lambdawalker/go.infra.composer/blob/d0df070ff76bee612105d64399f50b25fd34624a/deploycli/cmd/infra-deploy/deployment_domain_test.go) and [Pulumi tests for Cloudflare and Route 53](https://github.com/lambdawalker/go.apexfission.aws.email-verification/blob/6ae170a9295fc2dfa0ebd111e18e2946a00c0cd1/infrastructure/internal/teststack/mobile_test.go).

### Global report scope

In the Go wizard, one deployment group consists of a named deployment’s shared index and its environments. Two deployments of the same repository can both have a `dev` environment. Each wizard shows only the group named in its report header.

The wizard resolves the checkout’s selection or explicit `--project` choice and checks the deployment name, repository and Pulumi projects against the registry. It reads only that group’s records. Until a deployment is verified, the report contains no stacks and runs no endpoint checks.

The stack list, **Needs attention**, automatic and manual probes, and HTML export share this scope. A saved report download must match the active deployment, the index or environment, and the recorded attempt. When the selection changes, the browser clears the previous rows and ignores outstanding responses for the old group.

The Go tests cover [deployment selection and live checks](https://github.com/lambdawalker/go.infra.composer/blob/35a1323165668db42968dd50f352d02f6b6a658d/deploycli/cmd/infra-deploy/global_report_test.go) and [saved report downloads](https://github.com/lambdawalker/go.infra.composer/blob/35a1323165668db42968dd50f352d02f6b6a658d/deploycli/internal/wizardweb/global_report_test.go).

### Local web wizard ports

The Go wizard reserves one loopback port per repository for each local user. It reads `Repository` from `deploy.json` and stores the lowercase `owner/repository` key in `~/.infra-composer/.ports/index.yaml`. All checkouts, named deployments and environments of that repository share the reservation. Other applications can still use an idle port.

| When | Wizard behavior |
|---|---|
| First default browser launch | Bind the first available, unreserved port on `127.0.0.1` in the configured range (18400–18999 by default). A file lock covers reading the registry, binding the socket and saving the assignment atomically. |
| A later launch needs a port | Try the repository’s saved port first. Skip ports assigned to other repositories, even when their wizards are offline. If the range is exhausted, stop and report the conflict. |
| The user repeats a default browser launch in the same checkout | Ask the running wizard to reopen its browser. Launching from another checkout or adding options such as `--no-open` starts a separate session. |
| A new session finds the saved port busy | Warn the user, use a temporary port for this session and retry the saved port on the next launch. |

Each new session gets a fresh private URL. The running instance records under `~/.infra-composer/_wizards/` contain no session token. Normal shutdown removes the instance record and preserves the port reservation.

Use `--server --wizard-port N` for one session, `--server --reserve-port N` to save a new assignment after a successful bind, or `--release-port` to release an idle reservation. An explicit port must be in the range 1024–65535, available and free of other repositories’ reservations. See the [Go wizard guide](https://github.com/lambdawalker/go.infra.composer/blob/69a8950c84529a4455099416d9119fc41448f873/deploycli/README.md#browser-ports) and [port allocation tests](https://github.com/lambdawalker/go.infra.composer/blob/69a8950c84529a4455099416d9119fc41448f873/deploycli/cmd/infra-deploy/wizard_ports_test.go).

## 9. Encrypted deployment memory — agreed

The deployment app remembers tokens, usernames/passwords where required, region, environment, domains, and other selections. Ask only for missing, changed, or expired information.

Features declare configuration needs with type, description, secret classification, scope, validation, and optional defaults. C deduplicates compatible shared requirements; conflicts are errors.

| Scope | Examples |
|---|---|
| Account | Cloudflare token, AWS profile/account |
| Application | Domain, state backend |
| Environment | Region, prefix, environment-specific secret bindings |
| Feature instance | Sender address or dedicated credentials |

Recommended vault behavior:

- Encrypt persisted configuration and secrets with a maintained authenticated-encryption implementation.
- Keep the unlocking key separate from ciphertext; support OS credential-manager and passphrase-based unlocking.
- Use a maintained password KDF, random salts/nonces, versioned format, and authenticated metadata where appropriate.
- Use restrictive file permissions, atomic writes, and concurrency control.
- Unlock once per session; mask secrets in summaries and redact logs/errors.
- Support update, forget, rotation, encrypted backup/export, import, and recovery procedures.
- Never persist plaintext secrets in Git, manifests, shell history, or CLI arguments.
- Pass secrets to Pulumi as secrets so downstream configuration/state remains protected.
- Detect credential failure separately from network/service failure; avoid unnecessary credential replacement prompts.

For AWS SSO, remember profile/account/region selections and let supported AWS tooling manage sessions, renewal, and login. Do not collect the AWS login password as the normal authentication mechanism.

Local memory is not the shared deployment record. CI and other developers need independently authorized secret sources and durable nonsecret manifests. Prefer workload identity/OIDC for CI where supported.

Open: initial vault backend, cross-machine sharing, recovery model, and headless unlock source. A lost passphrase has no recovery unless an explicit recovery mechanism was configured.

## 10. Admin and index control plane — agreed

| Host | Responsibility |
|---|---|
| `admin.domain.com` | Runtime settings, environments/releases, routing, and update policies |
| `index.domain.com` | Human directory and machine-readable environment/version discovery |

The hostname spellings are normalized from the discussion. These sites have deployment and versioning independent of feature releases. Their public contracts need compatibility independent of UI implementation versions.

Discovery returns only intended public metadata. Clients select an environment and compatible API major; never silently switch QA to production or v1 to v2. Endpoints may point directly to versioned integrations rather than proxying every call through the index.

Configuration ownership is application-controlled by default. Features expose configurable properties and artifact consumers; the application binds sources, initial/default values, read/write operations, and permissions. Optional standalone feature panels are suppressed when the application takes ownership. A shared frontend module framework is not a requirement of this design.

The agreed source-selection priority is security, provider guidance, then cost, after functional constraints are met. This supersedes a blanket environment-variable preference. [Configuration and administration](configuration-and-administration.md) defines these rules and AWS examples.

The dashboard has separate **Application settings** (feature/business behavior) and **Artifact settings** (infrastructure, execution and source bindings). Application editors and infrastructure operators have separate backend-enforced permissions. Category does not imply safety: security-sensitive application properties still require explicit safeguards. See the [dashboard classification rules](configuration-and-administration.md).

Recommended control-plane behavior:

- The application decides the UI for feature-declared properties. Schema-generated controls are an option; mounting feature UI is not required.
- Record sensitivity separately from application mechanism: cached runtime reads, artifact configuration rollouts, and managed-resource updates.
- Validate runtime updates against affected active releases before publishing.
- Store revisions, attribution, timestamps, and change history; support rollback where valid.
- Pulumi owns infrastructure/bootstrap defaults; live configuration has one declared authoritative owner. The deployment adapter and configuration manager coordinate updates so a later deployment does not reset administrator changes.
- Define refresh/consistency behavior; a published value is not instantly applied to every warm process. Environment-backed Lambda updates require new published versions and deliberate alias activation; AppConfig is a reader source, not a universal AWS resource controller.
- Specify whether a setting affects all releases or a selected release.
- Secret controls accept replacement values without returning existing values.
- CLI/admin share validation and deployment logic.
- Admin submits durable jobs to a worker; browser closure does not cancel execution.
- Keep deployment privilege in the worker rather than in browser code.
- Use environment-scoped permissions, audit records, and an independent bootstrap/recovery path.
- Cache discovery with bounded staleness; retain reachable update/recovery endpoints during lockdown.

Open: one admin site managing all environments with scoped permissions versus separate control planes, and which discovery metadata should be public.

## 11. Ownership, persistence, and deployment consistency — recommended

Every resource and configurable property has one owner and a lifecycle classification:

- Application/shared foundation.
- Environment-scoped shared resource.
- Feature-instance resource.
- Release-specific resource.
- Explicitly external resource, referenced but not managed.

Define deletion/retention policy and ownership of connections separately. Retiring a release must not delete a shared database or an external resource.

| Store | Contents |
|---|---|
| Git repository | Code, contracts, schemas, design, nonsecret desired manifests |
| Local encrypted vault | Developer preferences and authorized credential material/references |
| Pulumi backend | Resource state, locks, and infrastructure history |
| Artifact store | Immutable release artifacts and hashes |
| Shared control-plane store | Release inventory, desired/observed activation, discovery, update policies, configuration revisions, and job history |
| Managed secret store | Runtime and CI secrets/references with scoped access |

Adopt one authority per field rather than letting Git, Pulumi, and admin overwrite one another. Use a generation/revision with optimistic concurrency for administrative edits. Publish a consistent discovery snapshot only after target readiness; partial failure must not advertise an unavailable release.

Pulumi locking protects a stack. Cross-stack deployment, activation, and retirement require application-level coordination and durable checkpoints. Retry safe steps idempotently and distinguish desired state from observed state.

All-environment destruction is a separate, explicitly authorized lifecycle. Attempt environment targets before shared admin/index; preserve inventories across missing stacks; verify outcomes independently; and gate recovery-state/key deletion on successful primary cleanup. Full and remaining-only checks are non-destructive. See [teardown and nuke](teardown-and-nuke.md) for the agreed rules, Go implementation evidence, commands and coordination limits. Feature modules remain independent of application-wide teardown ownership.

## 12. Approaches considered

| Approach | Tradeoff | Direction |
|---|---|---|
| Feature repositories import each other | Simple initially; tightly couples implementations and creates import cycles | Rejected by the requested independence |
| Match cloud tags/labels alone | Easy discovery; insufficient contract/type/ownership guarantees | Use labels only as selection metadata |
| C composes declarations through contracts | Requires resolver and diagnostics; supports independent features and standalone defaults | Agreed direction |
| One stack for composed components | One resource graph and preview; shared deployment boundary | Open |
| Separate stacks per lifecycle boundary | Independent operations; explicit orchestration and output compatibility required | Open |

## 13. References

These describe underlying mechanisms, not an existing infra.composer implementation.

- [Pulumi components](https://www.pulumi.com/docs/iac/concepts/components/)
- [Pulumi inputs and outputs](https://www.pulumi.com/docs/iac/concepts/inputs-outputs/)
- [Pulumi explicit dependencies](https://www.pulumi.com/docs/iac/concepts/resources/options/dependson/)
- [Pulumi stack organization](https://www.pulumi.com/docs/iac/guides/basics/organizing-projects-stacks/)
- [Pulumi secret handling](https://www.pulumi.com/docs/iac/concepts/secrets/)
- [AWS CLI SSO configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)

## Resource ownership

Apply the [resource ownership standard](resource-ownership.md) to tags, mutable descriptions and metadata-only inventory, including shared resources and provider limitations. Existing resource identifiers are preserved.
