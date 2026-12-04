# PixelFlow for Hermes Agent

Server-side conversion tracking for Meta, Google Ads, TikTok, ChatGPT Ads, Snapchat, Reddit and Pinterest. No tag manager, and no developer needed. The plugin connects Hermes to the PixelFlow MCP server at https://api.pixelflow.so/mcp and adds three skills: set up tracking, audit tracking, and a weekly report.

After installing, sign in with your normal PixelFlow login and click Allow (OAuth). No token is pasted, and the plugin stores no credential itself: Hermes keeps the OAuth token.

## What the plugin does

- Network: it calls one endpoint, https://api.pixelflow.so/mcp (Streamable HTTP). Nothing else.
- No Python, hooks, middleware, shell commands, background processes or telemetry. It is an MCP server declaration plus three Markdown skills.
- Reads events, attribution, visitor journeys and site status. Edits (triggers, blocking rules, site fields, pixel labels, integrations) are shown first and wait for your approval.
- Never touches your ad accounts (no campaign, budget or ad changes), your website code, tokens or passwords, or raw visitor email, phone or name. Those stay hashed.

## Website visitors, notice and consent

PixelFlow records events, such as page views, form submissions and purchases, from visitors to websites the customer owns or manages, and sends them to the ad platforms the customer connects. It does not record the person using Hermes, and it does not read Hermes conversations.

Website visitors must be told about this tracking. The PixelFlow Terms (https://pixelflow.so/terms) make the site owner responsible for giving visitors all required privacy notices and obtaining any required consent before tracking starts. Consent mode is on by default.

Plans from $29/month with a 7-day free trial; MCP access is included on every plan.

Documentation and tool reference: https://github.com/PixelFlow-org/mcp
