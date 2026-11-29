# Frontend feature workflow

Installing the [frontend pack](install-frontend-skills.md) opts that folder and its descendants into this workflow for new or materially changed screens and user flows. For a small UI fix, use the passes that address the change and verify the affected behavior. Honor requests to limit the skills or the scope. Work with no UI impact follows the standard feature workflow.

Resolve each skill's `SKILL.md` inside the feature checkout, starting at the affected package's `.agents/skills/` and walking up to the Git root. Prefer the nearest copy. The design session can read those paths from the worktree root. Pass the relevant paths in the [implementation brief](orca.md#choose-the-workers-starting-folder). The worker reads each skill when its pass begins. For a slice spanning packages, apply the frontend passes to the affected UI.

## Before design approval

1. **UI/UX Pro Max** (`ui-ux-pro-max`). Inspect the existing tokens, components, and adjacent flows. Use the bundled search with `--design-system` when the feature needs a new visual foundation. With an established system, reuse it and run a focused `--domain` query for the changed interaction. Validate the suggestions against the product and keep the chosen tokens and patterns in the project's existing source of truth or the feature plan.
2. **Frontend Design** (`frontend-design`). Turn those choices into a short visual direction for the actual task and content. Decide the hierarchy, composition, type, and narrow-screen behavior within the product's identity. Record the direction in the architecture and map relevant states and interactions to browser scenarios in the test specification. Present them through the existing [design approval](orca.md#request-interactive-approval).

## After design approval

Build the approved behavior [test-first](../.agents/skills/test-first/SKILL.md). Once there is a working preview, the implementation worker applies these passes to the changed flow.

3. **Impeccable** (`impeccable`). Use its `polish` playbook to critique the rendered flow with realistic content. Review hierarchy, spacing, state feedback, and consistency with the approved direction. Fix the most consequential in-scope findings in the same pass.
4. **Web Design Guidelines** (`web-design-guidelines`). Audit the changed UI against the bundled Vercel rules and fix relevant findings. Check semantics, labels, visible focus, keyboard use, and responsive behavior. Confirm findings that depend on rendering in the browser.
5. **Webapp Testing** (`webapp-testing`). Run the approved scenarios against the current worktree build. Use the project's browser runner or the skill's Playwright approach, with Orca or the coding agent's browser as a fallback. Exercise the critical flow and relevant states at representative narrow and wide sizes. Fix failures, rerun affected checks, and capture one or two representative screenshots with sample data from the verified build.

Use one preview where practical and reuse browser observations across passes. For slices that form one user flow, verify each slice as it lands and do the full rendered pass when the flow is usable. If a skill or helper is unavailable, use the closest project or host equivalent and record the fallback and any evidence gap.

## Optional skills

Choose additional pack skills for concrete needs at the stage where they help. Use `pick-ui-library` for a dependency choice, `mobile-native` for touch and PWA behavior, `review-animations` for motion, or `break-ui` for a requested stress test. Use Vercel React or PStack TypeScript guidance for relevant code concerns. Respect skills that require explicit invocation.

## Review and handoff

- In the existing design and implementation records, link the direction and record what each applicable pass contributed, which findings were fixed, and the browser results with the tested revision and screenshot paths. A short handoff is enough for the next worker to verify the result.
- The independent reviewer compares the changed UI with the approved plan and checks evidence for the applicable passes. Send blocking defects or missing planned checks back to the implementer. Rerun the affected passes and checks after fixes.
- Reuse verified screenshots in the [PR handoff](workflow.md#hand-off-for-maintainer-review) and [README](../.agents/skills/readme-maintenance/SKILL.md) where useful.
