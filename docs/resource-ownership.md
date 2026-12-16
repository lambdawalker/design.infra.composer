# Resource ownership, tags and visible labels

Every deployment supplies nonsecret application, environment, domain and deployment identifiers. Features supply a stable feature identifier and each resource's logical component name. Environment-scoped resources use their selected environment; shared admin/index and state resources use `shared`, never an arbitrary environment that happens to deploy them first.

## Required Pulumi component hierarchy

Every Composer project must register one stable top-level Pulumi component
per feature instance and one per application, including demo and test hosts.
The application and the features it consumes are siblings in the environment
stack. The shared index owns a separate top-level component in its own stack.
This requirement also applies to custom index programs.

Each managed resource must descend from its owning component through explicit
parent links. Subcomponents may group related resources. A feature resource
created by host code still belongs to the feature. Use dependencies and
outputs for references across groups. Tags and presentation hints cannot
replace these parent links. Pulumi's internal stack and provider registrations
are outside the ownership hierarchy.

Verify the parent chains in preview and deployed inventory. The artifact tree
and topology must preserve the same ownership boundaries. When moving existing
resources, retain prior identities with aliases, keep protection settings and
inspect the preview for unintended replacements before applying.

## Canonical tags

| Key | Example | Owner |
|---|---|---|
| ic:application | attestra | Application |
| ic:environment | dev or shared | Application |
| ic:domain | attestrabond.com | Application |
| ic:owner | go.apexfission.aws.auth | Creating repository declared by the host or feature |
| ic:feature | authentication or email-verification | Feature scope |
| ic:component | email-signup | Resource declaration |
| ic:deployment | attestra-dev | Deployment |
| ic:managed-by | infra-composer | Framework |

The application chooses an explicit hostname for domain; do not infer a registrable root domain by removing labels. It may use a common base domain or the deployed hostname. The identifier is not a URL and contains no credentials, paths or query parameters. Deployment identifiers remain stable across code releases; versions and revisions belong in deployment records. Tag values must contain no credentials or personal data.

Canonical keys cannot be overridden by a feature or by unrelated provider defaults. Preserve unrelated tags supplied by the resource declaration. Before applying labels to existing IaC resources, reconcile out-of-band operator tags into the desired configuration or configure AWS provider ignoreTags for agreed operator-owned keys/prefixes; the generic native transformation does not fetch them from AWS. CLI bootstrap labeling reads and merges actual existing tags. Conflicting ownership requires an explicit adoption/migration, not silent reassignment. Tags identify ownership but do not themselves grant permissions or authorize destruction.

## Descriptions and physical names

Use the native description or comment for a concise explanation of the resource’s purpose. For example, a shared HTTP API can use `Exposes the shared environment directory over HTTPS.` Store the configured domain, environment and repository owner separately in the canonical tags. Preserve existing purpose text and unrelated tags. Replace a legacy ownership-only description when a reviewed declaration supplies the purpose. Respect service-specific length limits and immutable fields.

The reference AWS adapter uses the following mutable-field allowlist. Limits count Unicode code points. A port adding a resource must verify the provider schema and update behavior before extending the list.

| AWS resource | Field | Limit |
|---|---|---:|
| Lambda function | description | 256 |
| HTTP API or stage | description | 1024 |
| IAM role | description | 1000 |
| Secrets Manager secret | description | 2048 |
| KMS key | description | 8192 |
| EventBridge rule | description | 512 |
| CloudWatch metric alarm | alarmDescription | 1024 |
| CloudFront distribution | comment | 128 |
| Route 53 hosted zone | comment | 256 |

Existing physical names, ARNs, Pulumi names/parents and dependencies must remain unchanged. A separate migration is required before changing identifiers that might replace resources.

## Capability and inventory rules

Tag support must be established for the specific AWS resource/provider schema, not assumed from its service or parent. Apply tags directly to supported resources; do not rely on universal inheritance. Examples include Lambda functions, HTTP APIs/stages, DynamoDB tables, S3 buckets, SQS queues, Cognito pools, IAM roles/policies, secrets, EventBridge rules, ACM certificates and CloudFront distributions.

HTTP API routes/integrations, Cognito clients, inline IAM policies, secret versions and individual Route 53 records need their own inventory rows and parent references. AWS supports SES identity tags via SESv2, but the current legacy Pulumi SES domain-identity/DKIM adapter does not expose tags. Record that provider limitation as inventory-only; do not replace a live identity merely to change adapters. IAM attachments, certificate-validation helpers and S3 bucket configuration resources also remain visible in inventory even if they cannot be tagged directly.

Give inventory-only children declared ownership and a parent where the relationship is known. In report JSON, the keys are `ownershipDomain`, `ownershipEnvironment` and `owner`. They are optional for legacy data and unknown attribution. `ownershipTagsRecorded: true` means the Pulumi reader found all three values in the resource output tags it processed. Those outputs can come from a state export or a preview. The flag alone establishes neither live AWS presence nor tagging support. The separate native inventory records support as `tagging`. For the shared index, apply environment `shared` to supported resources such as the HTTP API and stage, and retain routes and integrations as children. Keep `ic:feature` independent of repository ownership.

