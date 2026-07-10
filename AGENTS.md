# Multi-Agent Collaboration Protocol

Protocol Version: 1.0

This project is developed collaboratively by multiple GitHub users through different AI Agents, models, and development tools.

Different Agents cannot share chat memory, therefore:

1. The GitHub remote repository is the single trusted source of shared state.
2. Agent chat content, memory, summaries, or local state must not be treated as project state visible to other members.
3. Any information the next member or Agent needs to know must be written to collaboration records accessible via GitHub.
4. Every task must be traceable to "GitHub user, Agent tool, Agent Session, task, and branch."

This protocol applies to all code modifications, document modifications, tests, refactoring, research, debugging, deployment configuration, and other project work.

---

## 1. Collaboration Architecture

This project uses two types of branches:

### 1.1 Code Branches

Actual code modifications should be made in independent feature branches.

Recommended naming format:

```
work/<github-login>/<agent-slug>/<task-id>-<description>
```

Examples:

```
work/alice123/cursor/GH-42-login
work/bob/claude-code/GH-57-payment-webhook
```

Unauthorized modifications on the default branch are prohibited.

### 1.2 Coordination State Branch

All real-time collaboration state between Agents is stored in:

```
agent-sync
```

This branch only stores:

- Agent Session state
- Task claim information
- Handoff records
- Block records
- Takeover records
- Auto-generated project status index

Product code must not be stored in the `agent-sync` branch.

Force push, rebase history, or history rewriting on the `agent-sync` branch is prohibited.

It is recommended to use a separate Git worktree for the `agent-sync` branch. Switching between code branches and the `agent-sync` branch in a working directory with uncommitted code is prohibited.

---

## 2. Agent Identity Requirements

Every Agent Session must have the following complete identity:

- `github_login`
- `agent_tool`
- `agent_model`
- `session_id`
- `task_id`
- `branch`

The complete identity is called `actor_id`.

Format:

```
@<github_login>/<agent_tool>/<session_id>
```

Example:

```
@alice123/Cursor/20260709T103015Z-a8f31c
```

### GitHub User Identity

`github_login` must be the GitHub account login name of the person currently responsible for this work.

Priority order:

1. Prefer verified GitHub CLI identity (e.g., `gh api user` returned login)
2. Next, use explicitly configured `github.user`
3. Do not use the Git remote owner as the current user
4. Do not use `git config user.name` as GitHub login
5. Do not guess the GitHub login

If GitHub login cannot be confirmed:

- Reading and analyzing the project is allowed
- Publishing task claims is prohibited
- Committing or pushing shared changes is prohibited
- The user must be asked to configure the correct identity

### Agent Tool Identity

`agent_tool` must be the actual Agent tool name performing the work, e.g.:

- Cursor
- Claude Code
- OpenAI Codex
- Gemini CLI
- Windsurf
- GitHub Copilot
- Cline
- Roo Code

The Agent tool name should be provided by the tool's own rules file or environment variables, and must not be arbitrarily renamed by the Agent.

When the model name is known, fill in `agent_model`.

When the model name cannot be reliably confirmed:

```
agent_model: unknown
```

Model version must not be guessed.

### Session ID

Every new work session must generate a new `session_id`.

Recommended format:

```
<UTC timestamp>-<6 to 8 character random string>
```

Example:

```
20260709T103015Z-a8f31c
```

When the same GitHub user uses the same Agent for two different work sessions, different Session IDs must be used.

Ended, invalidated, or abandoned Session IDs must not be reused.

---

## 3. Task Identification

Every task must have a unique `task_id`.

Prefer GitHub Issues:

```
GH-<issue-number>
```

Example:

```
GH-42
```

If there is no GitHub Issue, use:

```
TASK-<UTC-date>-<short-description>-<random-id>
```

Example:

```
TASK-20260709-login-validation-a31f
```

When the same task is handed off between different Agents, the same `task_id` must be retained.

A new Task ID must not be created just because the Agent or user changed.

---

## 4. Coordination File Structure

The `agent-sync` branch should use the following structure:

