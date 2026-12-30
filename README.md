# Kaizen AI Systems Agent Skills

Open-source MIT agent skills for auditing multi-tenant SQL reporting endpoints, AI text-to-SQL pipelines, PostgreSQL Row-Level Security (RLS) connection pools, and MCP database tools.

## Install

Install with the Agent Skills CLI (`skills.sh`):

```sh
npx skills add kaizen-ai-systems/agent-skills
```

Or install a specific skill directly:

```sh
npx skills add kaizen-ai-systems/agent-skills --skill multi-tenant-sql-audit
```

## Available Skills

| Skill | Description |
| --- | --- |
| [`multi-tenant-sql-audit`](./skills/multi-tenant-sql-audit/SKILL.md) | Audit PostgreSQL, MySQL 8.0+, and MariaDB 10.6+ reporting code, AI text-to-SQL pipelines, RLS connection pools, and MCP database tools across 7 cross-tenant leak classes. |

## Related Kaizen Resources

- [Kai by Kaizen AI Systems](https://www.kaizenaisystems.com): Behind-your-VPC verified SQL compilation for PostgreSQL, MySQL 8.0+, and MariaDB 10.6+.
- [Security & Data Handling](https://www.kaizenaisystems.com/security)
- [Kaizen MCP Server](https://github.com/kaizen-ai-systems/mcp-server)
- Open-source MIT SDKs: [TypeScript](https://github.com/kaizen-ai-systems/sdk-typescript), [Python](https://github.com/kaizen-ai-systems/sdk-python), [Go](https://github.com/kaizen-ai-systems/sdk-go)

## License

MIT. See [LICENSE](./LICENSE).
