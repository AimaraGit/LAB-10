# MUA — Design to Code: Prompt Log

## 1. Overview

This document records the prompts used or prepared during the UI/UX Fundamentals Design-to-Code assignment. The workflow used Figma MCP, VS Code, GitHub Copilot, HTML and CSS. V1 represents the initial mockup; V2 represents the updated Figma design.

**Figma project:** https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=2-3

**Documentation note:** The prompts below are preserved from the available conversation. Frame URL placeholders are replaced with the corresponding known frame links where appropriate. The earliest Button Variants and Appointment V1 prompts were written in a separate AI chat and are not available verbatim; their reconstructed descriptions are explicitly marked. Some later prompts were proposed as troubleshooting alternatives; submission of every alternative cannot be independently confirmed. This log does not represent a raw export of the Copilot chat.

## 2. Initial code generation — V1

### Prompt 01 — Button Variants (reconstructed, not verbatim)

```text
Use Figma MCP to retrieve the Button component and its variants from the Figma design. Generate an HTML/CSS demonstration that reproduces the button variants, colors, typography, spacing and corner radii. Use reusable styles and design tokens where applicable.
```

**Observed output:** `index.html` and `styles.css` display four button variants. The exact original prompt and selected component URL are unavailable in the current conversation.

### Prompt 02 — Appointment V1 (reconstructed, not verbatim)

```text
Use Figma MCP to retrieve the original Appointment frame. Generate HTML and CSS matching the design, including the header, three-step indicator, input field states and bottom action button. Preserve the original layout, colors, typography and spacing.
```

**Observed output:** `screen-1.html`, `screen-1.css`, and shared `tokens.css` were present in the initial project. The exact original prompt is unavailable.

### Prompt 03 — Choose style V1

```text
Use the Figma MCP server and the get_design_context tool to retrieve the selected Figma frame.

Generate HTML and CSS for the screen exactly as it appears in Figma.

Requirements:
- Preserve the original layout, colors, typography, spacing, and component states.
- Reuse existing CSS tokens from tokens.css where applicable.
- Do not redesign or improve the original design.
- Create choose-style.html and choose-style.css inside the v1-before folder.
- Do not modify existing files.
- Use HTML and CSS only.

Figma frame URL: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-61
```

**Result:** The initial Choose style screen was generated with four cards labeled Wedding.

### Prompt 04 — Artists V1

```text
Use the Figma MCP server and the get_design_context tool to retrieve the selected Figma frame.

Generate HTML and CSS for the screen exactly as it appears in Figma.

Requirements:
- Preserve the original layout, colors, typography, spacing, and component states.
- Reuse existing CSS tokens from tokens.css where applicable.
- Do not redesign or improve the original design.
- Create artists.html and artists.css inside the v1-before folder.
- Do not modify existing files.
- Use HTML and CSS only.

Figma frame URL: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-103
```

**Result:** The initial Artists screen was generated. One artist card was visible in the browser.

## 3. Updated design and second generation — V2

The Figma iteration introduced distinct style labels, distinct artist data, more descriptive layer names and differentiated appointment fields. Existing components, variables and Auto Layout were retained or checked. The original version was preserved in `v1-before`.

### Prompt 05 — Generate all three updated screens

```text
Use the Figma MCP server and the get_design_context tool to retrieve all three updated Figma frames.

Generate HTML and CSS for each screen exactly as it appears in the updated Figma design.

Requirements:
- Preserve the original layout, colors, typography, spacing, and component states.
- Reuse existing CSS tokens where applicable and preserve Figma variable bindings.
- Follow the Auto Layout structure from Figma.
- Use clear, semantic HTML and reusable CSS classes based on the Figma layer names.
- Do not redesign or independently improve the Figma design.
- Use HTML and CSS only.
- Create all generated files inside the v2-after folder.
- Do not modify or delete any files in v1-before.

Required output files:
- choose-style.html
- choose-style.css
- artists.html
- artists.css
- appointment.html
- appointment.css
- tokens.css
- styles.css

Figma frame URLs:
1. Choose style: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-61
2. Artists: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-103
3. Appointment: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-182
```

