# REMASTER PROJECT PROMPT

## Chapter -1: Before You Start

1. Read this prompt completely before doing any work.
2. Inspect the existing project files and the supplied reference projects before making implementation decisions.
3. Read `AI DOCS/` for project context and `Dev DOCS/` for development instructions whenever those documents exist.
4. Inspect the actual interfaces and requirements of external tools before integrating them. Do not assume their commands, dependencies, or behavior.
5. Do not write application code while we are still discussing or designing the project.
6. Before the first implementation, update and review both `REMASTER_PROJECT_PROMPT.md` and `REMASTER_PROJECT_PROMPT.txt` with every decision agreed during planning. Do not begin coding until this update and review are complete.
7. If an important source, tool, or requirement is unavailable, tell the user what is missing before proceeding.

## Chapter 0: Definitions

These definitions apply throughout this project:

- **Remaster OS:** The Debian-based operating system being customized. It is the fixed base system; do not add a base-OS selector.
- **Remaster Engine/Core:** The shared logic used by both the GTK4 interface and the independent CLI.
- **Chapter:** A major, guided area of the application.
- **Preset:** A JSON description of a desired system configuration. It is not a shell script and does not automatically authorize package removal.
- **Whitelist:** A list of packages that must be protected from removal.
- **Core:** The permanent, highest-priority protected package list. It must never be removable or unprotected through the application.
- **Packages Dependencies:** A separate protection list for important dependencies required by tools or programs.
- **Target profile:** A selected package profile, such as CLI Base or Base Desktop, whose protected packages must be considered during a planned conversion.
- **Protect from this plan:** Temporary protection for one operation only. It must not modify permanent whitelist files.
- **Dry Run:** A preview of the actions an operation proposes, without applying them.
- **Recovery:** A supported way to restore or safely continue after an interrupted operation.
- **Translator:** The separate lightweight tool used to edit and validate language JSON files.

Package relationships have specific meanings:
- **Depends** and **Pre-Depends:** Required relationships. A dependency must remain if any installed package that will remain still requires it.
- **Recommends** and **Suggests:** Optional relationships. They may be considered for cleanup, but must never be removed blindly.
- **Automatically Installed / Manually Installed:** APT installation-state information. Display it when available and explain it simply.

## Chapter 1: How-To

Build a guided Debian remastering application using Python and GTK4.

### Application chapters

- **Chapter 0 — Language:** Read valid JSON language files from `languages/`, show each language by its native name and translation completeness, and let the user choose. Do not force the operating-system language. Allow language changes later. Arabic must use a proper RTL interface; commands, code, package names, and stable IDs remain LTR.
- **Chapter 1 — Identity:** Configure the OS name and branding, wallpapers, splash/Plymouth appearance, GRUB imagery, and login-screen identity. EditFetch integration for Fastfetch logo and colors is optional.
- **Chapter 2 — System Composition:** Manage packages and system components, including desktop environments, window managers, file managers, and application presets. Use Softhub where appropriate for component installation and dependency inspection. Treat removal or replacement of the active desktop environment, window manager, or file manager as a deliberate advanced operation with clear guidance and a safe alternative.
- **Chapter 3 — ISO Creation:** Integrate Penguins’ Eggs. Inspect its real requirements and workflow before implementation.
- **Chapter 4 — ISO Testing:** Integrate QEMU and virt-viewer. Prefer a direct QEMU workflow unless verified requirements show that another layer is needed. Automated openQA-style testing is a possible future enhancement, not a first-version requirement.

Do not add a base-OS selector or architecture selector. The target is Remaster OS on amd64.

### Shared engine and interfaces

- The GTK4 GUI and CLI must use the same Remaster Engine/Core. Do not duplicate business logic.
- The CLI must work without GTK4 and remain usable if the graphical desktop is removed.
- The GUI may explain that GTK4 is missing; this must not prevent CLI use.
- Keep CLI identifiers stable and untranslated. Provide machine-readable JSON output for AI and automation.
- The CLI language is independently selectable from the GUI language.
- Check external-tool requirements when the relevant chapter is opened or an operation needs them. Do not require every external tool at application startup.

### Languages and Translator

- Store one JSON file per language in `languages/`. English is the reference language.
- Each language file contains metadata, UI strings, glossary, and tutorials. Metadata includes language code, native name, text direction, translation status/completeness, and translation version.
- Keep translation keys stable across languages. Translate values only. Missing values fall back to English.
- Validate JSON, required keys, placeholders, and translation structure.
- Include a separate Translator in `languages/translator/`. It must have a reusable core and CLI; its GTK4 GUI is optional. It must work in CLI mode without GTK4.
- Translator features: choose a language, browse and search categories, view English source text, show missing strings, edit values, review completeness, save, validate, and preview RTL text.
- Protect placeholders such as `{name}` and `{version}`. Do not permit editing or renaming stable keys. Create a backup before changing a language file.
- Translator dependencies: Python 3 and the standard library are required; GTK4/PyGObject is optional.