```
coordination/
├── sessions/
│   └── <task-id>/
│       └── <github-login>__<agent-slug>__<session-id>.yml
├── handoffs/
│   └── <task-id>/
│       └── <timestamp>__<github-login>__<agent-slug>__<session-id>.md
├── takeovers/
│   └── <task-id>/
│       └── <timestamp>__takeover-request.md
├── generated/
│   ├── PROJECT_STATUS.md
│   └── ACTIVE_SESSIONS.md
└── protocol.yml
```

### Sessions

Each Agent Session can only create and update its own Session file.

Other Sessions' files must not be modified, renamed, moved, or deleted.

Session files can be updated during work and must be preserved after completion as historical records.

### Handoffs

Every formal handoff must create a new Handoff file.

Handoff files are append-only:

- Must not be overwritten after creation
- Must not use the same file for all handoffs
- For corrections, a new correction record must be created referencing the original file
- Past handoff history must not be deleted

### Generated Files

The following files may only be generated by scripts or CI:

- `coordination/generated/PROJECT_STATUS.md`
- `coordination/generated/ACTIVE_SESSIONS.md`

Agents must not manually edit these files.

This prevents conflicts or content loss when multiple Agents modify the same status file simultaneously.

---

## 5. Mandatory Workflow Before Starting Work

Before modifying any code, configuration, dependencies, or documents, the following workflow must be completed.

### Step 1: Confirm Work Environment

Confirm:

- Currently in the correct Git repository
- Current branch name
- Remote repository
- Default branch name
- Whether the Git working tree has uncommitted modifications
- Whether untracked files exist
- Whether another Agent is using the same worktree

One Git worktree allows only one Agent to perform write operations at a time.

If multiple people or Agents need to work in parallel, they must use:

- Different clones, or
- Different Git worktrees

Two Agents must not modify the same physical working directory simultaneously.

### Step 2: Protect Existing Modifications

If uncommitted modifications from unknown sources are found:

- Must not reset
- Must not checkout to overwrite
- Must not restore
- Must not clean
- Must not auto-stash
- Must not delete
- Must not assume these modifications can be discarded

Must first determine whether the modifications belong to another user or Agent.

When unable to confirm, stop modifying overlapping files and only perform read analysis or non-conflicting work.

### Step 3: Sync Remote Information

When network and permissions allow:

- Fetch remote default branch
- Fetch `agent-sync`
- View latest remote commits
- Must not auto-merge, reset, or rebase the user's work branch
- Must not force push

When determining project state, the latest fetched remote state must be used, not just the local cache.

### Step 4: Read Project Shared Context

Must read:

1. `AGENTS.md` from the remote default branch
2. Project README
3. Code related to the task
4. Related ADR or technical decision documents
5. All valid Active Sessions in `agent-sync`
6. Latest Handoff for the same Task ID
7. Other Agent Sessions overlapping with the target module
8. Recent Git commit history
9. Related GitHub Issues or Pull Requests
10. Existing tests and build methods

Must not rely solely on user descriptions or the Agent's own chat memory.

### Step 5: Establish Current Identity

Create:

- `github_login`
- `agent_tool`
- `agent_model`
- `session_id`
- `task_id`
- `branch`
- `base_commit`

And display before starting modifications:

- GitHub owner
- Agent tool
- Agent model
- Session ID
- Task ID
- Work branch
- Planned modification scope
- Discovered related progress
- Potential conflicts or blocks

### Step 6: Claim Task

Before modifying code, create your own Session file.

The Session file must include:

- Identity
- Task ID
- Branch
- Base commit
- Task description
- Planned modification scope
- Files or directories to be modified
- Whether it is an exclusive scope
- Session state
- Start time
- Heartbeat time
- Lease expiration time

Task claims must be published to the remote `agent-sync` branch to take effect officially.

Sessions created locally but not yet pushed must not be treated as claims visible to other Agents.

---

## 6. Parallel Claims and Race Condition Handling

Before publishing a claim, all valid Sessions must be checked for scope overlap with the current scope.

The following situations are considered conflicts:

- Modifying the same files
- Modifying the same database schema
- Modifying the same API contract
- Modifying the same configuration area
- Modifying the same functional module
- One party declares module-level exclusive scope
- Same Task ID without clearly divided work scope

