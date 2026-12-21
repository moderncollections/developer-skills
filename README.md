# Modern Collections developer skills

Use these two [Agent Skills](https://skills.sh/docs/cli) to look up integration instructions or check your sandbox plan before connecting an account.

| Skill | Example request |
| --- | --- |
| [Guide search](skills/modern-collections-guides/SKILL.md) | “Which OAuth scopes does Modern Collections support? Cite the public guide.” |
| [Sandbox check](skills/modern-collections-sandbox/SKILL.md) | “Check my sandbox hostnames and verify the fee calculation in the public recovery example.” |

## Install

Review the files above. With the Skills CLI, run this in the project that needs the skills.

```sh
npx skills add moderncollections/developer-skills --project --skill modern-collections-guides --skill modern-collections-sandbox
```

You can also copy either skill folder into your client's skills directory. The files contain Markdown instructions only. Your client needs access to the [public guides](https://moderncollections.io/mcp.md) or the [fixed example](https://moderncollections.io/sandbox/v1/recovery-estimate.json) to check a live response. Both work without signing in.

Keep tokens, customer records and invoice details out of prompts. The sandbox check leaves authenticated requests and outreach untested. See [Security](SECURITY.md) and the [Apache 2.0 license](LICENSE).
