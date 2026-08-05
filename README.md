# Agent Skills

This repository contains reusable skills for coding agents. Each skill lives in
its own folder and has a `SKILL.md` file with the full instructions.

## How to choose a skill

- Start with `ask-matt` when you are not sure which skill to use.
- Use a build skill when you want the agent to create or change something.
- Use a review or audit skill when you want findings and recommendations.
- Use a vocabulary skill when you need the exact technical term.
- Read the linked `SKILL.md` for the complete workflow and rules.

## Skills

| Skill | Area | What it does | Use it when |
| --- | --- | --- | --- |
| [animation-vocabulary](./animation-vocabulary/SKILL.md) | Motion vocabulary | Finds the exact name for a vague animation or motion effect. | You know how motion looks but do not know its technical name. |
| [animations](./animations/SKILL.md) | UI motion | Guides animation timing, easing, springs, enter/exit states, and reduced motion. | You build or review motion in a product interface. |
| [apple-design](./apple-design/SKILL.md) | Interaction design | Applies Apple's principles for fluid, physical, gesture-driven interfaces. | You work on drag, swipe, sheet, spring, momentum, or interruptible motion. |
| [ask-matt](./ask-matt/SKILL.md) | Skill routing | Chooses the best skill or workflow for the current situation. | You are unsure which skill or flow fits the task. |
| [baseline-ui](./baseline-ui/SKILL.md) | UI cleanup | Quickly fixes common UI problems in spacing, hierarchy, type, and layout. | A generated interface needs a fast cleanup pass. |
| [better-accessibility](./better-accessibility/SKILL.md) | Accessibility | Improves keyboard access, focus, ARIA, forms, and screen-reader support. | You build or review accessible product interfaces. |
| [better-colors](./better-colors/SKILL.md) | Color systems | Uses OKLCH for palettes, contrast, gamut, dark mode, and color tokens. | You create, convert, or audit web colors. |
| [better-interface](./better-interface/SKILL.md) | Interface review | Coordinates a full review across accessibility, layout, writing, type, color, and UI polish. | You explicitly want a holistic review of a screen or flow. |
| [better-layout](./better-layout/SKILL.md) | Layout | Improves grouping, alignment, spacing, responsive behavior, and RTL layout. | You structure a page or fix layout problems. |
| [better-typography](./better-typography/SKILL.md) | Typography | Improves font choice, hierarchy, wrapping, truncation, and text accessibility. | You build or review web typography. |
| [better-ui](./better-ui/SKILL.md) | UI polish | Adds practical polish to motion, states, icons, borders, radii, and surfaces. | An interface works but still feels unfinished. |
| [better-writing](./better-writing/SKILL.md) | UX writing | Improves labels, buttons, errors, placeholders, notifications, and empty states. | You write or review user-facing interface text. |
| [caveman](./caveman/SKILL.md) | Communication | Makes responses very short while keeping technical meaning. | You ask for caveman mode, less output, or very brief answers. |
| [code-review](./code-review/SKILL.md) | Engineering review | Reviews changes for both coding standards and the original specification. | You want a branch, diff, or pull request reviewed. |
| [codebase-design](./codebase-design/SKILL.md) | Architecture | Provides vocabulary and principles for deep, testable, well-seamed modules. | You design or improve module interfaces and architecture. |
| [color](./color/SKILL.md) | CSS color | Implements OKLCH color work in an existing CSS or token system. | You need color conversion, scales, contrast repair, or dark mode. |
| [component-design](./component-design/SKILL.md) | React architecture | Designs composable and predictable React component APIs. | You create a component library or refactor component props. |
| [context7-mcp](./context7-mcp/SKILL.md) | Documentation | Gets current library and framework documentation before writing code. | You need API facts or code examples for a library or framework. |
| [create-design-md](./create-design-md/SKILL.md) | Design documentation | Creates a `DESIGN.md` from an existing product or public website. | You need persistent design language and UI guidance for agents. |
| [design-foundations](./design-foundations/SKILL.md) | Visual design | Applies paired right/wrong decisions for hierarchy, spacing, type, color, and UI. | You build or audit the visual foundation of an interface. |
| [design-system](./design-system/SKILL.md) | Design systems | Converts images or design references into `docs/design.md` and `docs/design.html`. | You want to extract a design system from screenshots or mockups. |
| [design-vocabulary](./design-vocabulary/SKILL.md) | Design vocabulary | Finds precise terms for UI, interaction, layout, type, and visual concepts. | You need the correct design term for an idea or review. |
| [diagnosing-bugs](./diagnosing-bugs/SKILL.md) | Debugging | Runs a disciplined diagnosis loop for hard bugs and performance regressions. | You need to diagnose a failure before changing code. |
| [domain-modeling](./domain-modeling/SKILL.md) | Domain design | Builds shared domain terms, glossaries, context, and architecture decisions. | You need to clarify domain language or record a domain decision. |
| [emil-design-eng](./emil-design-eng/SKILL.md) | Design engineering | Applies Emil Kowalski's principles for polished UI, components, and motion. | You want interfaces that feel precise, calm, and high quality. |
| [engineering-vocabulary](./engineering-vocabulary/SKILL.md) | Engineering vocabulary | Finds the exact term for a vague frontend engineering behavior or pattern. | You know what code does but not what the pattern is called. |
| [find-animation-opportunities](./find-animation-opportunities/SKILL.md) | Motion audit | Finds UI moments that may benefit from motion and rejects unnecessary animation. | You want motion ideas without implementing them. |
| [fixing-metadata](./fixing-metadata/SKILL.md) | Web metadata | Audits and fixes titles, descriptions, canonical URLs, social cards, JSON-LD, and robots rules. | You add or repair HTML metadata and SEO previews. |
| [forms-and-inputs](./forms-and-inputs/SKILL.md) | Forms | Builds usable forms, inputs, buttons, validation, focus, and submission behavior. | You build or review a form, search field, login flow, or checkout. |
| [grill-me](./grill-me/SKILL.md) | Decision support | Starts a relentless interview to sharpen a plan or design. | You explicitly want to be questioned about an idea. |
| [grill-with-docs](./grill-with-docs/SKILL.md) | Decision support | Runs a grilling session while creating ADR and glossary documents. | You want to stress-test a decision and document it. |
| [grilling](./grilling/SKILL.md) | Decision support | Questions a plan one decision at a time until the choices are clear. | You want to explore risks, dependencies, and trade-offs before acting. |
| [handoff](./handoff/SKILL.md) | Agent workflow | Writes a compact handoff document for another agent or session. | Work must continue in a fresh session. |
| [hermes-wag-summarizer](./hermes-wag-summarizer/SKILL.md) | Automation | Sets up scheduled WhatsApp group summaries with Hermes Agent. | You need a WhatsApp digest bot with pairing, parsing, and cron. |
| [implement](./implement/SKILL.md) | Engineering workflow | Implements work from a specification or a set of tickets. | The requirements are clear and you are ready to build. |
| [improve-animations](./improve-animations/SKILL.md) | Motion planning | Audits a codebase's motion and writes prioritized implementation plans. | You want an animation roadmap, not direct code changes. |
| [improve-codebase-architecture](./improve-codebase-architecture/SKILL.md) | Architecture planning | Finds shallow modules and creates an HTML report with deepening options. | You want to improve architecture before implementation. |
| [improve-react](./improve-react/SKILL.md) | React planning | Audits a React codebase and creates prioritized, self-contained improvement plans. | You want a React performance or quality roadmap. |
| [improve-ui](./improve-ui/SKILL.md) | UI planning | Audits a product surface against its design evidence and writes implementation plans. | You want UI improvements without replacing the product's identity. |
| [make-interfaces-feel-better](./make-interfaces-feel-better/SKILL.md) | Design engineering | Provides practical principles for polished UI details and interactions. | You want a broad interface polish pass. |
| [marketing-pages](./marketing-pages/SKILL.md) | Web design | Builds fast marketing pages with restrained motion, good copy, and SEO. | You create a landing page, blog, docs site, pricing page, or changelog. |
| [performance](./performance/SKILL.md) | Web performance | Reduces rendering work, layout shifts, slow loading, and animation jank. | A UI is slow, laggy, or expensive to render. |
| [pick-ui-library](./pick-ui-library/SKILL.md) | Library selection | Recommends a library from a curated list for a specific frontend task. | You need a library for toasts, charts, forms, drag and drop, or similar work. |
| [product-planner](./product-planner/SKILL.md) | Product planning | Captures product vision and creates vision, PRD, and roadmap documents. | You want to turn a product idea into a shippable plan. |
| [prototype](./prototype/SKILL.md) | Prototyping | Builds throwaway code to answer a focused design or logic question. | You need to test an idea before building the real feature. |
| [react-doctor](./react-doctor/SKILL.md) | React diagnostics | Scans React code for correctness, security, performance, and architecture issues. | You finish React work or need a diagnostic health check. |
| [research](./research/SKILL.md) | Research | Investigates a question using primary sources and saves cited findings as Markdown. | You need current documentation, facts, or technical research. |
| [resolving-merge-conflicts](./resolving-merge-conflicts/SKILL.md) | Git workflow | Resolves merge or rebase conflicts while preserving the intent of both changes. | A merge or rebase is currently conflicted. |
| [review-animations](./review-animations/SKILL.md) | Motion review | Reviews animation code against a strict craft and usability standard. | You want findings on motion code only. |
| [seo-audit](./seo-audit/SKILL.md) | SEO | Audits technical, on-page, indexing, metadata, and performance SEO issues. | A site has SEO problems or is not ranking as expected. |
| [setup-matt-pocock-skills](./setup-matt-pocock-skills/SKILL.md) | Repository setup | Configures the issue tracker, triage labels, domain docs, and ADR layout. | You prepare a repository for the engineering workflow. |
| [surfaces](./surfaces/SKILL.md) | UI surfaces | Guides borders, shadows, gradients, depth, radii, and dark-mode surfaces. | Cards, buttons, modals, or containers look flat or harsh. |
| [systematic-debugging](./systematic-debugging/SKILL.md) | Debugging | Finds root causes with evidence before suggesting or applying fixes. | You see any bug, failed test, or unexpected behavior. |
| [tdd](./tdd/SKILL.md) | Testing | Uses the red-green-refactor loop and writes behavior-focused tests. | You want to build or fix software test-first. |
| [teach](./teach/SKILL.md) | Learning | Runs a stateful teaching workspace with lessons, resources, and learning records. | You want to learn a topic over multiple sessions. |
| [to-spec](./to-spec/SKILL.md) | Product workflow | Turns the current conversation into a specification and publishes it to the issue tracker. | You need a clear spec from an existing discussion. |
| [to-tickets](./to-tickets/SKILL.md) | Product workflow | Breaks a plan or spec into tracer-bullet tickets with blocking relationships. | You need an executable ticket plan. |
| [touch-and-accessibility](./touch-and-accessibility/SKILL.md) | Accessibility | Makes interfaces work for touch, keyboard, and screen-reader users. | You fix mobile interaction or accessibility behavior. |
| [triage](./triage/SKILL.md) | Issue workflow | Moves issues and pull requests through a structured triage state machine. | You need to categorize, verify, and brief work for agents. |
| [typography](./typography/SKILL.md) | Typography | Gives detailed rules for fonts, type scales, wrapping, truncation, and text behavior. | You need deep CSS or web typography guidance. |
| [ui-polish](./ui-polish/SKILL.md) | UI polish | Fixes small details such as font rendering, hit areas, focus states, and layout shifts. | An interface feels almost right but still has rough edges. |
| [ui-review](./ui-review/SKILL.md) | UI review | Reviews interface code for spacing, motion, accessibility, and visual quality. | You want a design-engineering review before shipping. |
| [userinterface-wiki](./userinterface-wiki/SKILL.md) | UI standards | Applies a large set of practical UI/UX rules and reports file-line findings. | You want a detailed web interface standards review. |
| [vercel-react-best-practices](./vercel-react-best-practices/SKILL.md) | React performance | Applies Vercel guidance for React and Next.js data fetching, rendering, and bundles. | You write, review, or optimize React or Next.js code. |
| [vercel-react-native-skills](./vercel-react-native-skills/SKILL.md) | React Native | Applies Vercel guidance for React Native, Expo, lists, navigation, and native UI. | You build or optimize React Native or Expo code. |
| [vite](./vite/SKILL.md) | Build tools | Guides Vite configuration, plugins, SSR, and the Vite 8 Rolldown migration. | You work on `vite.config`, Vite plugins, or Vite builds. |
| [wayfinder](./wayfinder/SKILL.md) | Large planning | Maps large efforts into decision tickets and resolves them one by one. | The work is too large or unclear for one agent session. |
| [web-design-guidelines](./web-design-guidelines/SKILL.md) | Web standards | Reviews UI code against Web Interface Guidelines. | You want a focused UI, UX, or accessibility compliance review. |
| [writing-great-skills](./writing-great-skills/SKILL.md) | Skill authoring | Explains the principles and vocabulary for predictable, useful skills. | You write or improve a `SKILL.md` file. |
| [writing-skills](./writing-skills/SKILL.md) | Skill authoring | Shows how to encode process, reasoning, and strict rules in a skill. | You create, review, or debug an agent skill. |

## Notes

- Some skills are read-only advisors: they produce audits or plans instead of
  changing product source code.
- Some workflow skills are only available when explicitly invoked.
- The linked `SKILL.md` file is the source of truth when this summary and the
  detailed instructions differ.