**Result:** Unsuccessful. Copilot reported that it could not retrieve the three updated frames and did not create the requested files. The workflow switched to individual screens.

### Prompt 06 — Choose style V2: first retry

```text
Use the Figma MCP tool #get_design_context to retrieve the updated Choose style frame.

Generate HTML and CSS matching the updated Figma design.

Preserve Auto Layout, design tokens, component structure, and layer names.

Create the following files:
- v2-after/choose-style.html
- v2-after/choose-style.css
- v2-after/tokens.css

Do not modify v1-before.

Figma frame URL: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-61
```

**Result:** Files were created using previously retrieved design context. All four cards still displayed Wedding, so this attempt was not accepted as the final V2 implementation.

## 4. MCP troubleshooting

### Prompt 07 — Fresh design context diagnostic (proposed version)

```text
Call #get_design_context using the following Figma frame URL.

Retrieve fresh design data directly from Figma MCP. Do not use previously retrieved context or cached data.

List the text labels of all four StyleCard instances.

Do not generate or modify any files yet.

If the MCP request fails, show the exact error message.

Figma frame URL: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-61
```

### Prompt 08 — Fresh design context diagnostic after restarting MCP

```text
Call the Figma MCP get_design_context tool using the frame URL below. Retrieve fresh design data. List the text labels of all four StyleCard instances. Do not use cached data. Do not modify any files. If the request fails, show the exact error message.

Figma frame URL: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-61
```

**Result:** After restarting the Figma MCP server and opening a new Copilot chat, the agent corrected the tool argument format and successfully retrieved the updated labels: Wedding, Evening, Natural and Creative.

### Prompt 09 — Regenerate Choose style V2 using verified context

```text
Using the updated Figma design context you have just successfully retrieved, generate HTML and CSS for the Choose style screen.

Requirements:
- Preserve the updated layout, colors, typography and spacing.
- Use Figma design tokens as CSS variables.
- Follow the Auto Layout structure.
- Use semantic HTML and reusable CSS classes based on the updated layer names.
- Use HTML and CSS only.
- Overwrite the outdated files in v2-after:
  - choose-style.html
  - choose-style.css
  - tokens.css
- Do not modify any files in v1-before.
- Do not redesign the original Figma layout.
```

**Result:** The final code comparison confirms four distinct style labels in V2.

### Prompt 10 — Artists V2: initial attempt

```text
Use the Figma MCP get_design_context tool to retrieve fresh design data for the updated Artists screen.

Generate HTML and CSS based on the retrieved design.

Requirements:
- Preserve layout, colors, typography and spacing.
- Reproduce all ArtistCard instances from the updated design.
- Reuse CSS variables from v2-after/tokens.css.
- Follow the Figma Auto Layout structure.
- Use semantic HTML and reusable CSS classes.
- Create v2-after/artists.html and v2-after/artists.css.
- Do not modify any files in v1-before.
- Do not use outdated or cached design context.
- If MCP retrieval fails, report the exact error instead of generating code.

Figma frame URL: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-103
```

**Result:** The MCP request failed with the message: `You've reached the Figma MCP tool call limit on the Starter plan.` No files were created or modified in that attempt.

### Prompt 11 — Check account and team access (proposed version)

```text
Call the Figma MCP whoami tool. Show my current account, available plans, teams, and seat types.
```

### Prompt 12 — Verify the student plan

```text
Call the Figma MCP whoami tool. Show my current plan, teams and seat types.
```

**Result:** The Copilot response listed Student plans with Full seats for several teams. After the student plan upgrade, the Artists generation request succeeded. Personal account identifiers are intentionally omitted from this log.

## 5. Successful V2 generation

### Prompt 13 — Artists V2: retry after student plan upgrade

```text
Use the Figma MCP get_design_context tool to retrieve fresh design data for the updated Artists screen.

Generate HTML and CSS based on the retrieved design.

Requirements:
- Preserve layout, colors, typography and spacing.
- Reproduce all three ArtistCard instances.
- Reuse CSS variables from v2-after/tokens.css.
- Follow the Figma Auto Layout structure.
- Use semantic HTML and reusable CSS classes.
- Create v2-after/artists.html and v2-after/artists.css.
- Do not modify v1-before.
- If MCP retrieval fails, report the exact error.

Figma frame URL: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-103
```

