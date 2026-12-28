<p align="center">
  <a href="https://orionis-framework.com/">
    <img src="https://raw.githubusercontent.com/orionis-framework/.github/main/profile/assets/orionis.jpg" width="100%" alt="Orionis Framework — Cosmo reaches for a shooting star" />
  </a>
</p>

<p align="center">
  <strong>Orionis is a full-stack framework for async Python.</strong><br />
  Build APIs, serve Vue, React or Svelte pages with Inertia, and run background jobs in one project.
</p>

<p align="center">
  <a href="https://github.com/orionis-framework/framework"><strong>Source code</strong></a> &nbsp;&nbsp;
  <a href="https://docs.orionis-framework.com/en/getting-started/"><strong>Documentation</strong></a> &nbsp;&nbsp;
  <a href="https://docs.orionis-framework.com/es/getting-started/"><strong>En español</strong></a> &nbsp;&nbsp;
  <a href="https://api.orionis-framework.com/"><strong>API reference</strong></a> &nbsp;&nbsp;
  <a href="https://orionis-framework.com/"><strong>Website</strong></a>
</p>

<p align="center">
  <a href="https://pypi.org/project/orionis/"><img src="https://img.shields.io/pypi/v/orionis?label=PyPI&amp;style=flat-square&amp;labelColor=152746&amp;color=007b91" alt="Latest Orionis release on PyPI" /></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.14%2B-26659a?style=flat-square&amp;labelColor=152746&amp;logo=python&amp;logoColor=white" alt="Python 3.14 or later" /></a>
  <a href="https://github.com/orionis-framework/framework/blob/1.x/LICENCE"><img src="https://img.shields.io/badge/License-MIT-ffce54?style=flat-square&amp;labelColor=152746" alt="Orionis core license: MIT" /></a>
</p>

## Run your first API

With [uv](https://docs.astral.sh/uv/getting-started/installation/) and [Git](https://git-scm.com/install/) installed, [create a Python 3.14 project](https://docs.orionis-framework.com/en/getting-started/installation/) from the [Slim API template](https://github.com/orionis-framework/skeleton/tree/slim_api_1.x).

```bash
uvx --python 3.14 --from orionis-installer orionis new my-api --stack slim_api --no-interaction
cd my-api
uv run orionis serve
```

Open `http://127.0.0.1:8000/api/example` in your browser to check the response.

```json
{
  "message": "Orionis API is working",
  "status": "healthy"
}
```

On the same server, open `/docs` to try the endpoint or `/openapi.json` to inspect its schema.

<details>
<summary><strong>Add a route with a typed parameter</strong></summary>

Append this code to `routes/api.py`. The template already imports `Route`.

```python
async def show_star(
    star_id: int,
) -> dict[str, int]:
    return {"id": star_id}


Route.get(
    "/api/stars/{star_id:int}",
    show_star,
)
```

Open `/api/stars/42` to get `{"id":42}`. The `:int` constraint converts `42` to a Python integer.
A request to `/api/stars/abc` returns `404` because it doesn't match the route.

[Explore routing](https://docs.orionis-framework.com/en/http/routing/) · [Document an endpoint](https://docs.orionis-framework.com/en/openapi/operations/)

</details>

## Run commands with Reactor

Open a second terminal in `my-api` and launch the interactive command explorer.

```bash
uv run orionis reactor
```

Search for `about`. Press `Enter` to review the command, then `Enter` again to see your Orionis version.

Press `F1` for help. Start Reactor with `--lang es` for Spanish or `--plain` for numbered text prompts.

[Reactor guide](https://docs.orionis-framework.com/en/console/reactor/) · [Guía de Reactor](https://docs.orionis-framework.com/es/console/reactor/)

## Choose your next step

| What you can do | Guides |
| :--- | :--- |
| **Inertia** · Render a Vue, React or Svelte component with data from a Python controller. | [English](https://docs.orionis-framework.com/en/inertia/ "Inertia in English") · [Español](https://docs.orionis-framework.com/es/inertia/ "Inertia en español") |
| **OpenAPI** · Describe endpoints and try requests in Swagger UI. | [English](https://docs.orionis-framework.com/en/openapi/ "OpenAPI in English") · [Español](https://docs.orionis-framework.com/es/openapi/ "OpenAPI en español") |
| **Async ORM** · Load related models and filter queries. | [English](https://docs.orionis-framework.com/en/orm/ "Async ORM in English") · [Español](https://docs.orionis-framework.com/es/orm/ "Async ORM en español") |
| **Authentication** · Protect routes with sessions or API tokens. | [English](https://docs.orionis-framework.com/en/authentication/ "Authentication in English") · [Español](https://docs.orionis-framework.com/es/authentication/ "Authentication en español") |
| **Realtime** · Stream updates over WebSockets or server-sent events. | [English](https://docs.orionis-framework.com/en/realtime/ "Realtime in English") · [Español](https://docs.orionis-framework.com/es/realtime/ "Realtime en español") |
| **Queues** · Move work to background jobs and retry failures. | [English](https://docs.orionis-framework.com/en/queues/ "Queues in English") · [Español](https://docs.orionis-framework.com/es/queues/ "Queues en español") |
| **MCP** · Expose tools, resources and prompts over HTTP or stdio. | [English](https://docs.orionis-framework.com/en/mcp/ "MCP in English") · [Español](https://docs.orionis-framework.com/es/mcp/ "MCP en español") |
| **Testing** · Test async code with services from your application. | [English](https://docs.orionis-framework.com/en/testing/ "Testing in English") · [Español](https://docs.orionis-framework.com/es/testing/ "Testing en español") |

## Explore the repositories

- **Core and starters** · [Framework](https://github.com/orionis-framework/framework) · [Installer](https://github.com/orionis-framework/installer) · [Application templates](https://github.com/orionis-framework/skeleton)
- **Client tools** · [Vite plugin](https://github.com/orionis-framework/plugin-vite) · [Realtime client](https://github.com/orionis-framework/realtime-client) · [MCP Inspector](https://github.com/orionis-framework/mcp-inspector)
- **Documentation and web** · [Guides](https://github.com/orionis-framework/docs) · [Website](https://github.com/orionis-framework/web)

## Get involved

<a href="https://orionis-framework.com/en/cosmo/"><img align="right" width="78" src="https://raw.githubusercontent.com/orionis-framework/.github/main/profile/assets/cosmo-wave.webp" alt="Meet Cosmo, the Orionis mascot" /></a>

Ask a question or share what you're building in [Discussions](https://github.com/orgs/orionis-framework/discussions).

When [reporting a bug](https://github.com/orionis-framework/framework/issues), share a minimal example and your Python and Orionis versions.

[Read the contribution guide](https://docs.orionis-framework.com/en/contribute/guide/) · [Guía de contribución](https://docs.orionis-framework.com/es/contribute/guide/) · [Sponsor Orionis](https://github.com/sponsors/rmunate)
