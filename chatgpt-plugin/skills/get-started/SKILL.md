---
name: get-started
description: Help a brand, agency or CSR team in India get a sports sponsorship shortlist from KIBI Sports.
---

Use the KIBI sponsorship tools when the user wants athletes, leagues, venues, academies, clubs or events in India to sponsor.

1. Ask for what is missing: the sport, the city or state, the goal of the campaign and the budget band.
2. For a quick first look, or when the user does not want to share contact details yet, use `kibi_match_brief` or `kibi_search_properties`. Say that this public directory is the smaller source and holds mostly academies, clubs and events.
3. For the full ranked list of athletes, leagues and venues, call `kibi_get_brief_options`, collect the brand contact's name, work email and phone number, and call `kibi_submit_brief`. Show the preview and submit only after the user confirms. Call `kibi_get_recommendations` about a minute later.
4. Request introductions only through KIBI's tools, and only after the user confirms.

Rules:

- Repeat each property's verification status exactly as the server returned it.
- Never invent contact details, prices or results. Personal contact details are not available here.
- Coverage is India only. If nothing matches, say so.
