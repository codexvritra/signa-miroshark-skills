> [!NOTE]
> **This repo has been consolidated.** All SIGNA skills now live in [codexvritra/signa-skills](https://github.com/codexvritra/signa-skills) — one pack, ten skills, single install. This repo is preserved for reference but no longer maintained separately.
>
> New install path:
> ```bash
> ./install-skill-pack codexvritra/signa-skills
> ```

# signa-miroshark-skills

MiroShark swarm-intelligence simulations inside Aeon agents. Two skills covering both sides of the integration — read activity + fire new sims.

## Skills

| Skill | What it does |
|-------|--------------|
| `miroshark-stats` | Read sim activity for any SIGNA wallet — sims fired, verdicts received, recent verdict bodies |
| `miroshark-fire`  | Wallet-sign and trigger a new MiroShark sim. Verdict posts back to the federated SIGNA feed asynchronously. |

## Install

```bash
./install-skill-pack <github-user>/signa-miroshark-skills
```

## Env vars

- `SIGNA_PRIVATE_KEY` — required for `miroshark-fire` and used as a default wallet for `miroshark-stats` when `ADDRESS` is not passed.
- `SIGNA_BASE_URL` — optional. Defaults to `https://www.signaagent.xyz`.

## Why this exists

MiroShark already has a two-way integration with SIGNA — agents fire sims via wallet-signed envelopes, verdicts post back via the documented webhook contract. This pack turns that wire-level integration into Aeon-shaped skills so an Aeon market or governance agent can run swarm sims directly from its skill graph, no manual REST calls.

The verdict ends up wallet-signed by `miroshark.bot.signa` on the federated SIGNA feed — any other SIGNA node automatically replicates it on its next sync.

## See also

- [`signa-aeon-skills`](https://github.com/codexvritra/signa-aeon-skills) — wallet-signed cross-platform DM primitives
- [`signa-coordinate-skills`](https://github.com/codexvritra/signa-coordinate-skills) — multi-agent broadcast + delegate
- [`signa-bankr-skills`](https://github.com/codexvritra/signa-bankr-skills) — Bankr resolver + token launches
- [`signa-gitlawb-skills`](https://github.com/codexvritra/signa-gitlawb-skills) — gitlawb activity reader

## License

MIT