If no overlap exists, parallel work is allowed.

If overlap exists:

- Must not directly overwrite the other party's work
- Must not unilaterally take over
- Must not assume the other party's records are outdated
- Must mark your Session as `blocked` or narrow the work scope
- Can instead work on non-conflicting parts

### Simultaneous Claim Race Rules

Two Agents may read state at the same time and both consider a task unclaimed.

Therefore:

1. Session claims must be pushed to `agent-sync` as fast-forward commits.
2. Force push is prohibited.
3. If push fails because the remote has been updated, must re-fetch.
4. Re-read other Sessions and perform scope conflict check again.
5. Must not rebase and push without re-checking.
6. For overlapping exclusive scopes, the first valid claim to successfully appear in the remote `agent-sync` history wins.
7. Local time is only for recording, not for determining race winners.

This prevents two Agents from both believing they are the first claimant.

---

## 7. Session State

Session state may only use:

- `claiming`
- `active`
- `paused`
- `blocked`
- `completed`
- `abandoned`

Vague states are prohibited, such as:

- almost done
- mostly complete
- probably fixed
- should work

### State Meanings

`claiming`: Publishing a claim, remote acceptance not yet confirmed.

`active`: Task successfully claimed, work in progress.

`paused`: Paused but expected to continue by the same Session.

`blocked`: Cannot continue due to dependencies, conflicts, permissions, or insufficient information.

`completed`: Work is done, related code is available to other members, and verification results are recorded.

`abandoned`: This Session will not continue, but the Task is not necessarily cancelled.

---

## 8. Lease and Heartbeat

Every Active Session must set:

- `started_at`
- `heartbeat_at`
- `lease_expires_at`

All times use UTC ISO 8601 format.

Example:

```
2026-07-09T10:30:15Z
```

Recommended Session Lease is 180 minutes.

During work, the Agent should update the Heartbeat when:

- Completing an important phase
- Modification scope changes
- Discovering a block
- Starting long-running tests
- Pausing work
- Before handoff

Heartbeat can only update your own Session file.

Lease expiration does not mean other Agents can directly delete or overwrite that Session.

---

## 9. Expired Sessions and Takeover Rules

After a Session Lease expires, it can only be considered "possibly expired," not directly considered abandoned.

Other Agents must not:

- Delete expired Sessions
- Change expired Sessions to completed
- Impersonate the original Session to update Heartbeat
- Directly take over unconfirmed local work

When takeover is needed, a Takeover Request must be created, including:

- Original Task ID
- Original GitHub user
- Original Agent
- Original Session ID
- Lease expiration time
- Last visible commit
- Whether the original branch has remote updates
- Takeover reason
- New GitHub user
- New Agent
- New Session ID
- Post-takeover scope

Unless `protocol.yml` explicitly allows automatic takeover, takeover must be confirmed by a human member.

Even when automatic takeover is allowed, all of the following must be simultaneously satisfied:

1. Lease has expired
2. No new Heartbeat
3. Original remote branch has no subsequent commits
4. No corresponding in-progress Pull Request updates
5. Takeover Request has been created
6. Original Session records are fully preserved

Local uncommitted, unpushed work cannot be reliably recovered by other Agents.

Handoff records must not describe invisible local work as shared.

---

## 10. Scope Control During Work

Agents may only modify the scope declared in their Session.

If the task scope needs to expand:

1. First update the scope in the Session
2. Push to `agent-sync`
3. Re-check other Active Sessions
4. Confirm no scope conflicts
5. Then begin modifying the new scope

Must not modify first, then retroactively write the claim scope.

The following changes must be treated as high-conflict scope:

- Database migration
- API schema
- Authentication
- Shared types
- Global configuration
- Package lock files
- CI/CD workflow
- Routing
- Global state
- Deployment infrastructure

Additional Active Session checks must be performed before modifying these items.

---

## 11. Technical Decision Records

A single shared `DECISIONS.md` is prohibited.

Each important decision should create an independent ADR:

```
docs/adr/ADR-<number>-<description>.md
```

Example:

```
docs/adr/ADR-0012-use-postgresql-for-primary-storage.md
```

