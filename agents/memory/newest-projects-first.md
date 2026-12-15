---
name: newest-projects-first
description: In index.html, list new projects before older ones, in both the sidebar and the main card grid
metadata:
  type: feedback
---

When adding a project to `index.html`, put it before older projects, both in the sidebar nav and in the main card grid. Newest first.

**Why:** The user wants the landing page to lead with the latest work.

**How to apply:** Insert the new card first in `<main class="cards">`, and its link first in its sidebar section. If the new project's section is not already first in the sidebar, move that section to the top, so the sidebar order matches the cards (on 2026-12-16 the order became Mech 1, Supply Cart, AI Defender).
