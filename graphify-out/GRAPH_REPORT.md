# Graph Report - FIRST  (2026-12-05)

## Corpus Check
- Corpus is ~15,126 words - fits in a single context window. You may not need a graph.

## Summary
- 236 nodes · 356 edges · 16 communities (10 shown, 6 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 44 edges (avg confidence: 0.87)
- Token cost: 257,780 input · 0 output

## Community Hubs (Navigation)
- Reel Scout Pipeline Code
- Hermes Agents Board Reporting
- Studio Pricing & Services
- Non-Renter App Features
- Navi Agents View
- Reel Scout Setup & Tools
- App Redesign Vision
- Mac Mini Welcome Offer Rollout
- Fleet Status Scripts
- Twenty CRM & Access Rules
- Reel Scout MCP Server
- graphify Project Rules
- One-Name Rule
- XP & Staff Check-in
- Studio D Podcasts
- Studio C Membership

## God Nodes (most connected - your core abstractions)
1. `analyze()` - 22 edges
2. `project-manager skill (Milestone fleet)` - 12 edges
3. `Agents board in Jalon (section B)` - 10 edges
4. `fetch_media()` - 9 edges
5. `run()` - 8 edges
6. `need()` - 8 edges
7. `Qui on est / Who we are page (/milestone)` - 8 edges
8. `reel-scout pipeline (download, frames, transcribe, understand, find)` - 8 edges
9. `log()` - 7 edges
10. `extract_frames()` - 7 edges

## Surprising Connections (you probably didn't know these)
- `graphify skill (/graphify trigger)` --conceptually_related_to--> `graphify knowledge graph (graphify-out/)`  [INFERRED]
  .claude/CLAUDE.md → CLAUDE.md
- `Non-renter audit of milestone-app at 245905f` --semantically_similar_to--> `Placeholder pages (marketplace, feed, blog, Academy, tour, ranks)`  [INFERRED] [semantically similar]
  docs/milestone-app-non-renter-appeal.md → docs/app-redesign-vision.md
- `Hidden-until-real policy` --conceptually_related_to--> `Real marketplace (listings table + applications)`  [INFERRED]
  docs/app-redesign-vision.md → docs/milestone-app-non-renter-appeal.md
- `Community and opportunities (challenges, collab board, live drops)` --conceptually_related_to--> `Quebec right-to-image and Law 25 consent`  [INFERRED]
  docs/milestone-app-non-renter-appeal.md → docs/app-redesign-vision.md
- `Rejoins le collectif pipeline` --semantically_similar_to--> `Public creative profiles (/[locale]/u/[handle])`  [INFERRED] [semantically similar]
  docs/app-redesign-vision.md → docs/milestone-app-non-renter-appeal.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Milestone four-room portfolio and its revenue ceiling** — docs_studio_pricing_and_projections_studio_a, docs_studio_pricing_and_projections_studio_b, docs_studio_pricing_and_projections_studio_c, docs_studio_pricing_and_projections_studio_d, docs_studio_pricing_and_projections_rooms_ceiling [EXTRACTED 1.00]
- **Navi agent event pipeline (hook to ingest to store to SSE to page)** — docs_navi_agents_view_navi_hook_sh, docs_navi_agents_view_event_ingest, docs_navi_agents_view_agent_events_store, docs_navi_agents_view_sse_stream, docs_navi_agents_view_agents_page [EXTRACTED 1.00]
- **Non-renter value pillars (work, rights, remote services, learning, community)** — docs_milestone_app_non_renter_appeal_marketplace_income, docs_milestone_app_non_renter_appeal_mes_droits, docs_milestone_app_non_renter_appeal_remote_services, docs_milestone_app_non_renter_appeal_academy_online, docs_milestone_app_non_renter_appeal_community_pillar [EXTRACTED 1.00]
- **Navi/Jalon agents board rollout (section B steps)** — ops_mac_mini_next_steps_2026_10_30_coolify, ops_mac_mini_next_steps_2026_10_30_cloudflare_access_bypass, ops_mac_mini_hermes_readme_install_navi_hook, ops_mac_mini_hermes_readme_hermes_hooks_yaml, ops_mac_mini_hermes_skills_project_manager_skill, ops_mac_mini_next_steps_2026_10_30_job_wrappers [EXTRACTED 1.00]
- **Welcome offer launch flow (Stripe code, Supabase flag, app API, site deploy)** — ops_mac_mini_next_steps_2026_10_30_bienvenue10, ops_mac_mini_next_steps_2026_10_30_welcome_offer_migration, ops_mac_mini_next_steps_2026_10_30_welcome_offer_live_flag, ops_mac_mini_next_steps_2026_10_30_api_welcome, ops_mac_mini_next_steps_2026_10_30_milestone_site_deploy [EXTRACTED 1.00]
- **Three ways to invoke reel-scout (skill, MCP server, Hermes wrapper)** — ops_reel_scout_skill, ops_reel_scout_readme_mcp_server_py, ops_reel_scout_readme_hermes_tool_wrapper, ops_reel_scout_readme_reel_scout_py [EXTRACTED 1.00]

## Communities (16 total, 6 thin omitted)

### Community 0 - "Reel Scout Pipeline Code"
Cohesion: 0.14
Nodes (22): analyse_with_claude(), analyze(), build_analysis_content(), _client(), extract_audio(), extract_frames(), fetch_media(), fmt_ts() (+14 more)

### Community 1 - "Hermes Agents Board Reporting"
Cohesion: 0.12
Nodes (20): Hermes on the Mac mini: Jalon board + project manager, ~/.navi/hermes-hooks.yaml hooks block, Hermes reports to the Jalon board, scripts/install-navi-hook.sh, project-manager skill (Milestone fleet), Milestone AI fleet (mini/*, mbp/*, win/*, jobs), GET $NAVI_URL/api/agents, Jalon agents board (/agents) (+12 more)

### Community 2 - "Studio Pricing & Services"
Cohesion: 0.09
Nodes (22): KJ (Studio A engineer), Prophet Rev2 parts as a service, Remote services on mics, Prophet Rev2 and Apollo (pillar C), Outdated SSL 9000J copy across app, Store with Stripe checkout (beats, sample packs), STUDIO_A_SERVICES price list, Break-even (~$36K/month, $433K/year), Cash-flow table understates early losses (+14 more)

### Community 3 - "Non-Renter App Features"
Cohesion: 0.12
Nodes (20): Placeholder pages (marketplace, feed, blog, Academy, tour, ranks), Rejoins le collectif pipeline, Milestone Academy online (pillar D), Agency overflow as paid app briefs, Milestone App: Why Use It If You Never Book a Room?, Feedback queue, Jax AI tile, LISTINGS hard-coded marketplace samples (src/lib/content.ts) (+12 more)

### Community 4 - "Navi Agents View"
Cohesion: 0.13
Nodes (21): data/agent-events.jsonl store and in-memory roster, Agent fleet (Mac mini, MacBook Pro, Windows PC, old Mac), AgentSystemLabs/agent-office, /agents page (Navi Agents view), bagidea/bagidea-office, Brief box (send to Hermes or Remote Control session), Claude Code hook-to-event mapping, Deployment (Coolify volume, Cloudflare Access, Tailscale) (+13 more)

### Community 5 - "Reel Scout Setup & Tools"
Cohesion: 0.13
Nodes (17): Fleet standup cron (45 7 * * 1-5), Mattermost home channel, install.sh script, reel-scout README, Claude vision + structured output analysis, Claude web search lookup, faster-whisper transcription, ffmpeg frame/audio extraction (+9 more)

### Community 6 - "App Redesign Vision"
Cohesion: 0.14
Nodes (15): Agency card (milestone.uno/agency), Team consent form (4 separate checkboxes), Desktop header with search (Cmd-K command palette), Milestone App: Menu, Who We Are and Team Plan (Oct 23, 2026), Home-screen quick wins (weekly card, in-studio strip, in-app play), JVMES GRAY (founder), Le Bench (show), Le Lad (events) (+7 more)

### Community 7 - "Mac Mini Welcome Offer Rollout"
Cohesion: 0.16
Nodes (17): Mac mini next steps (Oct 30, 2026), app.milestone.uno/api/welcome, Stripe promotion code BIENVENUE10, milestone-app PR #4 (/api/agent/navi), milestone-site Cloudflare Worker deploy, Welcome offer on the boutique (section A), app_settings.welcome_offer_live flag, supabase/migrations/20261030100000_welcome_offer.sql (+9 more)

### Community 8 - "Fleet Status Scripts"
Cohesion: 0.12
Nodes (10): c, f, headers, url, c, f, headers, text (+2 more)

### Community 9 - "Twenty CRM & Access Rules"
Cohesion: 0.17
Nodes (10): Cloudflare Access 'Agents ingest' bypass policy, Oct 24 Hermes guard hooks (Twenty, Scrapling), twenty-crm skill (Milestone CRM), amountMicros (CAD, $1 = 1,000,000), Milestone app hourly sync into People, Cloudflare Access service token (CF_ACCESS_CLIENT_ID/SECRET), milestoneRelation field (MEMBER / PODCAST_CLIENT), Opportunities pipelines (OCCUPANCY, AGENCY, MARKETPLACE) (+2 more)

## Knowledge Gaps
- **32 isolated node(s):** `graphify skill (/graphify trigger)`, `Inconsistent page naming`, `Desktop header with search (Cmd-K command palette)`, `Le Lad (events)`, `Agency card (milestone.uno/agency)` (+27 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 67 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `project-manager skill (Milestone fleet)` connect `Hermes Agents Board Reporting` to `Fleet Status Scripts`, `Twenty CRM & Access Rules`, `Reel Scout Setup & Tools`?**
  _High betweenness centrality (0.079) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Agents board in Jalon (section B)` (e.g. with `Jalon agents board (/agents)` and `WSL Ubuntu (Claude Code host)`) actually correct?**
  _`Agents board in Jalon (section B)` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `graphify skill (/graphify trigger)`, `Inconsistent page naming`, `Desktop header with search (Cmd-K command palette)` to the rest of the system?**
  _32 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Reel Scout Pipeline Code` be split into smaller, more focused modules?**
  _Cohesion score 0.14102564102564102 - nodes in this community are weakly interconnected._
- **Why does `Agents board in Jalon (section B)` connect `Hermes Agents Board Reporting` to `Twenty CRM & Access Rules`, `Mac Mini Welcome Offer Rollout`?**
  _High betweenness centrality (0.052) - this node is a cross-community bridge._
- **Should `Hermes Agents Board Reporting` be split into smaller, more focused modules?**
  _Cohesion score 0.11594202898550725 - nodes in this community are weakly interconnected._
- **Why does `reel-scout README` connect `Reel Scout Setup & Tools` to `Twenty CRM & Access Rules`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._