# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This project is Postiz, a tool to schedule social media and chat posts to 28+ channels.
You can add posts to the calendar, they will be added into a workflow and posted at the right time.
You can find things like:
- Schedule posts
- Calendar view
- Analytics
- Team management
- Media library

This project is a monorepo with a root only package.json of dependencies.
Made with PNPM.
We have 3 important folders

- apps/backend - this is where the API code is (NESTJS)
- apps/orchestrator - this is temporal, it's for background jobs (NESTJS) it contains all the workflows and activities
- apps/frontend - this is the code of the frontend (Next.js, React). `apps/frontend/AGENTS.md` warns that this Next.js version has breaking changes: read `node_modules/next/dist/docs/` before writing Next-specific code.
- /libraries contains a lot of services shared between backend and orchestrator and frontend components.
- Smaller apps: apps/commands (NestJS CLI commands), apps/extension (Vite Chrome extension), apps/sdk (published `@postiz/node` SDK).

## Commands (run from repo root)

- `pnpm install` (postinstall runs `prisma-generate`)
- `pnpm run dev` - extension + orchestrator + backend + frontend in parallel; `pnpm run dev-backend` - backend + frontend only; single app: `pnpm run dev:backend|dev:frontend|dev:orchestrator`
- `pnpm run dev:docker` - starts the local infra from `docker-compose.dev.yaml`
- `pnpm run build` (frontend, backend, orchestrator, sequentially); single app: `pnpm run build:backend|build:frontend|build:orchestrator|build:extension`
- `pnpm test` - Jest via NX (`getJestProjects()`), with coverage. Single test: `pnpm exec jest path/to/file.spec.ts` or `-t "name"`
- Prisma (pinned to 6.5.0, schema at `libraries/nestjs-libraries/src/database/prisma/schema.prisma`): `pnpm run prisma-generate`, `prisma-db-push`, `prisma-db-pull`, `prisma-reset`. There is no migrations folder, schema changes are applied with `db push`, which is why schema changes need extra care in production.
- Config comes from a root `.env` (see `.env.example`; keep it updated when adding variables). Dev scripts load it via `dotenv -e ../../.env`.
- Conventional commits (`feat:`, `fix:`, `chore:`).

## Architecture

- **Request path**: `apps/backend/src/api/routes` (internal API used by the frontend) and `apps/backend/src/public-api/routes` (public API/SDK) are thin controllers. The logic lives in `libraries/nestjs-libraries/src` (e.g. `database/prisma/<domain>` holds repository + service + module per domain, `dtos`, `services`).
- **Background work**: posting is not done in the backend. Scheduling a post starts a Temporal workflow in `apps/orchestrator/src/workflows` (post workflows in `post-workflows/`, plus refresh-token, autopost, digest email, media processing, etc.), which calls activities in `apps/orchestrator/src/activities`. Temporal client wiring is in `libraries/nestjs-libraries/src/temporal`. Redis is used for caching and queues.
- **Social providers**: each channel is a class in `libraries/nestjs-libraries/src/integrations/social/*.provider.ts` implementing `social.integrations.interface.ts`, registered through `integrations/integration.manager.ts`. Token refresh and missing-scope handling live in `refresh.integration.service.ts` and `integration.missing.scopes.ts`. Provider-specific behaviour goes in the provider, never in generic code (see the rules below).
- **AI/agent/MCP**: `libraries/nestjs-libraries/src/chat` (Mastra-based agent, MCP server, tools in `chat/tools`) and `agent/` expose Postiz functionality to AI agents. New tools must follow the data-exposure rules below.
- **Frontend**: routing in `apps/frontend/src/app`, components in `apps/frontend/src/components`, shared UI in `components/ui`; shared React code in `libraries/react-shared-libraries`, fetch helpers in `libraries/helpers`.

We are using only pnpm, don't use any other dependency manager.
Never install frontend components from npmjs, focus on writing native components.

The project uses tailwind 3, before writing any component look at:
- /apps/frontend/src/app/colors.scss
- /apps/frontend/src/app/global.scss
- /apps/frontend/tailwind.config.js

All the --color-custom* are deprecated, don't use them.

And check other components in the system before to get the right design.

When working on the backend we need to pass the 3 layers:
DTO >> Controller >> Service >> Repository (no shortcuts)
In some cases we will have
DTO >> Controller >> Manager >> Service >> Repository.

Most of the server logic should be inside of libs/server.
The backend repository is mostly used to write controller, and import files from libs.server.

