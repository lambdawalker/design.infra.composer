# infra.composer

Compose independently maintained backend features through declared contracts, dependency injection, and Pulumi deployments.

**Implementing Composer in another language?** Start with the [portable implementation contract](docs/implementation-contract.md), then run the examples in the [conformance kit](conformance/README.md). The contract covers the planner, execution boundary, configuration, approvals, ownership, inventory and teardown. The [artifact report protocol](docs/artifact-reports.md) defines how independently produced reports can be exchanged.

## Which revision to use

| What you are checking | Implementation and evidence |
|---|---|
| Go v0.1.0 release candidate | The [reconciled commit `96d18fe01e17`](https://github.com/lambdawalker/go.infra.composer/commit/96d18fe01e175284ab060ed145916128b608ba91) on `main` is the selected source revision. To pin the root from a consumer module, run `go get github.com/lambdawalker/go.infra.composer@96d18fe01e17`. Publication of the root tag is pending. |
| Modules at this revision | The [core](https://github.com/lambdawalker/go.infra.composer/tree/96d18fe01e175284ab060ed145916128b608ba91), [native Pulumi adapter](https://github.com/lambdawalker/go.infra.composer/tree/96d18fe01e175284ab060ed145916128b608ba91/adapters/pulumi), [AWS discovery adapter](https://github.com/lambdawalker/go.infra.composer/tree/96d18fe01e175284ab060ed145916128b608ba91/adapters/awsdiscovery), [deployment wizard](https://github.com/lambdawalker/go.infra.composer/blob/96d18fe01e175284ab060ed145916128b608ba91/deploycli/README.md) and [standard shared index](https://github.com/lambdawalker/go.infra.composer/tree/96d18fe01e175284ab060ed145916128b608ba91/standardindex) share one source revision. Each nested Go module has its own version. The [wizard’s module file](https://github.com/lambdawalker/go.infra.composer/blob/96d18fe01e175284ab060ed145916128b608ba91/deploycli/go.mod) pins its dependencies. |
| Greeting test feature | The [wizard manifest](https://github.com/lambdawalker/go.apexfission.aws.test-feature/blob/f0f9b36d962a2ed5982782159b7bf53f66b247c0/tools/deploy/go.mod) pins the CLI, core and standard index to [Composer `35a132316566`](https://github.com/lambdawalker/go.infra.composer/commit/35a1323165668db42968dd50f352d02f6b6a658d). The wizard uses [persistent ports](docs/architecture.md#local-web-wizard-ports) and [limits the Global report to the active deployment](docs/architecture.md#global-report-scope). The [greeting infrastructure](https://github.com/lambdawalker/go.apexfission.aws.test-feature/blob/f0f9b36d962a2ed5982782159b7bf53f66b247c0/infrastructure/go.mod) uses the same core and index. |
| Primary environment and short hostnames | The [email verification test host](https://github.com/lambdawalker/go.apexfission.aws.email-verification/blob/6ae170a9295fc2dfa0ebd111e18e2946a00c0cd1/tools/deploy/go.mod) pins the CLI to [Composer `d0df070ff76b`](https://github.com/lambdawalker/go.infra.composer/commit/d0df070ff76bee612105d64399f50b25fd34624a). It shows how [one environment can also serve the base domain](docs/architecture.md#primary-environment-and-short-hostnames) while discovery keeps the environment hostname. The greeting feature still uses deployment-specific hostnames. |

[Try the hostname and sender preview](https://lambdawalker.github.io/go.infra.composer/#domains) to compare primary environments without deploying resources.

Hosted configuration writers, release orchestration and client rollout policies are product design goals. The [roadmap](docs/roadmap.md#deployment-recovery-acceptance-cases) identifies the deployment recovery cases exercised by the wizard.

## Design record

- [Architecture](docs/architecture.md): feature composition, declarations, dependency validation, standalone providers, environments, credential memory, and control plane.
- [Configuration and administration](docs/configuration-and-administration.md): property contracts, optional standalone panels, source selection, secure readers, and managed-resource updates.
- [Releases and clients](docs/releases-and-clients.md): concurrent releases, compatibility, routing, client lockdown, and scheduled retirement.
- [Teardown and nuke](docs/teardown-and-nuke.md): all-environment destruction, shared admin/index ordering, persistent reporting, recovery-state/key safeguards, and full/remaining-only checks.
- [Attestra artifact inventory and configuration plan](docs/examples/attestra-configuration-plan.md): source-reviewed application of the configuration rules to Go/AWS authentication, storage, identity, messaging, and operations.
- [Artifact configuration-panel catalog](docs/examples/configuration-panel-catalog.md): all 16 artifact types, including application/artifact settings, custom-panel adapters, permissions, change jobs, ownership and recovery.
- [Implementation roadmap](docs/roadmap.md): additional recommendations, acceptance criteria, unresolved choices, and suggested delivery order.

The documents preserve the conclusions of the initial design discussion. **Agreed** identifies explicit requirements; **recommended** identifies proposed additions; **open** identifies decisions still needed. Inclusion of a recommendation does not mean its detailed implementation was approved.

## Central idea

```python
# Proposed API: declarations only until deploy/materialization.
a = Authentication()
b = EmailValidation()
c = Application(features=[a, b])

b.inject(c.getDeclarationsForB(a))
a.inject(c.getDeclarationsForA(b))

c.deploy(environment="dev")
```

Features A and B do not import each other. Application C selects providers and adapts their contracts. Mutual runtime relationships are permitted; circular resource creation prerequisites are rejected before deployment.

Each feature also has a standalone deployment entry point with permitted default providers, enabling independent input/output testing.

## Scope

The design covers feature infrastructure, dev/QA/prod/custom environments, encrypted deployment memory, retained backend releases, client discovery/update policies, and independently deployed admin/index sites.

This repository stores design, contracts, schemas, and eventually code. Credentials, runtime configuration values, live deployment records, and Pulumi state belong in their designated protected stores, not in source control.

## Resource ownership

Apply the [resource ownership standard](docs/resource-ownership.md) to tags, mutable descriptions and metadata-only inventory, including shared resources and provider limitations. Existing resource identifiers are preserved.