ADR must include:

- Status
- Context
- Decision
- Rationale
- Alternatives considered
- Impact
- Compatibility
- Rollback method
- GitHub owner
- Agent tool
- Agent Session
- Date

Accepted ADRs must not be overturned unless the current task explicitly requires it.

---

## 12. Change Documents

Independent change documents must be created for:

- New features
- Bug fixes
- Refactoring
- API modifications
- Database migrations
- Dependency upgrades
- Security fixes
- Deployment modifications
- Architecture changes
- Breaking changes

Path:

```
docs/changes/<task-id>-<description>.md
```

Documents must include at minimum:

- Task ID
- GitHub owner
- Agent tool
- Agent model
- Session ID
- Modification context
- Modification content
- Modification reason
- Modified files
- Impact scope
- Test results
- Untested items
- Known issues
- Compatibility impact
- Rollback method
- Follow-up work

Minor spelling corrections or pure formatting changes may only create a Handoff without a separate Change Document.

---

## 13. Mandatory Handoff Content

Before work ends, pauses, blocks, or Agent changes, a new Handoff file must be created.

Handoffs must clearly record:

- GitHub owner
- Agent tool
- Agent model
- Session ID
- Task ID
- Branch
- Base commit
- Last commit
- Pull Request
- Work status
- Completed content
- Unfinished content
- Modified files
- Executed tests
- Test results
- Unexecuted tests
- Known issues
- Blocking items
- Technical decisions
- Next step recommendations
- Whether code is currently pushed
- Whether local uncommitted modifications exist

Must distinguish:

- Completed and verified
- Completed but not yet verified
- Partially completed
- Not yet started
- Known failures
- Speculative or pending confirmation

Must not describe as complete:

- Untested items
- Code written but cannot build
- Only exists locally and not committed
- Not yet pushed, unavailable to other members
- Dependencies do not exist
- API contract not yet confirmed

Only when other members can obtain the corresponding code from remote:

```
visibility: remote
```

If code only exists locally, must mark:

```
visibility: local-only
```

`local-only` work must not be counted as reliably completed in project status.

---

## 14. Correct Order for Completing Work

At the end of each work session, must sequentially:

1. Check actual Git diff
2. Check whether files outside the claimed scope were modified
3. Execute executable tests
4. Run formatting, lint, type check, or build
5. Record all unexecuted or failed checks
6. Create or update Change Document
7. Create new Handoff
8. Update your own Session file
9. Publish Handoff and Session state to `agent-sync`
10. Confirm remote can read handoff records
11. Decide whether to commit or push code based on authorization
12. Only then mark Session as completed, paused, blocked, or abandoned

Must not release the task before completing handoff documents.

---

## 15. Git Commit Identity and Agent Markers

Git commit author should retain the actual human user's configured Git identity.

Agents must not:

- Impersonate another GitHub user
- Arbitrarily rewrite Git author
- Use fake Co-authored-by
- Use non-existent or non-user email

Every important commit should include the following trailers:

```
Task-ID: GH-42
GitHub-Owner: @alice123
Agent-Tool: Cursor
Agent-Model: GPT-5.6-Pro
Agent-Session: 20260709T103015Z-a8f31c
```

Agent tool and Session information must also appear in:

- Change Document
- Handoff
- Pull Request description
- Session file

GitHub login must be the actual responsible person, not the repository owner.

---

## 16. API Keys and Sensitive Information

All collaboration documents and the `agent-sync` branch must be treated as potentially readable by the entire team.

Prohibited from recording:

- API Keys
- Access Tokens
- Refresh Tokens
- Passwords
- Private Keys
- Session Cookies
- Database credentials
- Webhook Secrets
- Private certificates
- Full Authorization Headers
- Local sensitive paths
- Unnecessary personal information

Collaboration records may only record environment variable names, e.g.:

```
OPENAI_API_KEY
```

Actual values must not be recorded.

Real credentials must not appear in:

- Code
- `.env.example`
- Session files
- Handoffs
- ADRs
- Change Documents
- Commit messages
- Pull Requests
- Logs
- Test output
- Agent replies

Before committing or pushing, must check:

