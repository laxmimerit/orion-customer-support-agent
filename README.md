# Orion Customer Support Agent

Course repository for rebuilding Orion's customer support application with Claude Code.

The repository is public: anyone can clone the legacy app and the course branches.

## Branches

| Branch | Purpose |
| --- | --- |
| `orion-legacy` | Existing Flask/Jinja2 application, MySQL-compatible data and legacy-environment setup. Copy this first to prepare the inherited system. |
| `main` | The finished replacement, built from scratch during the course. Its starting point is the `course-start` tag (documentation and ignore rules only). |

Start with the legacy branch in its own folder:

```sh
git clone --branch orion-legacy --single-branch https://github.com/laxmimerit/orion-customer-support-agent.git orion-legacy
```

Follow that branch's README to restore your personal legacy database and run the inherited app. Keep private configuration and credentials out of Git. The hosted reference is https://orion-legacy.vercel.app.

For the replacement, use a separate workspace that starts from the `course-start` tag (cloning `main` would give you the finished code):

```sh
git clone --branch course-start https://github.com/laxmimerit/orion-customer-support-agent.git orion-customer-support-agent
cd orion-customer-support-agent
git switch -c section-8
```

Each section of the course is built on its own branch (`section-8`, `section-9`, …), carrying in your investigation notes and reviewed requirements/design. A section's branch reaches `main` through a pull request once its checks pass, and `main` is what gets deployed. `course-start` marks the documentation-only starting point; `main` holds the finished build. Do not copy the legacy application into `main` as the replacement scaffold.

The course covers a new FastAPI backend, Next.js frontend, checked SQL analysis, a deliberate MySQL-to-PostgreSQL-compatible migration, evaluated retrieval and a reviewed email/communication workspace.

A branch is not an access boundary: people with repository access can inspect both branches and history. The release will deliberately provide the inherited legacy source as well as the course implementation. Never commit private environment files, account passwords, provider keys or mailbox tokens on either branch.

## Claude Code plugin

This repository is also a Claude Code marketplace. It offers `orion-kit`, which bundles the Orion skills, agents and hooks for other teams. See [plugins/orion-kit/README.md](plugins/orion-kit/README.md) for what's inside and how to install it.

Orion and its historical records are synthetic course material.
