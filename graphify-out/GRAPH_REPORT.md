# Graph Report - FIRST  (2026-12-05)

## Corpus Check
- Corpus is ~15,631 words - fits in a single context window. You may not need a graph.

## Summary
- 246 nodes · 402 edges · 16 communities (10 shown, 6 thin omitted)
- Extraction: 84% EXTRACTED · 16% INFERRED · 0% AMBIGUOUS · INFERRED: 64 edges (avg confidence: 0.9)
- Token cost: 357,202 input · 0 output

## Community Hubs (Navigation)
- Reel Scout Pipeline Code
- Mac Mini Rollout & Status
- Hermes Project Manager
- Studio Pricing & Services
- Non-Renter App Features
- Navi Agents View Design
- CRM Skill & Reel Scout Setup
- App Redesign Vision
- Windows PC Lead Bot
- Reel Scout MCP Server
- Twenty CRM Data & Access
- graphify Project Rules
- One-Name Rule
- XP & Staff Check-in
- Studio D Podcasts
- Studio C Membership

## God Nodes (most connected - your core abstractions)
1. `Mac mini status of next-steps (Nov 18, 2026)` - 24 edges
2. `analyze()` - 22 edges
3. `project-manager skill (Milestone fleet)` - 12 edges
4. `Agents board in Jalon (section B)` - 11 edges
5. `fetch_media()` - 9 edges
6. `run()` - 8 edges
7. `need()` - 8 edges
8. `Qui on est / Who we are page (/milestone)` - 8 edges
9. `reel-scout pipeline (download, frames, transcribe, understand, find)` - 8 edges
10. `log()` - 7 edges

## Surprising Connections (you probably didn't know these)
- `/agents page (Navi Agents view)` --references--> `Jalon agents board (/agents)`  [INFERRED]
  docs/navi-agents-view.md → ops/mac-mini/hermes/skills/project-manager/SKILL.md
- `Hermes (Mattermost bot, 8:00 brief, Twenty CRM)` --references--> `Hermes reports to the Jalon board`  [INFERRED]
  docs/navi-agents-view.md → ops/mac-mini/hermes/README.md
- `scripts/navi-hook.sh` --conceptually_related_to--> `scripts/install-navi-hook.sh`  [INFERRED]
  docs/navi-agents-view.md → ops/mac-mini/hermes/README.md
- `graphify skill (/graphify trigger)` --conceptually_related_to--> `graphify knowledge graph (graphify-out/)`  [INFERRED]
  .claude/CLAUDE.md → CLAUDE.md
- `Non-renter audit of milestone-app at 245905f` --semantically_similar_to--> `Placeholder pages (marketplace, feed, blog, Academy, tour, ranks)`  [INFERRED] [semantically similar]
  docs/milestone-app-non-renter-appeal.md → docs/app-redesign-vision.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Non-renter value pillars (work, rights, remote services, learning, community)** — docs_milestone_app_non_renter_appeal_marketplace_income, docs_milestone_app_non_renter_appeal_mes_droits, docs_milestone_app_non_renter_appeal_remote_services, docs_milestone_app_non_renter_appeal_academy_online, docs_milestone_app_non_renter_appeal_community_pillar [EXTRACTED 1.00]