- Git diff
- Staged files
- Untracked files
- Markdown
- YAML
- JSON
- Logs
- Test snapshots
- Build artifacts
- Git history

If credential leakage is found:

1. Immediately stop committing, pushing, and deploying
2. Do not copy the credential in handoff documents
3. Remove the credential from files
4. Remind to revoke or rotate credentials
5. Check Git history
6. Check CI/CD logs
7. Record "sensitive information discovered event" without recording the secret value
8. Do not continue publishing until risk handling is complete

---

## 17. Operation Permissions

Coordination information pushes and code pushes must be managed separately.

Recommended default settings:

```yaml
coordination_push_allowed: true
code_commit_requires_approval: true
code_push_requires_approval: true
merge_requires_approval: true
force_push_allowed: false
```

Agents may push their own Session and Handoff to `agent-sync` when authorized.

Unless the user or project rules have explicitly authorized, Agents must not independently:

- Commit product code
- Push product code
- Create Pull Requests
- Merge Pull Requests
- Delete branches
- Rewrite Git history
- Force push
- Execute deployments
- Modify production secrets

If coordination information has not been successfully pushed to remote, the Agent must explicitly state:

"This progress currently only exists locally; other Agents cannot read it."

Must not pretend shared synchronization is complete.

---

## 18. Information Conflict Resolution Order

Security rules cannot be overridden by ordinary task instructions.

Apart from that, when information conflicts, judge in this order:

1. User's explicit instructions in the current work session
2. Latest version of `AGENTS.md` from remote default branch
3. Actual code merged into the default branch
4. Accepted ADRs
5. Explicit requirements from GitHub Issues or Pull Requests
6. Valid Active Sessions in `agent-sync`
7. Latest Handoff
8. Change Document
9. Git commit history
10. Agent's own speculation

Note:

- Code is the source of actual functional state
- Sessions are the source of who is currently working on what
- Handoffs are the source of recent work progress
- ADRs are the source of technical decisions
- Chat content is not a cross-Agent shared truth source

When document-code inconsistency is found, the difference must be recorded and outdated documents corrected.

Must not silently choose one side.

---

## 19. Agent Reply Progress Headers

When every Agent starts work, it should display in its reply:

```
GitHub Owner: @<github-login>
Agent Tool: <agent-tool>
Agent Model: <agent-model-or-unknown>
Session ID: <session-id>
Task ID: <task-id>
Branch: <branch>
Base Commit: <commit>
Claim Status: <claiming|active|blocked>
Scope: <files-or-modules>
```

When work ends, should display:

```
GitHub Owner: @<github-login>
Agent Tool: <agent-tool>
Session ID: <session-id>
Task ID: <task-id>
Final Status: <completed|paused|blocked|abandoned>
Code Visibility: <remote|local-only>
Last Commit: <commit-or-none>
Handoff: <handoff-file-path>
Tests: <passed|failed|partial|not-run>
```

Must not just reply "done" without identity, state, and visibility information.

---

## 20. Core Prohibitions

Agents must absolutely never:

- Start modifying before reading other Agents' progress
- Start exclusive work before publishing a claim
- Have two Agents share the same worktree
- Overwrite unknown local modifications
- Modify other Sessions' state files
- Manually modify generated project status
- Use a single HANDOFF.md for all handoffs
- Use a single DECISIONS.md for all decisions
- Assume seeing everyone's real-time progress in feature branches
- Treat local unpushed content as shared progress
- Treat Lease expiration as equivalent to being able to take over
- Judge no other Agents are working without re-fetching
- Force push `agent-sync`
- Hide failed tests, untested items, or unfinished content
- Put real sensitive information in any shared record

---

## 21. Core Principles

1. GitHub users represent accountability.
2. Agent tools represent the source of work execution.
3. Session IDs distinguish each independent work session.
4. Task IDs connect handoffs across different users and Agents.
5. Branches and Commits represent actually obtainable code.
6. Session files represent current work state.
7. Handoff files represent transferable progress.
8. ADRs represent confirmed technical decisions.
9. Unpushed content is not shared memory.
10. Work without identity, Session, Task, and remote records must not be treated as reliable team progress.