**Result:** Copilot reported successful fresh-context retrieval, generated both files, and checked that the HTML contained three artist cards and linked the shared tokens. V1 was preserved.

### Prompt 14 — Appointment V2

```text
Use the Figma MCP get_design_context tool to retrieve fresh design data for the updated Appointment screen.

Generate HTML and CSS based on the retrieved design.

Requirements:
- Preserve layout, colors, typography and spacing.
- Preserve all updated input labels and component states.
- Reuse CSS variables from v2-after/tokens.css.
- Follow the Figma Auto Layout structure.
- Use semantic HTML and reusable CSS classes.
- Create v2-after/appointment.html and v2-after/appointment.css.
- Do not modify any files in v1-before.
- Do not use outdated or cached design context.
- If MCP retrieval fails, report the exact error.

Figma frame URL: https://www.figma.com/design/Uhtg8yIEWWsBwGu9SqM3mM/MUA-Design-to-Code?node-id=16-182
```

**Result:** Copilot reported successful generation from fresh Figma context and verification of three labeled inputs, the active Phone border and Email error state. The preview was checked at 390 × 844 px. V1 files were not modified.

## 6. Final comparison and analysis

### Prompt 15 — V1 vs V2 analysis (proposed version)

```text
Analyze and compare the generated HTML and CSS files in the v1-before and v2-after folders.

Compare the corresponding screens: Choose style, Artists, and Appointment.

Evaluate:
1. CSS variables and design token usage.
2. Semantic HTML structure.
3. Reusable CSS classes and components.
4. Layer and class naming.
5. Layout techniques, Flexbox and Grid.
6. Responsiveness at different viewport sizes.
7. Hard-coded values and duplicated styles.
8. Code maintainability.

Provide a comparison table with Criterion, V1, V2, and Improvement columns. Include specific examples from the actual code. Identify remaining problems and do not invent improvements.

Do not modify any files. Do not call Figma MCP. Only analyze the existing local code.
```

### Prompt 16 — Final code analysis and report file

```text
Analyze and compare all corresponding HTML and CSS files in v1-before and v2-after.

Compare the following criteria:
- Design tokens and CSS variables
- Semantic HTML
- Class and component naming
- Reusable styles
- Flexbox and Grid
- Responsiveness
- Hard-coded values
- Code duplication
- Maintainability
- Typography, colors and spacing

Provide a detailed comparison table with Criterion, V1, V2, and Improvement columns. Include specific examples from the actual code and identify remaining limitations. Do not invent improvements.

Save the analysis in comparison.md in the project root.
Do not modify existing HTML or CSS files.
Do not use Figma MCP.
```

**Result:** The supplied comparison identifies more consistent spacing-token usage, clearer naming, improved HTML semantics and accessibility attributes, and distinct content in V2. It also documents unchanged fixed-width layouts, duplicated styles and static component behavior. See `comparison.md` for details.

## 7. Prompting observations

- Frame-specific URLs and one-screen requests made it easier to isolate failures.
- Explicit fresh-context requirements helped prevent outdated design data from being accepted as an updated implementation.
- Asking the agent to report exact MCP errors helped identify the Starter plan limit rather than treating it as a design or connection issue.
- Instructing the agent to preserve V1 ensured that the two implementations could be compared.
- Requesting reusable CSS variables, semantic naming and Auto Layout fidelity made the desired output structure more explicit.
- V1 and V2 prompts were not identical, so the observed differences cannot be attributed exclusively to design improvements. Prompt refinements and generation variability may also have affected the results.

## 8. Supporting documentation

- Figma MCP server guide: https://github.com/figma/mcp-server-guide
- Figma MCP rate limits and access: https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/
- VS Code and Figma MCP setup: https://help.figma.com/hc/en-us/articles/39890361040535-VS-Code-and-Figma-Set-up-the-MCP-server
