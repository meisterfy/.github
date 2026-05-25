# Meisterfy

![Meisterfy](./assets/banner.webp)

## What is this?

> The **ultimate marketing management platform for agencies**. With native AI-assisted operations.

**Meisterfy** is an open-source platform designed for agencies to scale their own and their clients' marketing operations. Through a unified, intuitive, and high-performance interface, the platform centralizes social media scheduling, paid traffic management, and intelligent content generation.

Built with an architecture based on *native multi-tenancy*, every client within your agency operates in a perfectly isolated environment. Meisterfy's greatest breakthrough is its native **MCP (Model Context Protocol) Server**: it empowers autonomous AI agents to read metrics and operate marketing campaigns programmatically.

**Note:** Open alpha will be released in late **July 2026**.

**Hint:** Visual person? Check the [screenshots](./assets/screenshots) of the project. Sensitive content blurred.

## What does the platform do?

Meisterfy was designed to be the _brain_ behind marketing operations. The platform natively delivers:
  
### Social Media Management

![Social Media](./assets/screenshots/social-media-01.webp)

- **Visual Planning:** A comprehensive calendar for visualizing, managing drafts, and tracking publications.
- **Approval Workflow:** Post status transitions (_draft_ → _approved_ → _scheduled_ → _published_) to guarantee quality and security before publishing.
- **Meta Publishing (Facebook & Instagram):** Seamless connection with Meta accounts for native publishing through OAuth2 flows. If an agency is approved on Meta through Meisterfy, all other agencies using the platform will be able to get approved.
- **Cloud Media:** Upload and manage images and videos with optimized storage via S3/R2.

### Performance & Traffic

![Google Ads](./assets/screenshots/google-ads-02.webp)

- **Real-Time Monitoring:** Track live metrics for campaigns, ad groups, search terms, and bidding criteria.
- **180 day default rule:** Don't worry about the API quota, Meisterfy automatically prunes the metrics of the last 180 days, creating internal data for advanced analysis. You can change, enable or disable this in settings.
- **Direct Ads Actions:** Pause/enable campaigns, adjust daily budgets, insert negative keywords, modify ad schedules and create extensions directly through Meisterfy.
- **Data Consolidation (Monitoring):** Daily collection and storage of metrics in our own database for lightning-fast queries, saving Google API quota and ensuring reliable historical data.

### Automation and Native AI

AI is everywhere, and we use it to make your life easier. Not only to generate content and ideas, but to get deep technical insights. AI here is used to make your work faster and your clients happier.

![AI Generated Content](./assets/screenshots/social-media-02.webp)

- **AI Posts Generation:** Create social media posts with high fidelity, with _primary persona_, _brand tone_, _brand instructions_, and _default hashtags_. One by one, or batch creation.
- **AI Reports:** Create detailed AI Reports based on the metrics collected from the platform. Create custom reports or scheduled reports, sent by email.
- **Advanced MCP Integration:** External AI agents can authenticate and access client data to _extract reports_, diagnose campaign anomalies, _adjust budgets_, and even manage posts, all via structured API calls secured by private keys and strict permission scopes.

### Project Settings

UI First, logic second. You can configure almost every part of the project without editing the code. It's all about **user experience**, no code required.

![Google Ads Settings](./assets/screenshots/settings-google-ads.webp)

Some things you can configure, in settings:

- **General:** Set up the brand identity, define the brand name, niche, primary language, location, target persona, brand tone, custom AI instructions, default hashtags.
- **Google Ads:** Configure data sync behavior, enable automated AI Reports _(daily, weekly, or monthly)_ with customizable prompts, set up the guardrails for autonomous campaign adjustments _(max increase/decrease in % and $, minimum campaign age, and interval between adjustments)_.
- **Social:** Connect and manage your social accounts _(like Meta Pages and Instagram)_, and toggle Social Monitoring to enable insights sync and automated AI reports for social metrics.
- **Audit:** A complete audit log of all actions taken in the tenant. View timestamps, users, specific actions, and drill down into a diff of the exact changes made to any entity.
- **Users:** Manage your team, invite new members, assign roles, set their language preferences, edit details, or temporarily deactivate/reactivate user accounts.
- **Roles:** Fine-tune access control, create custom roles and assign precise permissions grouped by context, such as _Content_, _Advertising_, _Users_, _Integrations_.
- **MCP:** Manage Model Context Protocol access. Generate new API keys for external AI agents, set scopes _(`readonly`, `editor`, or `admin`)_, set expiration dates, and revoke keys.

## The Connection System

You don't need to edit the code or any `.env` file. Meisterfy brings a plug-and-play system to integrate lots of services. Just connect and set them up in your tenant settings.

![Connections](./assets/screenshots/connections-page.webp)

The system supports these connections for now:

- Meta
- Google Ads
- ChatGPT
- Kimi
- Claude
- Gemini
- Groq
- Cloudflare R2
- AWS S3
- Brevo
- Resend
- Sentry

## Cutting-Edge Technology Stack

- **Backend:** Go (with _chi_, _pgx_) ensuring high concurrency, stability, and ultra-fast processing.
- **Frontend / UI:** SvelteKit 5 (with Svelte runes) + Tailwind v4, providing a rich, lightweight, and modern interface _(SPA embedded in the binary for production)_.
- **Data:** PostgreSQL.
- **Ecosystem:** Docker containerization.

## Roadmap

Meisterfy is an Open Source project, and we're constantly evolving to stay ahead in AI marketing. Our next steps include:

- **Internal Autonomous Agents:** Leverage our own MCP infrastructure to proactively suggest campaign adjustments. The system will automatically alert about issues (e.g., *"I noticed this keyword is spending too much and not converting, would you like to add it as a negative keyword?"*).
- **White-Label Client Dashboards:** Interactive panels where the agency's end-clients can view project progress and approve creatives.
- **Channel Expansion (Social & Ads):** Expand the ecosystem with full support for _LinkedIn_, _X_ and _TikTok_.

---

This project is locally organized using [AIPIM](https://github.com/rmarsigli/aipim).