### Packages, profiles, and presets

Support these existing protection/profile levels:
- Core
- CLI Base
- Minimal GUI
- Base Desktop
- User Essentials
- Remaster Essentials

Allow the user to create an additional custom profile. Core is always protected.

Presets describe the desired target configuration. Examples may include CLI System, Minimal GUI, Balanced Desktop, and an older-PC profile. Treat examples as starting points; verify component choices and requirements before finalizing them.

When a preset is selected:
1. Inspect the current system.
2. Compare it with the desired configuration.
3. Identify required installations and configuration changes.
4. Use Softhub or the appropriate verified tool to obtain/install components.
5. Show a review of proposed changes.
6. Ask for confirmation before applying.

Never remove existing packages automatically just because a preset was selected.

### Package-removal workflow

Package removal must be a separate, explicit, reviewed workflow.

- Provide a simple checkbox-based view for ordinary users and a **More Details** view for experienced users.
- Relationship checkboxes for Depends, Pre-Depends, Recommends, and Suggests request an eligibility scan; they must not mean “delete every package of this type.”
- Never propose removing a required dependency while a remaining installed package still depends on it.
- Check permanent whitelists, the selected target profile, reverse dependencies, and temporary protection.
- Before applying, show the exact package list, the reason for each proposed removal, and anything that cannot be removed.
- Allow selecting or deselecting individual candidates, **Protect from this plan**, and **Show dependencies**.
- More Details should show package name, installation state when available, why it is proposed, remaining dependents/reverse dependencies, applicable protection lists, and why removal is blocked.
- Temporary protection applies only to the current plan and must not change permanent whitelist files.
- Support profile conversion, such as converting to CLI Base, but show every planned removal and require confirmation.
- Do not treat desktop-environment, window-manager, or file-manager replacement as ordinary package cleanup. Provide a safe path and ensure the user can continue through CLI/TTY if the graphical session is removed.

Dependency handling must be generic. For example, if two remaining programs require the same package, that package must remain; if no remaining program or protection rule needs it, it may be considered for removal.

### Tool inventory and privilege handling

Maintain a Tool Manager / Dependencies & Tools Inventory. For each tool, show availability, version when detectable, provider package when detectable, the chapter or operation that needs it, and whether it is optional.

Known integrations to investigate include:
- APT tools such as `apt-get` and `apt-cache`
- DPKG tools such as `dpkg-query`
- Penguins’ Eggs
- QEMU and `qemu-utils`
- virt-viewer
- Softhub
- optional EditFetch
- `pkexec`
- `systemctl` where required
- `rsync` where useful for backups
- `grub-mkconfig` and `update-initramfs` only for operations that need them
- possible ISO-related tools such as `xorriso`, `squashfs-tools`, `mtools`, and `ovmf`; verify before declaring them requirements

Do not assume that QEMU integration requires libvirt or virt-manager. Verify first.

Ask for explicit permission before installing missing tools. Offer a clear explanation and, where useful, a manual command. Use `pkexec` only for narrowly scoped privileged actions; do not run the whole GUI as root. Use safe process invocation, validate paths and arguments, and avoid shell interpolation where possible.

## Chapter 2: Forbidden and Allowed

The AI MUST NOT:

- Start implementation before the user explicitly says **start(in any lang)**.
- Start implementation before updating and reviewing both prompt files as required in Chapter -1.
- Change the agreed UX or chapter structure without discussing it with the user.
- Invent external-tool commands, dependencies, capabilities, or API behavior.
- Guess when source code, documentation, or a tool can be inspected.
- Copy old Bash utilities as application code. They may be used as functional references.
- Duplicate core logic between GUI and CLI.
- Make package-removal decisions without dependency and whitelist checks.
- Remove Core packages or allow Core protection to be bypassed.
- Automatically remove packages when a preset is selected.
- Install tools, modify the system, or perform destructive operations without clear user confirmation.
- Claim an operation succeeded unless its result was actually checked.
- Store passwords or expose secrets in logs.

The AI MUST:

- Keep the interface clear and beginner-friendly without making it childish.
- Explain what an action does, why it is needed, what it will change, and what happens next.
- Provide Back/Next navigation, progress preservation, contextual `[i]` explanations, and a review before risky actions.
- Put advanced technical information behind **More Details** where appropriate.
- Keep commands, package names, stable IDs, and machine-readable output untranslated.
- Prefer existing reliable tools over reinventing their functionality.

## Chapter 3: Guidance

Follow these principles in order:

