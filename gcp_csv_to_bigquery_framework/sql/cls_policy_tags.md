Column-level security (CLS) with BigQuery policy tags

Use policy tags for sensitive columns such as email and (in a future
version) phone, government identifiers, or financial identifiers.

Important distinction

BigQuery policy tags enforce column-level access control. A view that
simply omits email is useful data minimization, but it is not equivalent
to policy-tag CLS.

Setup outline

1.  In the Google Cloud console, open BigQuery > Governance / Taxonomies
    (Data Catalog).
2.  Create a taxonomy in the same region as the BigQuery dataset (US for
    this starter).
3.  Create a policy tag such as PII.
4.  Grant the approved PII group the Fine-Grained Reader role on that
    policy tag.
5.  Add the policy tag resource name to the email column’s BigQuery
    schema.
6.  Ensure users also have normal BigQuery dataset/table access.
7.  Test with one authorized and one unauthorized identity.

A policy tag resource name resembles:
projects/PROJECT_NUMBER/locations/us/taxonomies/TAXONOMY_ID/policyTags/POLICY_TAG_ID

Apply a policy tag to an existing column using BigQuery schema update
tooling or the BigQuery API. Keep the resource name in
environment-specific infrastructure configuration, not hardcoded in
application logic.

For this starter, the email column is intentionally not automatically
policy-tagged: the taxonomy and policy tag must exist first, and the PII
reader group must be approved. Do not deploy a guessed or placeholder
policy tag resource name.
