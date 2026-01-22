# GitHub CLI Proxy Cloudflare Worker - Implementation Plan

## Overview

Create a Cloudflare Worker that proxies both GitHub CLI (`gh`) API calls and Git Smart HTTP operations (clone, push, pull, fetch).

## Architecture

The worker acts as a transparent reverse proxy with two routing paths:
- **API requests** → `api.github.com` (REST + GraphQL)
- **Git operations** → `github.com` (Smart HTTP protocol)

```
┌─────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  gh CLI /   │────▶│  Cloudflare Worker   │────▶│  GitHub API /   │
│  git client │◀────│  (Proxy)             │◀────│  github.com     │
└─────────────┘     └──────────────────────┘     └─────────────────┘
```

## File Structure

```
gh-cli-proxy-cloudflare-worker/
├── src/
│   ├── index.ts              # Main entry point - request router
│   ├── handlers/
│   │   ├── api.ts            # GitHub API proxy (REST + GraphQL)
│   │   ├── git.ts            # Git Smart HTTP proxy
│   │   └── cors.ts           # CORS handling
│   └── utils/
│       └── routing.ts        # URL routing utilities
├── test/
│   └── routing.test.ts       # Unit tests
├── wrangler.toml             # Cloudflare Worker config
├── package.json
├── tsconfig.json
└── README.md
```

## URL Routing Strategy

| Request Pattern | Route | Target |
|-----------------|-------|--------|
| `/{owner}/{repo}.git/info/refs?service=git-upload-pack` | GIT | github.com |
| `/{owner}/{repo}.git/git-upload-pack` | GIT | github.com |
| `/{owner}/{repo}.git/git-receive-pack` | GIT | github.com |
| `/graphql` | API | api.github.com |
| `/repos/*`, `/user/*`, `/users/*`, `/orgs/*` | API | api.github.com |

## Implementation Steps

### Step 1: Project Setup
- Initialize with `npm create cloudflare@latest` or manual setup
- Configure `wrangler.toml`, `tsconfig.json`, `package.json`
- Install dependencies: `wrangler`, `@cloudflare/workers-types`, `typescript`, `vitest`

### Step 2: URL Routing (`src/utils/routing.ts`)
- Implement `determineRouteType()` to classify requests as API or GIT
- Detect Git operations via URL patterns and `?service=` query param

### Step 3: API Handler (`src/handlers/api.ts`)
- Forward requests to `api.github.com`
- Preserve `Authorization`, `Content-Type`, `Accept` headers
- Stream responses without buffering

### Step 4: Git Handler (`src/handlers/git.ts`)
- Forward requests to `github.com`
- Preserve Git-specific headers: `Authorization`, `Git-Protocol`, `Content-Type`
- Critical: Stream binary pack data without modification
- Set `Cache-Control: no-cache` per Git protocol spec

### Step 5: CORS Handler (`src/handlers/cors.ts`)
- Handle OPTIONS preflight requests
- Add CORS headers to responses
- Expose rate limit headers

### Step 6: Main Router (`src/index.ts`)
- Route requests based on URL classification
- Handle errors with proper 502 responses

## Client Configuration

### gh CLI
```bash
export GH_HOST=your-worker.workers.dev
export GH_TOKEN=ghp_your_token
gh api /user  # Test
```

### Git
```bash
# URL rewriting (recommended)
git config --global url."https://your-worker.workers.dev/".insteadOf "https://github.com/"

# Credentials
echo "https://USERNAME:ghp_token@your-worker.workers.dev" >> ~/.git-credentials
git config --global credential.helper store
```

## Known Limitations

| Limitation | Impact | Workaround |
|------------|--------|------------|
| Worker timeout (30s) | Large repos may timeout | Use shallow clones (`--depth 1`) |
| Body size limit (100MB free) | Large pushes may fail | Split into smaller commits |
| HTTPS only | No SSH support | Use HTTPS protocol |
| Git LFS | Not supported | Requires additional config |

## Verification Plan

1. **Unit Tests**: Run `npm test` to verify routing logic
2. **Local Dev**: Run `npm run dev` (wrangler dev)
3. **API Test**:
   ```bash
   curl -H "Authorization: Bearer $GH_TOKEN" https://your-worker.workers.dev/user
   ```
4. **Git Clone Test**:
   ```bash
   git clone https://your-worker.workers.dev/octocat/Hello-World.git
   ```
5. **gh CLI Test**:
   ```bash
   GH_HOST=your-worker.workers.dev gh repo list
   ```
6. **Push Test** (on a test repo):
   ```bash
   echo "test" >> README.md && git commit -am "test" && git push
   ```

## Security Notes

- Tokens are forwarded but never logged or stored
- Consider restricting CORS origins in production
- Worker is stateless - no credential storage