For the frontend follow this:
- Many of the UI components lives in /apps/frontend/src/components/ui
- Routing is in /apps/frontend/src/app
- Components are in /apps/frontend/src/components
- always use SWR to fetch stuff, and use "useFetch" hook from /libraries/helpers/src/utils/custom.fetch.tsx

When using SWR, each one have to be in a separate hook and must comply with react-hooks/rules-of-hooks, never put eslint-disable-next-line on it.

It means that this is valid:
const useCommunity = () => {
   return useSWR....
}

This is not valid:
const useCommunity = () => {
  return {
    communities: () => useSWR<CommunitiesListResponse>("communities", getCommunities),
    providers: () => useSWR<ProvidersListResponse>("providers", getProviders),
  };
}

- Linting of the project can run only from the root.
- Use only pnpm.
- Never use RAW SQL queries, always use Prisma.
- The system is in production with many users, if you want to change something, you need to be sure that you are not breaking anything for existing users and a migration might be needed
- Whenever you generate a PR, PR description, or similar, **always** follow the PR Template (.github/PULL_REQUEST_TEMPLATE.md)
- Every PR description **must** contain a `# QA` section with real, numbered steps a reviewer can follow to verify the change (setup, action, expected result), written so they can be run without asking the author anything. This is not optional and applies to humans and agents alike, including one-line fixes. The section is extracted verbatim and shown on the review board, so:
  - Use the exact heading `# QA` (`# Testing`, `# Test plan`, `# How to test`, `# How to verify`, `# Verification`, `# Steps to test` and `# Manual testing` are also recognised, but prefer `# QA`). The whole heading must match, so something like `## Testing philosophy` is not picked up.
  - Never leave the template placeholder in place, and never write `N/A`, `TBD`, `todo`, `none` or a bare empty checkbox as the whole section - those all count as no QA at all and the board will show the PR as missing testing notes.
  - Steps inside a fenced code block are ignored, so keep them as plain numbered lines. Write each step as a numbered checkbox (`1. [ ] step`) so a reviewer can tick it off while working through it - the numbering is what the board extracts, the checkbox is for the reviewer.
- Every PR description **must** answer `# What kind of change does this PR introduce?` with actual detail, not just a category. `Bug fix.` / `Feature.` on its own is not acceptable. State the type, the area it touches (backend, frontend, orchestrator, a specific provider or screen), and in one to three sentences what concretely changed and where - the key function, endpoint, file or field - plus what deliberately stayed the same. A reader should understand the change from this section alone, without opening the diff.
- Avoid as much as possible creating new files with pure logic of algorithms, it's usually wrong
- When you write code, make sure that what you add looks like something similar somewhere else in the code, don't make weird patterns
- When you finished running, run another agents that matches the new code with the existing system code, to see that it looks similar and is not a weird pattern.
- Workflows files can never be changed if they are already in origin/main, because changing a workflow will fail all its activities, instead create a new workflow with the version, and everywhere the workflow being called, change it to the new workflow version.
- Workflows activities parameters cannot be changed, as it will break the workflow, if we need to change the parameters, if we need to change the parameters, we need to create a new activity with the new parameters, and then create a new workflow that uses the new activity.
- Code must always be generic, there can't be a way that a specific logic, let's say facebook or instagram, appear in a file that use a generic logic, instead, we need to edit the interface of the provider, add another function, and then generically call it from the generic code, and then implement the specific logic in the provider implementation. we can't have something like if(facebookProvider) {} inside a non facebook provider file.
- Before adding a field to a shared repository/service `select` or changing a shared method's return shape, grep for all its consumers (frontend, public API, MCP/agent tools, orchestrator, webhooks) and confirm the change is intended for each.
- Exposing a stored field to a new external surface (public API, MCP, webhooks) is a data-exposure decision — ask first, and check what existing production rows hold for that column before shipping it.
- Never silently change the meaning or format of a value persisted in an existing DB column; that affects every reader and all historical rows, so ask first. 
- Never return a raw Prisma row from a model that holds credentials (`Integration`, `User` and similar) in a controller response. Repository writes on those models must use a `select` with only the fields the caller needs (like `setTimes` with `select: { id: true }`), or the controller returns nothing. This applies even where nearby code looks different.
- Be extra careful with code invoked by webhooks of external systems (Stripe, RevenueCat and other payment providers), including everything they call down the stack (e.g. `SubscriptionService.createOrUpdateSubscription`, `modifySubscription`, `deleteSubscription`). That code must not throw exceptions: never add a `throw`, and wrap any call that can fail (DB, provider API) so a failure is caught and logged instead of propagating. A webhook that throws leaves billing state half-applied for a paying customer.
