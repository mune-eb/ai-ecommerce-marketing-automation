# AI-Powered E-Commerce Marketing Automation

An end-to-end Make.com workflow that automates e-commerce product sourcing and Facebook marketing content creation.

## Workflow

1. Authenticate with the eBay API using OAuth 2.0 and retrieve product listings.
2. Select a product, extract its metadata, and download its reference image.
3. Generate a Facebook caption and two visual concepts using Groq language and vision models.
4. Convert image concepts into structured JSON and iterate over them.
5. Generate two product advertising images using Cloudflare Workers AI (FLUX.2 Klein).
6. Log image-generation HTTP status codes, API errors, file sizes, and timestamps in a Make data store.
7. Aggregate successful image responses and publish a Facebook photo post only when at least two images are available.

## Technology stack

- Make.com – workflow orchestration, JSON parsing, iteration, aggregation and data stores
- eBay Browse API – product sourcing and OAuth 2.0 authentication
- Groq – LLM caption generation and vision-based prompt generation
- Cloudflare Workers AI – FLUX.2 Klein image generation
- Facebook Pages – automated photo publishing

## Reliability and safeguards

- Fallback to an alternative product image when the primary image URL is missing.
- Structured API diagnostic logging.
- HTTP 200 filtering before image aggregation.
- Conditional publishing to prevent incomplete photo posts.

## Repository contents

`ecommerce-marketing-workflow.blueprint.json` – anonymized Make.com scenario export for technical review.

## Setup

Import the blueprint into Make.com and configure your own eBay, Groq, Cloudflare and Facebook connections. Create and map a Make data store, replace the Cloudflare account and Facebook page placeholders, and validate the scenario using a test destination before enabling live publishing.

The export excludes original connection references and account-specific identifiers and original store branding. It is not a turnkey deployment; configuration and testing are required. Use only product imagery you have permission to reuse.