Export `resourceInventory` for every owned native resource with type, logical name, Pulumi URN, provider ID, ownership labels, tagging coverage, description field and parent identifier/URN where applicable. Keep identifier outputs deferred during preview. Never serialize constructor arguments, environment variables, secret values, policies or document contents into this inventory. Explicit external references, such as a reused account-wide GitHub OIDC provider or operator-selected KMS key, are not implicitly application-owned and must not be relabeled.

Adapters must have mock coverage proving every registered native resource appears in inventory, supported resources receive canonical tags, and child resources retain parent references. Tagging exceptions must be reported rather than presented as successful AWS tags. Inventory helps discovery and maintenance; it is not permission to delete resources.

## Implementation and rollout

The [earlier core snapshot at `ac36fd3`](https://github.com/lambdawalker/go.infra.composer/blob/ac36fd3f954b6a499f99e5fe63288e2d10d8c87a/ownership/metadata.go) encoded ownership in descriptions. The [v0.1.0 candidate](https://github.com/lambdawalker/go.infra.composer/tree/96d18fe01e175284ab060ed145916128b608ba91) keeps descriptions for purpose, records ownership through tags and supplies the deployment’s three ownership tags through the wizard’s default AWS provider.

| Layer | Implemented behavior |
|---|---|
| [Current Go metadata](https://github.com/lambdawalker/go.infra.composer/blob/96d18fe01e175284ab060ed145916128b608ba91/ownership/metadata.go) | Seven base tags plus `ic:owner` when the caller supplies a repository identifier such as `go.attestra.aws`. Omitting owner leaves that tag unset. `Description` preserves the supplied purpose and rejects a value longer than the native limit. |
| [Native Pulumi adapter](https://github.com/lambdawalker/go.infra.composer/blob/96d18fe01e175284ab060ed145916128b608ba91/adapters/pulumi/awslabels/labels.go) | Install or derive a scope and pass `awslabels.Option(ctx)` to each owned native constructor, including those using an aliased provider. Typed provider arguments determine tag support. The mutable-field allowlist controls descriptions and uses the logical name when the purpose is empty. Export the returned tracker for registration coverage. |
| [Named-deployment wizard](https://github.com/lambdawalker/go.infra.composer/blob/96d18fe01e175284ab060ed145916128b608ba91/deploycli/cmd/infra-deploy/deployment_domain.go) | Configures the default AWS provider with `ic:owner`, `ic:environment` and the saved base domain when available. The owner is `github.com/<org>/<repo>` from the manifest for environment and custom-index stacks. The standard index uses `github.com/lambdawalker/go.infra.composer`. The index environment is `shared`. Resource-specific overrides and explicit providers need their own review. |
| [Wizard-managed state bucket](https://github.com/lambdawalker/go.infra.composer/blob/96d18fe01e175284ab060ed145916128b608ba91/deploycli/cmd/infra-deploy/metadata.go) | Bootstrap reads and merges the bucket’s existing tags under the expected AWS account, rejects conflicting ownership and uses environment `shared` and the manifest repository owner. This can occur during setup or preview, before any feature apply. |

Changing the [primary environment](architecture.md#primary-environment-and-short-hostnames) leaves the base domain and the wizard’s `ic:domain` value unchanged. If you correct the base domain itself, retry the same named deployment. The [updated wizard](https://github.com/lambdawalker/go.infra.composer/blob/d0df070ff76bee612105d64399f50b25fd34624a/deploycli/cmd/infra-deploy/metadata.go) can replace an existing state bucket’s domain tag only when its bootstrap receipt matches the bucket, account and region and its original ownership tags match the repository, project, environment and Composer management metadata. [Missing or conflicting evidence](https://github.com/lambdawalker/go.infra.composer/blob/d0df070ff76bee612105d64399f50b25fd34624a/deploycli/cmd/infra-deploy/metadata_test.go) blocks the change.

Changes to Pulumi-managed tags reach existing resources through a reviewed apply. To verify cloud values, read tags back from the resource itself. An SDK registration, configured default, preview or local report supplies a different kind of evidence. Attestra’s separately managed IAM role and state buckets are host-specific examples. A reused account-wide OIDC provider or external KMS key requires independent adoption.

## Provider references

- [AWS tagging practices](https://docs.aws.amazon.com/tag-editor/latest/userguide/best-practices-and-strats.html)
- [API Gateway taggable resources](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-tagging-supported-resources.html)
- [Cognito tagging](https://docs.aws.amazon.com/cognito/latest/developerguide/tagging.html)
- [IAM role description constraints](https://docs.aws.amazon.com/IAM/latest/APIReference/API_UpdateRoleDescription.html)
- [Route 53 tagging](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/tagging-resources.html)
- [SESv2 identities](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateEmailIdentity.html)
