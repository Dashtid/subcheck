# subcheck

[![PyPI](https://img.shields.io/pypi/v/subcheck)](https://pypi.org/project/subcheck/)
[![CI](https://github.com/Dashtid/subcheck/actions/workflows/ci.yml/badge.svg)](https://github.com/Dashtid/subcheck/actions/workflows/ci.yml)
[![Python](https://img.shields.io/pypi/pyversions/subcheck)](https://pypi.org/project/subcheck/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Stops a GitHub Actions job whose cloud sign-in token is not the one you expect.

A GitHub Actions job can sign in to AWS, Azure or Google Cloud with a short-lived OIDC token instead
of a stored secret. The cloud's trust policy decides which tokens get in, and a policy that is too
loose lets in the wrong branch, workflow or trigger. subcheck reads the token inside the job,
compares its claims with the ones you list in a small policy file, and fails the job when they
differ. Run it before the step that signs in to the cloud.

It catches a job wired to the wrong branch or trigger. It does not read the cloud's trust policy, and
someone who can edit the workflow can remove the step, so the trust policy still has to be tight.

In this run a pull request started the job, and two claims stop it: `sub` says `pull_request`, and
`environment`, which the policy requires, is missing:

```text
$ subcheck --claims examples/claims-pull-request.json --policy examples/policy.json
OIDC claim inspection: FAIL  (5 pass, 1 fail, 1 missing)

  [+] iss                 high    claim 'iss' satisfies equals 'https://token.actions.githubusercontent.com'
  [+] aud                 high    claim 'aud' satisfies equals 'sts.amazonaws.com'
  [+] repository          high    claim 'repository' satisfies equals 'acme/payments-api'
  [+] repository_owner    high    claim 'repository_owner' satisfies equals 'acme'
  [-] sub                 high    claim 'sub'='repo:acme/payments-api:pull_request' does not satisfy matches /^repo:acme/payments-api:(ref:refs/heads/main|environment:production|ref:refs/tags/v[0-9].*)$/
  [!] environment         medium  claim 'environment' is required but absent
  [+] runner_environment  medium  claim 'runner_environment' satisfies equals 'github-hosted'

Notes:
  [i] sub is pinned by name; when this repo adopts the immutable format the sub becomes 'owner@id/repo@id:...' and this pattern stops matching - pin repository_id / repository_owner_id to stay durable. Adoption is automatic for repos created, renamed, or transferred after 2026-07-15, but any repo can be switched on sooner via the org-level or repo-level immutable-subject setting, so do not infer the format from the repo's age.
```

The exit code is non-zero when a claim fails or a required one is missing, so the command works as a
gate in a CI step. Notes never change the result.

> **Finished.** 0.5.3 is the final release. It stays on [PyPI](https://pypi.org/project/subcheck/),
> and the Action keeps working at the commit pinned [below](#in-a-workflow). Two known bugs stay
> open, and both stop the job rather than let it through; [BACKLOG.md](BACKLOG.md) describes them.

## Why

The cloud checks the token's claims, above all `sub`, which looks like
`repo:org/repo:ref:refs/heads/main`, `repo:org/repo:environment:production` or
`repo:org/repo:pull_request`. The classic mistake is a trust policy that accepts a wildcard, such as
`repo:org/*`, or checks nothing beyond the audience (`aud`). Either one lets a job you never meant
to trust assume a privileged role.

> **Who can mint a token you did not mean to trust.** Not a fork's pull request: for `pull_request`
> runs from a fork GitHub downgrades `id-token: write` and does not inject
> `ACTIONS_ID_TOKEN_REQUEST_TOKEN`, so a fork cannot obtain a token for the upstream repo, unless a
> private or internal repository has "Send write tokens to workflows from pull requests" switched on.
> These can: anyone who can push or create a branch (a wildcard `sub` then covers that branch), a
> `pull_request_target` or `workflow_run` job that checks out untrusted code, and a compromised
> third-party action inside a job that is already trusted.

subcheck needs no cloud account and no network access of its own. Its sibling
[subvectors](https://github.com/Dashtid/subvectors) covers the cloud side: test cases for the
scanners that judge the cloud's rules.

## Install

```bash
pip install subcheck
# or from a clone:
pip install -e ".[dev]"
```

Needs Python 3.10 or newer.

Or skip installing entirely and use the GitHub Action — see [In a workflow](#in-a-workflow).

## Usage

Decode a token (claims only):

```bash
subcheck --token "$TOKEN"      # or: --token -   (read the JWT from stdin)
```

Validate against a policy and gate on the result:

```bash
subcheck --token "$TOKEN" --policy .github/oidc-policy.yaml
echo $?
```

| code | meaning |
|------|---------|
| `0`  | every rule passed |
| `1`  | at least one claim FAILed or was required-but-MISSING - the gate caught something |
| `2`  | bad input: the token, the claims file or the policy could not be read as what it claims to be |

Only an *absent* `--policy` means decode-only. An empty one (`--policy ""`, which is what an unset
variable turns into) exits `2`, and so does the Action when its `policy` input is empty. A gate that
has lost its policy path therefore fails instead of only decoding the token.

Inputs (choose one): `--token <jwt>` (`-` for stdin), `--token-file <path>`, or
`--claims <decoded-claims.json>`. Output: `--format text` (default) or `json`.

> Prefer `--token -` (stdin) or `--token-file` over passing the JWT as an argument — a token on the
> command line leaks into the process list and shell history.
>
> **Scope:** this **decodes** the token payload for inspection; it does **not verify the
> signature**. The cloud provider checks it against GitHub's public keys (JWKS) when the job assumes
> the role. Use subcheck to catch a misconfigured job early, not as an authentication control.

## Policy

YAML or JSON. `issuer`/`audience` are shortcuts for the `iss`/`aud` claims, and each takes a single
string - quote one that YAML would read as a number or a boolean (`audience: '12345'`). Everything
else lives under `claims`. Each claim takes one or more of `equals`, `in` (list), `matches`
(regex), `glob`, and `required` (default `true`).

```yaml
issuer: https://token.actions.githubusercontent.com
audience: sts.amazonaws.com
claims:
  repository:
    equals: acme/payments-api
  sub:
    matches: '^repo:acme/payments-api:(ref:refs/heads/main|environment:production)$'
  runner_environment:
    equals: github-hosted        # reject self-hosted runners (see note below)
  environment:
    equals: production
    required: true
```

Shorthand: a bare string means `equals`, a list means `in`:

```yaml
claims:
  repository_owner: acme
  ref: [refs/heads/main, refs/heads/release]
```

A policy that would check less than it says is refused (exit `2`): an operator without a value, a
pattern that every value matches, or a key written twice.

<details>
<summary>The exact rules</summary>

**Every operator needs a value, and every rule needs an operator unless it asks only for presence
with `required: true`.** `equals:` with nothing after it is YAML for `null`, and a null operator is
rejected as a bad policy (exit `2`) rather than read as no constraint, which would pass any token
that carries the claim. So is a claim left with nothing under it - `repository:` alone, or with
every line under it commented out - and a rule with neither an operator nor `required: true`, such
as `repository: {}`, and so are `in: []`, which no value can match, an `in` item left as a bare
`-`, and a `matches` or `glob` that every value matches: `matches: ''`, `'^'`, `'.*'` or `'(?i)'`
(what `'(?i)${VAR}'` becomes when the variable is empty), and `glob: '*'`. On a claim GitHub never
sends empty - `sub`, `repository` and the other trust-boundary claims listed below - so is a pattern
that rules out only an empty value, such as `matches: '.+'` or `'\S'`, or `glob: '?*'`.
`equals: ''` and `glob: ''` are valid: each matches only an empty claim value. To require a claim
without constraining its value, say so with `required` alone:

```yaml
claims:
  environment: {required: true}    # present, with any value
```

The same goes for `claims` itself: with no rules under it, it is rejected rather than read as "no
claim rules", which would leave only the issuer and audience checked. A policy that means to check
only those two leaves `claims` out.

Whether a pattern matches every value is tried, not guessed: on an empty value, a single letter, a
long `sub`-shaped value, a workflow name with spaces and punctuation, and each run of plain text in
the pattern itself (letters, digits, spaces and `_/:@%.-`, plus any punctuation written escaped,
such as `\[`, read as the character it stands for). A pattern that rules out any of them loads - so
a negative lookahead such as `^(?!refs/pull/)` or `^(?!dependabot\[bot\]$)`, which rules out the
text it names, still does. Write that text out in one piece. Split by a group, as in
`refs/heads/(dev|test)/`, by a character class or a repeat, as in `[0-9]+` or `.*`, or by an escape
such as `\d`, it is not read as plain text, and the pattern is rejected as matching every value
although it rules something out: `^(?!refs/heads/(main|master)$)` is rejected,
`^(?!refs/heads/main$|refs/heads/master$)` loads. An escape or a group opener at either end of the
text leaves it in one piece: `^(?!.*\bdebug\b)` and `^(?!(?:refs/pull/))` load. An allowlist that
every one of those values happens to satisfy, such as `^[^~]*$`, is rejected the same way. On a
claim that is never empty, the empty value is not tried.

**Write each key once.** YAML and JSON parsers keep only the last of two equal keys in a mapping,
so `repository: {equals: acme/api}` followed by `repository: {required: true}` would drop the pin
without a word and leave a presence check. A key repeated at any level - the top level, under
`claims`, or inside a rule - is rejected as a bad policy (exit `2`), and the error names it. A key
that overrides one merged in with YAML's `<<` is not a repeat, but `<<` is a key like any other:
merge several mappings with one `<<: [*a, *b]`, not with a second `<<`. Those mappings may not
both supply a key, either - YAML would keep the first one's rule and drop the other without a word.

</details>

**Matching notes:** `matches` uses `re.search`, so it is *not* anchored — `matches: pull_request`
matches that substring anywhere in the value. Anchor with `^…$` when you mean the whole claim (the
examples do). `equals`/`in` compare against the value's real JSON type: a string never equals a
number, and a boolean equals only a boolean (`true` is not `1`), so quote a number you expect as a
string; `matches`/`glob` always operate on the stringified value.

`glob` is `fnmatch`-based: case-sensitive, `*` spans any characters (including `/` and `:`), `?`
matches one. That lines up with AWS IAM `StringLike` on the properties that matter, with **one
divergence** — `fnmatch` also honours POSIX character classes, so `glob: 'repo:acme/[ap]*'` matches
here while IAM treats `[` and `]` as literals and matches nothing. Avoid character classes if the
pattern is meant to mirror a trust policy. This is an expectation language, not a cloud-semantics
simulator (see [subvectors](https://github.com/Dashtid/subvectors) for that).

Claims that anchor the trust boundary (`iss`, `aud`, `sub`, `repository`, `repository_owner`,
`repository_id`, `repository_owner_id`, and `job_workflow_ref`) are reported at **high** severity;
contextual claims default to **medium**.

**Why check claims the cloud already checks?** Because for several of them it can't.
`runner_environment` is the clearest case: "reject self-hosted runners" is **not expressible in an
AWS IAM trust policy at all** — nor are `event_name`, `head_ref`, `base_ref`, or `workflow_ref`. AWS
exposes only a fixed set of GitHub claims as condition keys, and note that `repository_owner` is not
among them (only `repository_owner_id` is), so a name-based owner pin here has no trust-policy
equivalent. Asserting those claims in the job is the only place they can be enforced.

## Immutable subject claims (2026-07-15)

GitHub is migrating the `sub` claim to an **immutable format** that embeds numeric owner/repo IDs —
`repo:acme@123456/payments-api@456789:ref:refs/heads/main`. Adoption is automatic for repositories
created, renamed, or transferred after **2026-07-15**, but any repository can be switched on sooner
through the org-level or repo-level immutable-subject setting — so you cannot infer the format from
a repo's age. A trust condition (or a `sub` pattern here) written for the legacy
`repo:owner/repo:...` names silently stops matching, and deploys break with no code change.

Immutable subject claims are **github.com only**; GitHub Enterprise Server keeps the mutable
name-based format under its own `https://HOSTNAME/_services/token` issuer, and subcheck suppresses
these migration hints for any non-github.com issuer.

subcheck decodes both formats, reports which one a token uses, and flags the mismatch. Run a
post-migration token against a name-based policy and it points straight at the cause (rows trimmed):

```text
$ subcheck --claims examples/claims-immutable.json --policy examples/policy.json
OIDC claim inspection: FAIL  (6 pass, 1 fail, 0 missing)
  ...
  [-] sub                 high    claim 'sub'='repo:acme@123456/payments-api@456789:ref:refs/heads/main' does not satisfy matches /^repo:acme/payments-api:(ref:refs/heads/main|environment:production|ref:refs/tags/v[0-9].*)$/
  ...

Notes:
  [i] sub uses the immutable format (repository_owner_id=123456, repository_id=456789); pin these numeric IDs in the cloud trust policy rather than mutable owner/repo names.
  [i] the sub check failed while the token is immutable-format and the expected pattern looks name-based; update the expected sub, or pin repository_id / repository_owner_id instead.
```

The durable fix is to pin the numeric IDs — stable across renames and transfers — as in
[`examples/policy-immutable.json`](examples/policy-immutable.json):

```yaml
claims:
  repository_owner_id: "123456"
  repository_id: "456789"
```

`repository_id` and `repository_owner_id` are **not new** — they have been separate claims in every
token since January 2023 and are present on legacy-format tokens too. You do not have to wait for
the migration to pin them; doing it now is what makes a policy survive the switch.

## Pinning the reusable workflow

`sub` says which *repository* minted the token; `job_workflow_ref` says which *workflow code* did.
For a repo whose deploys run through a shared reusable workflow, that second question is the
supply-chain one — and it is worth pinning to an immutable tag rather than a branch, because a
branch moves:

```yaml
claims:
  job_workflow_ref:
    matches: '^acme/shared-workflows/\.github/workflows/deploy\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$'
```

Try it with [`examples/claims-reusable-workflow.json`](examples/claims-reusable-workflow.json) and
[`examples/policy-reusable-workflow.json`](examples/policy-reusable-workflow.json); swapping the
token's `@refs/tags/v3.2.1` for `@refs/heads/main` fails the gate, which is the point.

> **`job_workflow_ref` vs `workflow_ref`.** `workflow_ref` is the *entry* workflow in your own repo;
> `job_workflow_ref` is the workflow the job actually ran, which for a reusable-workflow call is the
> shared one in another repo. Pin the latter to control what code held the token.

GitHub can also fold `job_workflow_ref` into `sub` itself via subject customization
(`include_claim_keys`). subcheck decodes both documented shapes and flags it, because a customized
`sub` **replaces** the default `repo:ORG/REPO:...` grammar rather than extending it — cloud trust
conditions written for the default format stop matching, wildcards included.

The same mechanism has a sharper edge in the other direction. `include_claim_keys: ["repo"]` mints a
`sub` of exactly `repo:ORG/REPO`, with no `ref`, `environment` or event segment at all. An IAM
`StringEquals` condition on that value is an exact match containing no wildcard — and it still admits
every branch, every tag, every environment and every `pull_request` run of the repository, including
one on an unmerged branch. The over-permission is in what the subject **omits**, so a review that
scans conditions for `*` sees nothing wrong. subcheck notes this shape whenever it decodes one, and
narrowing it means adding claim keys back to the subject rather than tightening the pattern.

## Token lifetime notes

If the claims carry `exp`, `nbf`, or `iat`, subcheck comments on them — as **notes, never failures**.
Enforcing a token's lifetime is the cloud provider's job at assume-time, and gating on it here would
imply an authentication control this tool does not provide.

They earn their place on the common case instead: running against a **saved** `--claims` or
`--token-file` fixture. Real GitHub OIDC tokens live for minutes, so an expired one usually means the
fixture has drifted out of date and has quietly stopped testing anything:

```text
Notes:
  [i] token expired at 2027-01-15 09:12:03Z (6d ago). Real GitHub OIDC tokens live for minutes, so
      this usually means a saved --claims/--token-file fixture rather than a live token - check the
      fixture is still representative.
```

A future `nbf`, an `iat` more than five minutes ahead, and an `exp` at or before `iat` are reported
the same way.

## In a workflow

The one-line form — this repo ships an [`action.yml`](action.yml) that requests the job's OIDC
token and checks it against your policy:

```yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  - name: Verify the OIDC token is scoped as expected
    uses: Dashtid/subcheck@3241ea42d332f069c93061ecc4c8f9f778015bd4 # v0.5.3
    with:
      policy: .github/oidc-policy.yaml
      audience: sts.amazonaws.com        # default
```

Or by hand, if you'd rather see every moving part:

```yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  - run: pip install subcheck==0.5.3
  - name: Verify the OIDC token is scoped as expected
    run: |
      TOKEN=$(curl -sH "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
        "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=sts.amazonaws.com" | jq -r .value)
      echo "$TOKEN" | subcheck --token - --policy .github/oidc-policy.yaml
```

## Development

```bash
pip install -e ".[dev]"
pytest -q          # tests
ruff check .       # lint
mypy               # type check (CI enforces this)
bandit -r src      # security lint
```

The repository is archived and takes no issues or pull requests. The code is MIT-licensed, so a
fork can take it further; [CONTRIBUTING.md](CONTRIBUTING.md) has the setup.

## License

MIT — see [LICENSE](LICENSE).
