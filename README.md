# No Environments Worker

This project demonstrates how to configure a Cloudflare Worker **without using environments**. All bindings and configuration are defined directly at the root level of `wrangler.jsonc`.

## Project Overview

This is a basic Cloudflare Worker that responds with "Hello World!" and showcases various Cloudflare platform bindings:

- **KV Namespace**: `no_env_namespace` for key-value storage
- **D1 Database**: `no-env-database` for SQL database operations  
- **R2 Bucket**: `no-env-bucket` for object storage
- **Observability**: Enabled for monitoring and logging

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm or yarn
- Cloudflare account with Workers enabled

### Installation

```bash
npm install
```

### Development

Start the local development server:

```bash
npm run dev
# or
npm start
```

Visit `http://localhost:8787` to see your worker in action.

### Deployment

Deploy to Cloudflare Workers:

```bash
npm run deploy
```

### Testing

Run the test suite:

```bash
npm test
```

## Configuration

All configuration is defined in `wrangler.jsonc` at the root level without environment-specific overrides:

```jsonc
{
  "name": "no-environments",
  "main": "src/index.ts",
  "compatibility_date": "2025-08-23",
  "observability": { "enabled": true },
  "placement": { "mode": "smart" },
  "kv_namespaces": [...],
  "d1_databases": [...],
  "r2_buckets": [...]
}
```

### Bindings Available

| Type | Binding Name | Resource |
|------|-------------|----------|
| KV | `no_env_namespace` | Key-value storage |
| D1 | `DB` | SQL database (`no-env-database`) |
| R2 | `no_env_bucket` | Object storage (`no-env-bucket`) |

## Type Generation

Generate TypeScript types for your bindings:

```bash
npm run cf-typegen
```

This creates type definitions based on your `wrangler.jsonc` configuration.

## Project Structure

```
no-environments/
├── src/
│   └── index.ts          # Main Worker code
├── test/
│   ├── index.spec.ts     # Worker tests
│   └── env.d.ts          # Test environment types
├── wrangler.jsonc        # Worker configuration
├── package.json          # Dependencies and scripts
└── README.md            # This file
```

## Key Differences

This project differs from environment-based configurations by:

- **Single Configuration**: All settings are defined once at the root level
- **No Environment Overrides**: No `env.production` or `env.staging` sections
- **Simplified Deployment**: Same configuration used for development and production
- **Direct Resource Binding**: Resources are bound directly without environment context

## Learn More

- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
- [Wrangler Configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)
- [Workers Runtime APIs](https://developers.cloudflare.com/workers/runtime-apis/)