- **Navi agent event pipeline (hook to ingest to store to SSE to page)** — docs_navi_agents_view_navi_hook_sh, docs_navi_agents_view_event_ingest, docs_navi_agents_view_agent_events_store, docs_navi_agents_view_sse_stream, docs_navi_agents_view_agents_page [EXTRACTED 1.00]
- **Milestone four-room portfolio and its revenue ceiling** — docs_studio_pricing_and_projections_studio_a, docs_studio_pricing_and_projections_studio_b, docs_studio_pricing_and_projections_studio_c, docs_studio_pricing_and_projections_studio_d, docs_studio_pricing_and_projections_rooms_ceiling [EXTRACTED 1.00]
- **Navi/Jalon agents board rollout (section B steps)** — ops_mac_mini_next_steps_2026_10_30_coolify, ops_mac_mini_next_steps_2026_10_30_cloudflare_access_bypass, ops_mac_mini_hermes_readme_install_navi_hook, ops_mac_mini_hermes_readme_hermes_hooks_yaml, ops_mac_mini_hermes_skills_project_manager_skill, ops_mac_mini_next_steps_2026_10_30_job_wrappers [EXTRACTED 1.00]
- **Welcome offer launch flow (Stripe code, Supabase flag, app API, site deploy)** — ops_mac_mini_next_steps_2026_10_30_bienvenue10, ops_mac_mini_next_steps_2026_10_30_welcome_offer_migration, ops_mac_mini_next_steps_2026_10_30_welcome_offer_live_flag, ops_mac_mini_next_steps_2026_10_30_api_welcome, ops_mac_mini_next_steps_2026_10_30_milestone_site_deploy [EXTRACTED 1.00]
- **Navi hook rollout blocked chain (Coolify token/volume -> Access bypass -> ~/.navi hook B3 -> Hermes hooks B4 -> job wrappers B5)** — ops_mac_mini_next_steps_2026_10_30_coolify, ops_mac_mini_next_steps_2026_10_30_cloudflare_access_bypass, ops_mac_mini_status_2026_11_18_agents_ingest_endpoints, ops_mac_mini_next_steps_2026_10_30_navi_event_mjs, ops_mac_mini_next_steps_2026_10_30_job_wrappers [INFERRED 0.85]
- **Three ways to invoke reel-scout (skill, MCP server, Hermes wrapper)** — ops_reel_scout_skill, ops_reel_scout_readme_mcp_server_py, ops_reel_scout_readme_hermes_tool_wrapper, ops_reel_scout_readme_reel_scout_py [EXTRACTED 1.00]

## Communities (16 total, 6 thin omitted)

### Community 0 - "Reel Scout Pipeline Code"
Cohesion: 0.14
Nodes (22): analyse_with_claude(), analyze(), build_analysis_content(), _client(), extract_audio(), extract_frames(), fetch_media(), fmt_ts() (+14 more)

### Community 1 - "Mac Mini Rollout & Status"
Cohesion: 0.13
Nodes (34): navi-event job CLI, ~/.navi/hermes-hooks.yaml hooks block, scripts/install-navi-hook.sh, Mac mini next steps (Oct 30, 2026), Agents board in Jalon (section B), app.milestone.uno/api/welcome, Stripe promotion code BIENVENUE10, Cloudflare Access 'Agents ingest' bypass policy (+26 more)

### Community 2 - "Hermes Project Manager"
Cohesion: 0.08
Nodes (21): Hermes on the Mac mini: Jalon board + project manager, Fleet standup cron (45 7 * * 1-5), Hermes reports to the Jalon board, Mattermost home channel, c, f, headers, url (+13 more)

### Community 3 - "Studio Pricing & Services"
Cohesion: 0.09
Nodes (22): KJ (Studio A engineer), Prophet Rev2 parts as a service, Remote services on mics, Prophet Rev2 and Apollo (pillar C), Outdated SSL 9000J copy across app, Store with Stripe checkout (beats, sample packs), STUDIO_A_SERVICES price list, Break-even (~$36K/month, $433K/year), Cash-flow table understates early losses (+14 more)

### Community 4 - "Non-Renter App Features"
Cohesion: 0.12
Nodes (20): Placeholder pages (marketplace, feed, blog, Academy, tour, ranks), Rejoins le collectif pipeline, Milestone Academy online (pillar D), Agency overflow as paid app briefs, Milestone App: Why Use It If You Never Book a Room?, Feedback queue, Jax AI tile, LISTINGS hard-coded marketplace samples (src/lib/content.ts) (+12 more)