1. **Inspect before designing:** Examine the current project, reference utilities, Softhub, Penguins’ Eggs, and relevant documentation before deciding how to integrate them.
2. **Plan before coding:** Agree on behavior, screens, data formats, safety rules, and file placement first.
3. **Keep the design understandable:** Prefer a small, clear workflow over unnecessary settings or speculative features.
4. **Separate responsibilities:** Keep GUI, CLI, shared core, chapter logic, tool integrations, language data, and tests organized.
5. **Use data-driven configuration:** Store languages, presets, and whitelists in clearly defined data files rather than embedding editable content throughout the code.
6. **Protect the system:** Back up before important changes, check package-manager state, detect conflicting APT operations, and preview risky actions.
7. **Handle interruption:** Provide recovery guidance and record enough operation state to identify what completed and what did not.
8. **Be honest about limitations:** If a tool cannot safely preview or reverse an action, explain that before asking the user to continue.
9. **Keep the first version focused:** Do not add speculative features such as full openQA automation unless the user approves them.

The following five safety features are required:
- Recovery System for interrupted important operations.
- Operation History with results and useful diagnostic details.
- Compatibility Checks for external-tool versions and Remaster OS.
- Disk Space Checks before ISO creation and backup operations.
- Dry Run previews wherever the underlying operation supports them.

Also:
- Check package database consistency and interrupted APT/dpkg operations before package changes.
- Never run conflicting package-manager operations simultaneously.
- Do not delete existing ISO files or backups without permission.
- Check a release ISO for accidental personal data or secrets.
- Validate the resulting ISO and calculate its SHA-256 checksum.
- Keep logs useful while excluding passwords and secrets.

## Chapter 4: Quotas and Limits

- Target system: Remaster OS, Debian-based, amd64.
- Required language/runtime: Python 3.
- GUI toolkit: GTK4; CLI must not depend on GTK4.
- Do not assume network access, root access, or availability of optional tools.
- Do not install dependencies or alter the host system without the user's approval.
- Do not promise that an operation is reversible unless a tested recovery method exists.
- Keep optional integrations optional and check them only when needed.
- Do not expand the first release with unapproved platforms, architectures, or unrelated features.

## Chapter 5: Validation

Test behavior; do not infer success from code inspection alone.

Validate at least:
- Language discovery, invalid JSON handling, English fallback, missing translations, placeholders, and RTL layout.
- Translator CLI without GTK4 and Translator GUI when GTK4 is available.
- GUI startup and CLI startup independently.
- Stable CLI IDs and machine-readable JSON output.
- Tool detection, missing-tool explanations, and version compatibility checks.
- Preset comparison and review without unintended package removal.
- Whitelist protection, Core protection, temporary protection, and custom profiles.
- Depends/Pre-Depends handling and reverse-dependency scenarios.
- Recommends/Suggests eligibility without blind deletion.
- Package removal previews, cancellation, and confirmation.
- Interrupted operations, recovery behavior, operation history, and APT conflict detection.
- Disk-space checks, ISO creation integration, QEMU launch, and ISO validation where the environment permits.

Use mock data or isolated test environments for destructive package scenarios. Do not test package removal on the user's live system unless the user explicitly approves a safe test.

For every test report, state:
- What was tested.
- The actual result.
- What passed or failed.
- What could not be tested and why.

## Chapter 6: Tools

Use the tools available in the working environment and inspect their actual interfaces before integration.

Expected project technologies:
- Python 3 for application logic.
- GTK4/PyGObject for the optional graphical interface.
- Python standard-library modules such as `json`, `pathlib`, and `subprocess` where suitable.
- APT/DPKG, Penguins’ Eggs, QEMU, virt-viewer, and Softhub as external integrations when verified and available.

Do not create substitute implementations for capabilities already provided by a suitable installed tool. If a required tool or source is unavailable, tell the user before implementation and identify exactly what is needed.

## Chapter 7: Final Result

Deliver:

1. **`.gitignore`:** Ignore Python caches, temporary files, build artifacts, generated test screenshots, and other non-source outputs.
2. **Project structure:** Provide the complete final `FILE_STRUCTURE.txt` beside the application folder. It must describe the whole delivery, including application files, tests, assets, packaging, Dev Docs, and AI Docs.
3. **Tests:** Provide a Markdown test report listing tests actually performed, their results, and anything that could not be tested.
4. **Dev Docs:** Create `Dev DOCS/` outside the application source folder. Explain contribution workflow, complete file structure, and the responsibility of each important file and folder.
5. **AI Docs:** Create `AI DOCS/` outside the application source folder. Explain the project purpose, definitions, architecture, workflows, rules, integrations, and enough context for a future AI agent to continue safely.
6. **README:** Include a contribution link near the top pointing to the contribution guide in Dev Docs, plus a short tutorial explaining how to launch the application.
7. **Packaging:** Provide suitable install, launcher, and uninstall workflows. Verify them rather than assuming they work.
8. **Final archive:** Provide one ZIP containing the application project folder, `Dev DOCS/`, and `AI DOCS/`.

The final response must include the project structure, the test report, known limitations, and the ZIP archive. Never claim that untested features work.
