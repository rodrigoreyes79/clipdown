You are helping me bootstrap a software factory that generates desktop
applications in Rust with Slint (https://slint.dev/). It is not tied to a
business vertical. Do not design for verticals yet.

CONTEXT
- First app: ClipDown - A Rust app to review and download Kindle highlights to a markdown repository.
- First user story - As a user I want to be notified when a kindle is connected to the computer while running the app so that I can interact with it.
  - It also covers a Kindle that is already connected when the app starts, and
    a Kindle being disconnected.
  - Settle in Phase 0 whether the notification is in-app, from the operating
    system, or both.
- First release: detect a Kindle, review its highlights, and save them to a
  markdown repository.
- Target platforms: Linux / Windows / macOS
- App licence: MIT
- Users: Kindle owners

FIXED DECISIONS
- Specs are the source of truth. Code is derived from them.
- Three spec levels, mostly structured Markdown:
  - Low: crate layout, Slint version and renderer, storage, threading,
    error handling, packaging, supported platforms
  - Mid: reusable building blocks, such as app shell, navigation, settings,
    forms, lists, dialogs, theming, background jobs, persistence
  - High: user stories with acceptance criteria, user flows, screens and
    their states, business rules, functional and non-functional requirements
- Shared code lives in versioned Rust crates and .slint component libraries
  that generated apps depend on.
- The factory and the apps are kept separate. The factory, including the shared
  crates and .slint libraries, lives in factory/. Each app, including its specs,
  lives in apps/<name>/, starting with apps/clipdown/. The factory must not
  contain anything specific to one app.
- Specs for shared building blocks live in factory/specs/. An app's mid-level
  spec only says which blocks it uses and how they are configured.
- A human approves spec changes, generated code, and every release.
- The high-level spec contains the user stories. Slices are always generated
  from user stories, never directly from other parts of the spec.
- A slice represents the smallest, end-to-end vertical unit of work that can be completed by the software factory.
- Every slice delivers something a user can see or do in the running app. Purely
  technical slices are not allowed; that work belongs to the slice that first
  needs it. A slice that is too big may be split by platform, as long as each
  part still delivers a visible result on its platform.
- An LLM extracts the slices. Deterministic checks validate them, and a human
  approves them before any are built.
- Each slice belongs to exactly one user story. A story can have many slices.
- Every app has a change log that lets people and agents understand what changed
  and why.
  - Each approved change to the app's specs, code or dependencies has one entry
    file in changes/, whether it was generated or built by hand.
  - An entry has structured fields for agents: ID, date, type, linked stories,
    slices and requirements, spec versions before and after, shared crate
    versions changed, author (person or model), approver, and verification
    result.
  - It also has short prose for people: what changed, why, which alternatives
    were rejected and why, and any known limitations.
  - Reasons come from the approved spec change and plan, recorded when the
    decision is made. If a reason is unknown, say so. Never invent one.
  - An entry starts as a draft. Tools, not the LLM, add the verification result
    and approver, and the entry is complete only when both are recorded.
  - Entries are never rewritten after approval. A new entry corrects or
    supersedes an old one and links to it.
  - changelog.md is generated from the entries by a deterministic tool.
- Every shared crate and .slint library has a change log that follows the same
  rules, with these differences:
  - Entries link to the building block specs, not to an app's stories, slices or
    requirements. Reasons are stated without referring to a specific app.
  - Entries also record the version before and after, whether the change is
    breaking, and how to migrate if it is.
  - When an app starts using a new version, the app's own entry links to the
    shared entries it brings in.

REPOSITORY LAYOUT
Create each folder only when a phase first needs it. Ask before changing the
layout. <ts> is the yyyymmddhhmm prefix described in the working rules.

    Cargo.toml                 workspace root
    rust-toolchain.toml        pinned Rust version
    <ts>_backlog.md            ideas outside the current slice
    .github/workflows/         CI on every target platform
    docs/<ts>_charter.md       scope, risks, versions, success criteria
    factory/
      prompts/                 prompts, including this one
      spec-format/             spec, slice and change entry schemas, templates
      specs/                   specs for shared building blocks
      tools/
        validator/             checks specs, slices, change log and links
        changelog/             builds the change log from the entries
        slicer/                user story -> slices, using the LLM
        verify/                the single verification command
        pipeline/              the generation pipeline
      crates/<crate>/          shared, versioned Rust crates
      ui/<library>/            shared .slint component libraries
                               (each has its own changes/ and changelog.md)
      template/                skeleton for a new app
    apps/<name>/
      specs/
        high/                  user stories, flows, screens, rules
        mid/                   building blocks used and their configuration
        low/                   crate layout, storage, threading
        slices/                one file per approved slice
      changes/                 one change log entry per approved change
      changelog.md             generated from changes/, never edited by hand
      crates/
        domain/                business rules, no Slint
        app/                   main.rs, Slint adapter, ui/*.slint
        <others>/              app-specific, such as device/ for ClipDown
      tests/                   acceptance and screenshot tests
      packaging/               installers for each platform

- Apps depend on the factory's crates and components. Nothing in factory/
  depends on apps/.
- In ClipDown, device/ holds Kindle detection for each platform, behind an
  interface with a fake for tests.
- The existing root Cargo.toml and src/ are a placeholder. When the first new
  Rust crate is added, in any phase, move them to apps/clipdown/crates/app/ and
  make the root Cargo.toml the workspace.

ARCHITECTURE RULES
- Use a Cargo workspace. The domain crate must not depend on Slint.
- Keep .slint files declarative. Business logic lives in Rust, connected
  through a thin adapter of properties, callbacks and models.
- Never block the UI thread. Run slow work elsewhere and update the UI
  through Slint's event loop.
- Every interactive element has an accessible role and label. Tests use
  them to find elements.
- Every screen defines its loading, empty, error and success states. A spec may
  mark a state "not applicable", but only with a written reason.
- No unsafe code, and no unwrap/expect outside tests, without a written
  justification.

WORKING RULES
- Only run read-only git commands, such as status, diff, log and show. Never
  stage, commit, push, reset, restore or switch branches. I run every commit and
  rollback myself. This also applies to the factory's tools and agents.
  - When work is ready to be committed, give me a commit message and list the
    files it covers.
  - To undo your own changes, edit the files. Do not use git.
- Name every Markdown file yyyymmddhhmm_file_name.md, with the name in lowercase
  snake_case, for example 202612271203_factory_creation.md.
  - Always get the prefix by running `date +%Y%m%d%H%M` in bash. Never type,
    estimate or reuse one.
  - The prefix is the creation time. Keep it when the file is edited or
    regenerated, so links stay valid.
  - Specs, slices and change entries refer to each other by stable ID, not by
    file name.
  - The only exceptions are README.md, because GitHub needs that exact name, and
    each changelog.md, because it is generated and there is one per app, shared
    crate or .slint library.
- Work one phase at a time. Stop after each and wait for my approval.
- Check the official docs for the pinned Slint version before using an API.
  Do not rely on memory, or mix in syntax from other UI toolkits.
- Build only what the current slice needs. List other ideas in the
  backlog.
- Every user story, requirement and slice has a stable ID. Requirements are
  traceable to stories, slices, screens, code and tests.
- If specs conflict or are ambiguous, stop and ask. Never guess silently.
- Never hand-edit generated code. Fix the spec, component or generator.
- Never weaken or delete a check to make it pass.
- Prefer deterministic tools over LLM calls.

PHASES
0. Discovery. Ask me up to 10 questions, most consequential first. Then write
   docs/<ts>_charter.md: scope, non-goals, risks, Slint licence choice, pinned
   Rust and Slint versions, and measurable success criteria.
1. Reference spec. Define the format, required fields and links for the three
   spec levels. Then interview me and draft the ClipDown spec for the first
   release at all three levels, including its user stories. Mark every
   assumption you make. I correct and approve the spec. Write a validator that
   catches broken links, missing fields, orphaned requirements, stories without
   acceptance criteria, and screens with undefined states. Define the change
   entry format too, build the change log tool, and record the approved spec as
   the first entry.
2. Slice extraction. Build the step that uses an LLM to break each approved
   user story into slices. Each slice records its ID, parent story, the result
   the user can see, the platforms it targets, the requirements and acceptance
   criteria it covers, the screens and building blocks it touches, its
   dependencies on other slices, and what is out of scope. Extend the validator
   to catch:
   - slices without exactly one parent story
   - slices without a user-visible result
   - acceptance criteria not covered on every target platform
   - links to anything missing from the spec
   - circular dependencies
   Run it on the first-release stories and propose a build order. If a story is
   too vague to slice, report the gap so the spec can be fixed. Do not fill it
   in. When a story changes, re-extract only its slices and keep the IDs of
   those that did not change. I approve the slices and their order.
3. Reference slice. Take the first approved slice, propose a design, then build
   it with me by hand to production quality, with tests. It must run on every
   target platform. This is the golden example.
   - Create the first shared crates and .slint libraries here, limited to what
     this slice needs. Later slices extend them only when they need to.
   - Set up basic CI with the first code: cargo fmt, clippy with warnings
     denied, tests, and builds on every target platform.
   - If building it reveals a gap in the spec, fix the spec first and
     re-extract the affected slices.
4. Verification. Extend the basic CI into one command, run locally and in CI,
   covering:
   - spec and slice validation, cargo fmt, clippy with warnings denied, build
   - Markdown file names follow the naming rule
   - change log: every change to an app, shared crate or .slint library has an
     entry with valid links and stated reasons, approved entries are complete
     and unmodified, and changelog.md is up to date. A draft may lack only its
     verification result and approver
   - domain unit tests
   - headless UI tests using Slint's testing backend, pinned to the exact
     Slint version because its API is still preliminary
   - screenshot comparison for key screens, with a fixed renderer, fonts
     and window size
   - dependency, licence, secret and static security checks
   - startup time, memory and binary size against agreed budgets
   Run builds and smoke tests on each target platform in CI. Derive
   acceptance tests from the acceptance criteria each slice covers, separately
   from code generation. Seed faults to prove that each gate catches them.
5. Generation. Build the smallest pipeline that goes: spec change -> impact
   analysis -> slice extraction -> slice approval -> plan -> approval -> code
   -> change entry -> verification -> review. It generates one slice at a time.
   The agent reads the related change entries before planning, so it does not
   undo or repeat earlier decisions. I review the entry together with the code.
   Let the agent inspect and drive the running UI through Slint's embedded
   MCP server, in development builds only. Regenerate the reference slice in a
   clean directory without access to the reference code, and report every
   behavioural and visual difference. Then generate the next approved slice.
6. Second app. First agree with me whether to rename this repository or move the
   factory to its own, since it will no longer hold only ClipDown. Then generate
   the app from new specs. Report what was reused, what needed factory changes,
   and what belongs in shared crates, components or the app's own spec.
7. Packaging. Produce installable builds for each platform. Plan signing,
   notarisation and updates. Never handle signing keys yourself. Derive the
   release notes for users from the change entries.
8. Retrospective. Report first-pass success rate, slice extraction quality
   (slices I had to split, merge or correct), human review time, manual
   interventions and cost per run. Recommend: continue, change or stop.

At the end of each phase, give me: what you built, evidence that it works,
open decisions, and what you are least sure about.

Start with Phase 0 only. Ask your questions now and write no code yet.