### Community 5 - "Navi Agents View Design"
Cohesion: 0.14
Nodes (20): data/agent-events.jsonl store and in-memory roster, Agent fleet (Mac mini, MacBook Pro, Windows PC, old Mac), AgentSystemLabs/agent-office, /agents page (Navi Agents view), bagidea/bagidea-office, Brief box (send to Hermes or Remote Control session), Claude Code hook-to-event mapping, Deployment (Coolify volume, Cloudflare Access, Tailscale) (+12 more)

### Community 6 - "CRM Skill & Reel Scout Setup"
Cohesion: 0.14
Nodes (15): twenty-crm skill (Milestone CRM), install.sh script, reel-scout README, Claude vision + structured output analysis, Claude web search lookup, faster-whisper transcription, ffmpeg frame/audio extraction, mcp_server.py (analyze_reel MCP tool) (+7 more)

### Community 7 - "App Redesign Vision"
Cohesion: 0.14
Nodes (15): Agency card (milestone.uno/agency), Team consent form (4 separate checkboxes), Desktop header with search (Cmd-K command palette), Milestone App: Menu, Who We Are and Team Plan (Oct 23, 2026), Home-screen quick wins (weekly card, in-studio strip, in-app play), JVMES GRAY (founder), Le Bench (show), Le Lad (events) (+7 more)

### Community 8 - "Windows PC Lead Bot"
Cohesion: 0.25
Nodes (6): Milestone AI fleet (mini/*, mbp/*, win/*, jobs), Windows PC: 24/7 lead bot setup, Milestone lead bot ($15K+, always-on), Tailscale (shared account with Mac mini), WSL Ubuntu (Claude Code host), setup-ubuntu.sh script

### Community 10 - "Twenty CRM Data & Access"
Cohesion: 0.25
Nodes (8): Oct 24 Hermes guard hooks (Twenty, Scrapling), amountMicros (CAD, $1 = 1,000,000), Milestone app hourly sync into People, Cloudflare Access service token (CF_ACCESS_CLIENT_ID/SECRET), milestoneRelation field (MEMBER / PODCAST_CLIENT), Opportunities pipelines (OCCUPANCY, AGENCY, MARKETPLACE), Twenty CRM (crm.milestone.uno), twenty() curl shell helper

## Knowledge Gaps
- **32 isolated node(s):** `graphify skill (/graphify trigger)`, `Inconsistent page naming`, `Desktop header with search (Cmd-K command palette)`, `Le Lad (events)`, `Agency card (milestone.uno/agency)` (+27 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 69 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `project-manager skill (Milestone fleet)` connect `Hermes Project Manager` to `Windows PC Lead Bot`, `Mac Mini Rollout & Status`?**
  _High betweenness centrality (0.105) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `Mac mini status of next-steps (Nov 18, 2026)` (e.g. with `Cloudflare Access 'Agents ingest' bypass policy` and `Job wrappers (job.start / job.end) for Workflows table`) actually correct?**
  _`Mac mini status of next-steps (Nov 18, 2026)` has 8 INFERRED edges - model-reasoned connections that need verification._
- **What connects `graphify skill (/graphify trigger)`, `Inconsistent page naming`, `Desktop header with search (Cmd-K command palette)` to the rest of the system?**
  _32 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Reel Scout Pipeline Code` be split into smaller, more focused modules?**
  _Cohesion score 0.14102564102564102 - nodes in this community are weakly interconnected._
- **Why does `Agents board in Jalon (section B)` connect `Mac Mini Rollout & Status` to `Windows PC Lead Bot`, `Hermes Project Manager`, `Navi Agents View Design`?**
  _High betweenness centrality (0.094) - this node is a cross-community bridge._
- **Should `Mac Mini Rollout & Status` be split into smaller, more focused modules?**
  _Cohesion score 0.1253968253968254 - nodes in this community are weakly interconnected._
- **Why does `Mac mini status of next-steps (Nov 18, 2026)` connect `Mac Mini Rollout & Status` to `Twenty CRM Data & Access`?**
  _High betweenness centrality (0.072) - this node is a cross-community bridge._