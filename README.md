# Plasterer Pack

[![Plasterer Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/plasterer-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/plasterer-pack)

Free tools, with live UK listed building, conservation area and Article 4 checks, a live render and lime weather forecast check and a live waste carrier register lookup, that a UK plasterer's or drylining firm's AI assistant uses on the job: a materials take-off from room sizes (bags, boards and sundries), plastering and rendering quotes per m2 against a day rate, drying times before painting or tiling, and the rules before work: asbestos in Artex, lime on old walls, render planning, Part L and fire rated board.

**Endpoint:** `https://plasterer-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://plasterer-pack.nerolabs.workers.dev/docs
**Privacy:** https://plasterer-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Plasterer Pack can do. Lists Plasterer Pack's tools, the plastering, drylining and rendering work it takes off and prices, material coverage and default prices, default rates a m2 and a day, drying time rules, the render weather limits, the rules topics it checks, the live source... |
| `property_check` | Live listed building, conservation area and Article 4 check for a plastering or render job. Looks up, live from official open data, what controls plastering and render work at the customer's postcode: listed buildings, conservation areas, Article 4 directions, National Landscapes, World Heritage Sites, scheduled monuments and flood risk zones (pla... |
| `render_weather_check` | Live render and lime weather check for the next days. Reads the live weather forecast for the job postcode (MET Norway, whole UK, up to 9 days) and judges each day for the chosen work against its limits: lowest temperature (5 C), frost free days after application (2 for cement and monocouche render, 5 for lime... |
| `waste_carrier_check` | Live check of the Environment Agency waste carrier register. Searches the Environment Agency public register of waste carriers, brokers and dealers (England) live, by registration number (for example CBDU123456) or business name with an optional postcode. |
| `plaster_quantity` | Plastering materials take-off: bags, boards and sundries from room sizes. Works out materials for one type of work from room sizes (walls less doors and windows, ceilings) or areas in m2: bags of finish plaster (multi finish or board finish), hardwall or bonding backing coat, pre-mixed lime plaster, plasterboard sheets (2400 x 12... |
| `quote_plastering_job` | Plastering and rendering quote: per m2 against a day rate. Prices plastering, drylining and rendering from a list of jobs (work type with wall and ceiling m2): skim, reskim over Artex, board and skim, dot and dab, float and set, lime plaster, hacking off, sand and cement, monocouche and lime render. |
| `drying_times` | Drying times: when new plaster or render can be painted or tiled. Estimates days until new plaster or render is ready to decorate, from the material, thickness, conditions (warm_dry, normal, cold_damp), airflow (heated_ventilated, normal, unheated_closed) and background (plasterboard, masonry, new_masonry), with the worki... |
| `plaster_rules_check` | Plastering rules: asbestos in Artex, lime, listed buildings, render planning, Part L and fire board. Before plastering or rendering work, returns a verdict (allowed, allowed_with_conditions, permission_needed, check_first, hand_off or not_allowed) for the topic and nation, with the conditions and the law: asbestos in textured coatings before 2000 (test fir... |
| `trade_profile` | Check the plasterer's business details. Checks the business's own details (Nero Trade Profile v1: trading name, Companies House number, trade body or scheme and number such as TrustMark, the Federation of Master Builders or FIS, postcode, contact, Nero Work services) and returns them cleaned, wit... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **price-a-plastering-job**: Turn a customer's plastering, skimming or drylining enquiry into a checked, priced job for a UK plasterer: measure the rooms, check the property and the rules (asbestos in Artex, lime on old solid walls, listed buildings), work out the bags and boards, price it per m2 against a day rate, and tell the customer when it can be painted. Use when a plasterer says "quote this", pastes an enquiry about skimming, reskimming, ceilings, boarding, Artex or replastering, or sends room sizes and a postcode.
- **plan-an-external-render**: Plan an external render job for a UK plasterer or renderer: check planning and listed building controls at the address, Building Regulations Part L when re-rendering over half a wall, the right render for the wall (lime on old solid walls), the materials and price with scaffold, and the weather days to book. Use when a customer asks for rendering, re-rendering, pebble dash removal, monocouche or silicone render, or external wall insulation.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http plasterer-pack https://plasterer-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"plasterer-pack": { "type": "streamableHttp", "url": "https://plasterer-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/plasterer-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "plasterer-pack": { "type": "http", "url": "https://plasterer-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "How many bags of hardwall and multi finish for a 4 by 3.5 metre bedroom, walls only, float and set on brick?"
- "Quote skimming a lounge: 38 m2 of walls and a 14 m2 ceiling, with 14 metres of coving."
- "Is BA1 1LZ in a conservation area, and can I re-render the front of the house in sand and cement next week?"

## Good to know

- Built for UK plasterers. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Coverage, prices, rates and drying times are indicative defaults from usual UK practice and maker figures, labelled in every answer; pass your own. A forecast changes: check the weather again on the day.
- Rules checks summarise the Control of Asbestos Regulations 2012 and HSE task sheets for textured coatings, listed building and conservation area law, permitted development for render (GPDO 2015 Schedule 2 Part 1 Class A and Article 4), Building Regulations Part L on renovating thermal elements, Approved Document B for fire rated board and external walls, BS 5385 tile weights, the waste duty of care and gypsum waste rules, COSHH for dust and silica and the Work at Height Regulations 2005, in our own words with the source named in every answer. Not legal advice.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://plasterer-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
