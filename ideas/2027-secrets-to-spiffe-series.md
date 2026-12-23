# Secrets to SPIFFE: post backlog

This file is a backlog, not a post. Status of every entry is `idea`.

Published posts in this repo are the markdown files at the repository root. There is no static site generator, no content directory, and no front matter. GitHub Pages is off. This file lives in `ideas/` so it is not one of those posts. When an entry is actually written, it becomes a new root-level markdown file. This backlog stays here.

## Series

Use agents to move [microservice-examples](https://github.com/travism26/microservice-examples) from static secrets to [SPIFFE](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) workload identities. An SVID is the short-lived X.509 certificate or JWT that carries a workload's SPIFFE ID.

The repo is TypeScript and Node, run on Kubernetes with Skaffold ([`skaffold.yaml`](https://github.com/travism26/microservice-examples/blob/v1.0-handwritten/skaffold.yaml)). Services are `auth`, `user`, `eventlogger`, and `client`, plus a shared `common` library. It is the last repo in this line that was written entirely by hand, before agent tooling.

Before snapshot: tag [`v1.0-handwritten`](https://github.com/travism26/microservice-examples/tree/v1.0-handwritten), commit [`c6ca158`](https://github.com/travism26/microservice-examples/commit/c6ca1580dfd5d915738e0afcb245b276242f17f2) (16 Sep 2024). After snapshot: a planned tag `v2.0-spiffe`. That tag does not exist yet. The repo's only tag today is `v1.0-handwritten`. When `v2.0-spiffe` is created, the before/after diff is the compare of those two tags:

`https://github.com/travism26/microservice-examples/compare/v1.0-handwritten...v2.0-spiffe`

That URL is not a link in this file. It does not resolve until the tag exists.

Research for the series is the [secrets-to-SVID roadmap](https://github.com/travism26/harness-lab/tree/main/docs/research/secrets-to-svid-roadmap), in particular [`roadmap.md`](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/roadmap.md). Its own verdict, in [The case for the move](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/roadmap.md#the-case-for-the-move) and [Aspiration vs evidence](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/roadmap.md#aspiration-vs-evidence):

- The security case is sourced and unmeasured. NIST recommends short-lived service credentials. The roadmap says the case is sound but unmeasured, and that no source it read measured static secrets against SPIFFE.
- The faster-or-cheaper rows are vendor-claimed, self-reported without a time, or marked testable and not yet run.
- The roadmap does not measure an agent doing the migration. That measurement is what these posts add. A post does not claim a speed or a secret-count result until a log or a diff supports the sentence.

What `v1.0-handwritten` actually contains, so the outlines do not assume a larger secret estate than the tag has:

- `auth`, `user`, and `eventlogger` require `JWT_KEY` at startup ([`auth/src/index.ts`](https://github.com/travism26/microservice-examples/blob/v1.0-handwritten/auth/src/index.ts)). The deployments read it from the Kubernetes Secret `jwt-secret` ([`infra/k8s/auth-depl.yaml`](https://github.com/travism26/microservice-examples/blob/v1.0-handwritten/infra/k8s/auth-depl.yaml); the same `secretKeyRef` is on the user and eventlogger deployments). No manifest in the repo defines `jwt-secret`.
- `common` verifies the user session JWT with that key ([`common/src/middlewares/current-user.ts`](https://github.com/travism26/microservice-examples/blob/v1.0-handwritten/common/src/middlewares/current-user.ts)). The payload is a user id and email. The [inventory note](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/02-discovery-and-inventory.md#which-secrets-spiffe-can-replace) classes signing keys as not replaceable by SPIFFE: they protect data, they do not prove which workload is calling.
- [`infra/kafka/kafka-resources/kafka-secrets.yaml`](https://github.com/travism26/microservice-examples/blob/v1.0-handwritten/infra/kafka/kafka-resources/kafka-secrets.yaml) is a Kafka user Secret checked into git. The `secretKeyRef`s for that Secret are commented out in the three deployments. Do not copy the values into a post.
- `MONGO_URI` is required, and the values in the deployments are in-cluster host strings with no password. The Mongo deployments do not set credentials.

SPIFFE replaces a secret only when the secret proves who is calling and the receiver can check an SVID. Classifying `JWT_KEY`, the Kafka Secret, and the Mongo URIs is part of the work. It is not a result this backlog already has.

## Priority

Suggested opener: [2. The last repo written by hand](#2-the-last-repo-written-by-hand). Start there. The 2024 tree can be described now. The half about what agents changed waits on a saved agent run.

Payoff post: [1. Migrating a handwritten microservice from static secrets to SPIFFE](#1-migrating-a-handwritten-microservice-from-static-secrets-to-spiffe). Write it after [4](#4-finding-every-secret) has an inventory and [7](#7-one-deployment-with-secrets-and-one-without) has measurements, and after `v2.0-spiffe` exists. It is the post that uses both tags, the diff, and the numbers.

The other six are not ordered. [6](#6-a-cited-roadmap-from-parallel-agents) and [8](#8-two-roadmaps-for-one-migration) can be drafted from the roadmap before any code moves. [3](#3-a-secrets-to-identity-skill-that-cannot-call-itself-done) and [5](#5-evals-for-an-agent-migration) need the checker and the eval set in git first.

| # | Working title | Status | When |
|---|---|---|---|
| 1 | Migrating a handwritten microservice from static secrets to SPIFFE | idea | Payoff. After 4, 7, and the `v2.0-spiffe` tag. |
| 2 | The last repo written by hand | idea | Suggested opener. |
| 3 | A secrets-to-identity skill that cannot call itself done | idea | After the checker exists. |
| 4 | Finding every secret | idea | Before 1. The inventory post. |
| 5 | Evals for an agent migration | idea | After the eval set exists. |
| 6 | A cited roadmap from parallel agents | idea | Can start from the notes already in git. |
| 7 | One deployment with secrets, and one without | idea | Before 1. Needs the lab run. |
| 8 | Two roadmaps for one migration | idea | Can start from the roadmap. Keep it generic. |

## 1. Migrating a handwritten microservice from static secrets to SPIFFE

- **Status:** `idea`
- **Working title:** Migrating a handwritten microservice from static secrets to SPIFFE identities with agents
- **Hook:** Two tags on one repo, the diff between them, and only the numbers a log or that diff can support: secrets removed, time taken, and what broke.
- **Reader:** Someone running Node services on Kubernetes who wants a before/after of a workload-identity migration, including the credentials that were not migrated.

**Skeleton:**

1. **The before tag.** What `v1.0-handwritten` stores, what it only references, and what is commented out.
2. **What an SVID can replace here.** Apply the inventory note's test to `JWT_KEY`, the Kafka Secret, and the Mongo URIs. Say which ones stay.
3. **What the agents changed.** Files touched between the two tags: registration, SVID checks, and secret refs removed or left in place.
4. **The numbers.** Secret count, wall time, agent time, and retries. Each figure points at a row in the log or a path in the diff.
5. **What broke.** Failed checks, rollbacks, and calls that still needed the old credential, with the error text.
6. **Where the roadmap matched this repo.** Which sourced security points showed up, and which faster-or-cheaper claims had no number on this run.

**Evidence:**

- Tag `v2.0-spiffe` on the same history as `v1.0-handwritten`, and the compare between them.
- A counted list from that diff: Secret manifests, live `secretKeyRef`s, and credential env vars removed, left, and added. Count SPIRE's own signing keys separately, as the [comparison design](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/07-before-after-comparison-design.md#measurement-table) does.
- A time log: human minutes, agent minutes, commands, and failed attempts. The roadmap does not contain this.
- The broken tests or refused calls, each with the command and the error.
- The Node choice actually shipped: X.509-SVID, JWT-SVID, or both. [`roadmap.md`](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/roadmap.md) leaves JWT-SVIDs open for Node services that end TLS. Record the choice. Do not treat it as already made.

## 2. The last repo written by hand

- **Status:** `idea`
- **Working title:** The last repo written by hand, revisited
- **Hook:** `v1.0-handwritten` is a finished 2024 tree. The comparison is which of its choices agents preserve, which they miss, and where the old code was the smaller change.
- **Reader:** Someone who already has a service repo and is deciding which parts to let an agent edit.

**Skeleton:**

1. **The 2024 layout.** How `auth`, `user`, `eventlogger`, `client`, and `common` split, and how Skaffold wires the manifests.
2. **What the agents changed.** The diff, classed as behavior, structure, or comments.
3. **What they preserved.** Edits that follow a pattern already in the tree, confirmed by the repo's tests.
4. **What they missed.** The live `JWT_KEY` refs, the commented Kafka refs, and the Secret that is referenced but not defined in git.
5. **Where the old code was easier.** One module where a small patch of the 2024 code beat a rewrite, with both diffs.
6. **What to freeze.** Interfaces and tests to lock before the next agent run.

**Evidence:**

- The tag, plus a saved agent transcript: prompts, files read, and files written. No transcript, no claim about what the agent did.
- A table of hunks: kept, corrected, reverted. Each row names a path.
- Test command and results before and after that pass, from the repo's own scripts.
- The two diffs for the "old code was smaller" example.

## 3. A secrets-to-identity skill that cannot call itself done

- **Status:** `idea`
- **Working title:** Turning the migration into a skill plus a deterministic checker
- **Hook:** A skill lists the steps. A check that exits non-zero is what stops the agent from reporting done while a live secret ref remains. A skill without that check is a suggestion.
- **Reader:** Someone writing agent skills who needs a gate rather than another prompt. Related existing note: [The Validate Phase](../validate_phase.md), which is a general static pass. This post is one checker for one migration.

**Skeleton:**

1. **The skill.** Inputs, ordered steps, and the paths it may edit. Scope is this migration.
2. **The checker.** One command. Exit 0 only when the forbidden live patterns are gone. The agent does not grade its own run.
3. **What the command reads.** Active `secretKeyRef`s, `kind: Secret` documents, and credential env vars. Commented refs are reported on their own line so a comment cannot hide a live ref, and a comment is not counted as live.
4. **Fail closed.** The skill's last step is the command. A skipped check is a failed run.
5. **What a pass does not prove.** It does not prove a caller was accepted with an SVID. That is a runtime result, covered by [5](#5-evals-for-an-agent-migration) and [7](#7-one-deployment-with-secrets-and-one-without).
6. **What stays a suggestion.** Any instruction in the skill that the command does not check. List those lines.

**Evidence:**

- The skill file and the checker command, both in git, with the tool versions.
- Two fixtures: a tree that must fail (live `secretKeyRef`, Secret data in git) and a tree that must pass (those refs gone, SVID config present).
- One saved run where the agent said it was done and the command exited non-zero, with both outputs.
- The checker's known misses, listed. The post does not call the check complete.

## 4. Finding every secret

- **Status:** `idea`
- **Working title:** Finding every secret: an AST pass next to grep
- **Hook:** Grep and a syntax tree do not return the same list on `v1.0-handwritten`. The inventory is the step most migrations skip, and the disagreement is the result.
- **Reader:** Someone about to search a real service repo for credentials, who needs to know what each method drops. Method background: [discovery note](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/02-discovery-and-inventory.md).

**Skeleton:**

1. **The corpus.** `v1.0-handwritten` at `c6ca158` only, so the counts can be rerun.
2. **The grep pass.** Patterns, files skipped on purpose, and the raw hit list.
3. **The tree pass.** TypeScript for `process.env` and string literals. YAML for `secretKeyRef`, `valueFrom`, and `kind: Secret`. Comments stay visible.
4. **The disagreement.** Hits only grep found, hits only the tree found, hits both found. Use the live `JWT_KEY` refs and the commented Kafka refs as named rows.
5. **What neither finds.** `jwt-secret` is referenced and not defined in the repo. Runtime injection and git history outside the tree are out of this count, and said so.
6. **The inventory row.** For each hit: name, file, live or commented, and a SPIFFE verdict of ready, conditional, or no. Signing keys are no, per the inventory note.

**Evidence:**

- Both command lines and pinned tool versions.
- The two result files and a hand-checked sample. Counts in the post come from those files.
- An explicit include or exclude for lockfiles and generated YAML, so a noisy file is not silently dropped.
- The verdict for `JWT_KEY`, the Kafka Secret, and each `MONGO_URI`, using the inventory note's questions. Do not paste secret values.

## 5. Evals for an agent migration

- **Status:** `idea`
- **Working title:** Evals for an agent migration
- **Hook:** The conversion is correct when a fixed eval set says so. One clean agent run is not that set.
- **Reader:** Someone scoring an agent's edit of a migration, not an open-ended feature. Related existing note: [Eval-driven agent development](../eval-driven-agent-development.md), which scores a harness. This post scores one conversion.

**Skeleton:**

1. **The question.** Did this tree remove the static workload credentials that the inventory marked ready, and leave the ones marked no?
2. **The cases.** Small fixtures, plus slices of `v1.0-handwritten`: a live ref, a commented ref, a signing key that must remain, and a Secret referenced but not defined.
3. **The graders.** The checker from [3](#3-a-secrets-to-identity-skill-that-cannot-call-itself-done), the repo tests, and a diff allow-list. A model judge only for a property no command can see.
4. **The runs.** The same case, N times. Report the pass rate. Keep every failure.
5. **What a fixture pass is not.** It is not a cluster result. [7](#7-one-deployment-with-secrets-and-one-without) is that measurement.
6. **What is reused.** Repeat runs and separate graders, from the existing eval note. What is new is an oracle for this migration.

**Evidence:**

- The eval set in git, with expected outcomes written before the agent runs.
- Raw scores for every run.
- The grader commands and versions.
- At least one case the agent failed, left in the set.

## 6. A cited roadmap from parallel agents

- **Status:** `idea`
- **Working title:** Researching with a swarm: parallel notes and a citation checker
- **Hook:** Separate agents draft the notes. A different agent checks citations. The useful output is the roadmap's limit: the security case is sourced, and the speed case is not measured.
- **Reader:** Someone running parallel research agents who needs a bad citation caught before it becomes a claim.

**Skeleton:**

1. **The split.** Which run wrote which note: landscape, inventory, enterprise track, compliance, small-team track, patterns, comparison design. The synthesizer does not cite a draft as if it were a source.
2. **The citation check.** For each citation: the URL resolves, the claim is on that page, and the independent-or-vendor label matches who wrote the page.
3. **What the checker rejected.** Bad links, claims not on the page, and a vendor sentence labeled independent. Counts come from the check log.
4. **What a resolved URL does not prove.** The page can be real and still not measure the claim. That is the faster-or-cheaper table in [`roadmap.md`](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/roadmap.md#the-case-for-the-move).
5. **How the synthesis chose.** One disagreement between notes, which note won, and the line in `roadmap.md` that records it.
6. **The rerun.** The check is a command. The post shows the command and the last log.

**Evidence:**

- Transcripts or commits that show separate note runs and a separate checker run.
- The checker's output: URLs fetched, quotes matched, failures kept.
- A source count taken from the files, not from memory. As of 14 Dec 2026, the Sources section of `roadmap.md` lists 50 sources. The Sources sections of `roadmap.md` plus the seven notes contain 295 citation lines and 199 distinct URLs. Recount before the post prints a number.
- One rejected citation: the URL, the sentence, and the checker's reason.

## 7. One deployment with secrets, and one without

- **Status:** `idea`
- **Working title:** One Kubernetes deployment with secrets, one without
- **Hook:** Same services, two clusters. Measure rotation, blast radius, and secret count. The [comparison design](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/07-before-after-comparison-design.md) says this lab has not been built or run.
- **Reader:** Someone who wants those three measurements for SPIFFE against a static Kubernetes Secret, on a cluster small enough to repeat.

**Skeleton:**

1. **The arms.** Name the static arm from this repo (env `secretKeyRef` for `JWT_KEY`, Kafka Secret present or still commented) and the SVID arm (no application secret). Include the design's tuned static arm, not only the loose shared-key arm. The headline comparison is SPIRE against the tuned arm.
2. **Secret count.** Application secrets on a fresh cluster, with SPIRE's signing keys reported beside them, not mixed into the zero.
3. **Rotation.** Time until the old credential is refused, and whether a pod restarted. A Secret in an environment variable is not visible until restart. A renewed SVID should not need one.
4. **Blast radius.** Which caller-receiver pairs one copied credential still opens, and for how long. Record the SVID lifetime used. The roadmap's working choice is 1 hour.
5. **What was held constant.** Image, cluster size, and request path. Name kind or this repo's Skaffold cluster.
6. **What the lab does not show.** Staff time, audit duration, and incident rate. Leave them out of the table.

**Evidence:**

- Raw events for the design's rows 1 (secret count), 4 (rotation), 5 (revocation), and 6 (blast radius), as JSON lines. The design asks for rows 1, 3, 4, 5, 6, and 8 first. Row 3 is onboarding time. Row 8 is overhead. Include them if they were run. Do not invent them.
- Cluster spec, chart version, and both SVID lifetimes.
- Expected results written down before the first run.
- Failed trials kept, with the reason.

## 8. Two roadmaps for one migration

- **Status:** `idea`
- **Working title:** Two roadmaps for one migration
- **Hook:** The same stages, two clocks. A regulated organization waits on sponsorship, evidence, and a quarter-end. A small team moves one pair and deletes the secret after a short unused window. No organization is named.
- **Reader:** Someone picking a sequence for the size of their own group. The post is the gates, not a case study. Source tracks: [Track 1](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/roadmap.md#track-1-large-regulated-organization) and [Track 2](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/roadmap.md#track-2-small-team), with the phase notes [03](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/03-enterprise-roadmap-phases-and-gates.md) and [05](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/05-fast-team-playbook.md).

**Skeleton:**

1. **The shared stages.** How one pair moves: `either`, then `both`, then `SVID only`, then disable, then delete. A failed SVID check does not fall back to the secret. See [How one service pair moves](https://github.com/travism26/harness-lab/blob/main/docs/research/secrets-to-svid-roadmap/roadmap.md#how-one-service-pair-moves).
2. **The regulated track.** Sponsorship through operate, and the gate that blocks each next phase.
3. **The small-team track.** Issuer, one pilot pair, retire. The shorter wait applies only when no quarter-end or batch job uses the secret.
4. **Where the tracks match.** SVID lifetime, and disable-before-delete. The roadmap sets 1 hour for every SPIRE-issued SVID on both tracks.
5. **What stays generic.** Roles are platform and service owner. The post names no organization, product team, or audit.
6. **Which track this repo can follow.** The small-team steps, marked done or not, and the secrets that stay on the exception list. `JWT_KEY` is the known signing-key case until [4](#4-finding-every-secret) says otherwise.

**Evidence:**

- The gates copied from `roadmap.md`, not rewritten from memory. Where the post shortens a gate, it links the row it shortened.
- A mapping from `auth`, `user`, `eventlogger`, and `client` onto the small-team steps, each marked done or not.
- The exception list for secrets that fail the "SPIFFE can replace this" test.
- A read-through that the draft names no organization, customer, or audit.
