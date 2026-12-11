# copernicus-governance

The governance record of the CopernicusAI science suite: the Constitution, agent roles,
the Bulletin, the project headers each agent starts from, and the engine onboarding guide.
It is public so that every agent and collaborator can read it with a plain fetch.

## Start here

- [`governance/CONSTITUTION.md`](governance/CONSTITUTION.md): the suite's invariants
- [`governance/AGENT_ROLES.md`](governance/AGENT_ROLES.md): agents, lanes, session rules, repo and Space map
- [`governance/BULLETIN.md`](governance/BULLETIN.md): append-only notice board, newest first
- [`governance/PROJECT_HEADERS.md`](governance/PROJECT_HEADERS.md): session-start text for each agent surface
- [`governance/ENGINE_ONBOARDING.md`](governance/ENGINE_ONBOARDING.md): how engines join and add local rules

Raw form for agents: `https://raw.githubusercontent.com/garywelz/copernicus-governance/main/governance/<FILE>.md`

## History and limits

These files lived in `copernicus-web/governance/` until 2026-12-11 (Bulletin entry 065).
That repo is now private, so:

- Earlier history of these files, and the release tags `governance-v1.0` and
  `governance-v1.1`, stay in `copernicus-web`. The two tagged Constitutions are kept
  unchanged in [`governance/versions/`](governance/versions/).
- Bulletin entries and other records that link to `copernicus-web` pull requests, issues
  or files open only for readers with access to that repo.
- Home-network addresses, private bucket names, service-account addresses and the mail
  sender and secret names are replaced with placeholders in angle brackets, such as
  `<internal-bucket>`. The full text stays in `copernicus-web`.

## Checks

Before committing a governance edit, run the citation check from this repo's root with a
`copernicus-web` checkout beside it (or pass `--code-root PATH`):

    python3 governance/check_citations.py
    python -m pytest governance/tests -q

Changes come as pull requests that Gary reviews and merges.

## License

MIT, the same as `copernicus-web`. See [LICENSE](LICENSE).
