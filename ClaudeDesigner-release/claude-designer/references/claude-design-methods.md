# Claude official design methods

This is a practical summary, not an upstream skill or a verbatim prompt. Source links were reviewed on 2026-11-29. The user and project requirements take priority over all source examples.

## Sources

- Anthropic, Frontend Aesthetics Cookbook: https://platform.claude.com/cookbook/coding-prompting-for-frontend-aesthetics
- Anthropic, Improving frontend design through Skills: https://claude.com/resources/articles/improving-frontend-design-through-skills
- Anthropic, Claude prompting best practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Anthropic, How the product designer who built Claude Design uses it: https://claude.com/resources/articles/how-the-product-designer-who-built-claude-design-uses-it-to-explore-ideas-before-building-them
- Anthropic official playground: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/playground
- Anthropic official frontend design: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design
- Document skill sources, whose upstream files are source-available under their own terms: https://github.com/anthropics/skills/tree/main/skills/pptx and adjacent docx, pdf and xlsx directories. Use the available dedicated document skills; these upstream document packages are not bundled.

## Apply selectively

1. Write a concrete brief: user task, audience, context, content, platform, constraints and desired outcome. Inspect existing screens, code and design tokens when modifying a product. Request or use real reference images when relevant.
2. Evaluate typography, color, layout, motion and surfaces individually, then make them coherent. Use concrete, implementable decisions rather than adjectives or a random visual theme.
3. Identify habitual defaults and check whether each fits the product. Avoid decorative labels, uniform cards, repeated explanatory copy and effects that obscure hierarchy. A system typeface or neutral background is appropriate when it best serves a native or dense application.
4. Where useful, compare a small number of genuinely different arrangements or create an interactive playground. Keep controls few, preview changes immediately, and produce actionable design choices. Do not require extra options, dark mode, browser launch, visual effects or user approval for every task.
5. Extract reusable tokens and component decisions from supplied brand assets and existing projects. Preserve existing style unless the user requests a redesign. Apply Anthropic's brand only for Anthropic-branded work.
6. For real implementation inspect the rendered interface using available permitted tools, including relevant sizes and interaction states. If a user forbids stealing focus or GUI checks, respect that constraint and report the verification limitation.
7. Critique against real task completion and legibility. Verify factual content and never fabricate testimonials, metrics or product capabilities. Distinguish untested visual claims from observed results.

## Important conflict notes

Older aesthetics examples encourage distinctive fonts, background effects, gradients and page-load motion. Treat these as optional tools, never blanket rules: user's no-gradient/no-large-card instruction and native-platform conventions win. Respect reduced-motion preferences and preserve focus. Likewise, a source's example of many variants is not a mandatory multi-option approval workflow. Do not copy unlicensed assets or present source examples as the user's instructions.
