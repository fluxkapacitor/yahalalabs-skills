# Yahala Labs Agent Skills

Official AI agent skills for products built by **Yahala Labs** (Detroit, Michigan).

Install all skills with a single command:

```sh
npx skills add fluxkapacitor/yahalalabs-skills
```

Or install an individual skill:

```sh
npx skills add fluxkapacitor/yahalalabs-skills --skill par
npx skills add fluxkapacitor/yahalalabs-skills --skill keepfleet
```

## Available Skills

| Skill | Product | Remote MCP Endpoint | Official MCP Registry |
|---|---|---|---|
| [`par`](./skills/par/SKILL.md) | [Par](https://usepar.app) — Shared expense ledger, bill splitting, budgets, and settlements for couples, roommates, and trips | `https://usepar.app/mcp` | `app.usepar/par` |
| [`keepfleet`](./skills/keepfleet/SKILL.md) | [keepfleet](https://keepfleet.app) — Headless device manager for Raspberry Pis, kiosks, NAS boxes, and LAN gear | `https://keepfleet.app/mcp` | `app.keepfleet/keepfleet` |

## License

MIT
