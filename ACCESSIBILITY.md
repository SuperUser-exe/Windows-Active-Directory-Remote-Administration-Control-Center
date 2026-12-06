# Accessibility

Accessibility matters to **Windows AD Remote Administration Control Center (WADRACC)** because IT administrators, systems engineers, and helpdesk specialists should be able to operate the desktop application, read the documentation, and participate in the community regardless of visual, motor, or assistive-technology needs.

This statement explains what WADRACC prioritizes today, how contributors should keep documentation and scripts accessible, what environments are supported, known user-experience limitations, and how to report a barrier.

## Priorities

WADRACC has not undergone a formal third-party accessibility audit, so we do not claim formal standards conformance. Instead, we continuously prioritize practical usability improvements across the application and its documentation:

* **Keyboard access:** High-frequency inventory, remote support, and diagnostic actions include universal keyboard shortcuts (`Ctrl + S` / `Ctrl + F` Quick Search, `Enter` Remote Shadow, `Ctrl + Enter` RDP, `Ctrl + P` Ping, `Ctrl + T` Remote Console, `Ctrl + I` Hardware Diagnostics, `ESC` to clear or close dialogs).
* **Visual readability:** The desktop interface offers instant switching between **Dark Theme** and **Light Theme** with color-coded status badges accompanied by text labels rather than relying on color alone.
* **Flexible multi-window layout:** Secondary diagnostic and management windows open as independent taskbar windows (`Alt + Tab` friendly) so operators can resize, zoom, or place tools across multiple monitors.
* **Accessible documentation and exports:** User guides and release notes are written in plain language and provided in both Markdown (`.md`) and plain text (`.txt`), while directory and inventory reports export to HTML, CSV, Excel, and PDF.

## Contributor expectations

Application binaries are maintained privately, while community contributions apply to `README.md`, `Documentation/`, and `PS Scripts/`:

* Write documentation updates in clear, plain language and use descriptive headings, lists, and link text.
* Provide meaningful alternative text (`alt`) for any screenshots or diagrams added to Markdown documentation.
* Keep plain-text (`.txt`) documentation twins synchronized with Markdown updates so screen-reader and terminal users receive identical information.
* Describe what you checked (for example, keyboard flow, heading structure, or PowerShell console readability) when submitting documentation or script changes.

## Reporting accessibility issues

If you encounter a barrier in WADRACC, its documentation, or its PowerShell onboarding scripts, please report it using whichever channel is easiest for you:

* **GitHub Issues:** https://github.com/SuperUser-exe/Windows-Active-Directory-Remote-Administration-Control-Center/issues
* **GitHub Discussions:** https://github.com/SuperUser-exe/Windows-Active-Directory-Remote-Administration-Control-Center/discussions/new/choose

Helpful details to share (only share what you are comfortable providing):

* The task you were trying to complete and where the barrier occurred (window, dialog, doc page, or script)
* What happened versus what you expected
* Your Windows version, display scaling percentage, theme mode, and any assistive technology used
* Screenshots or short screen recordings are **optional**, and you never need to disclose a disability or medical information.

### Severity

Maintainers assign or confirm severity during triage (reporters do not need to classify it):

* **Critical / Blocking:** Prevents completing an essential task with no practical workaround (for example, a keyboard trap or unreadable modal action button).
* **High:** Makes a primary workflow significantly harder or requires a cumbersome workaround (for example, missing focus order across a tool window).
* **Medium / Low:** Minor layout overlap, unclear label text, or formatting friction that still allows the task to be completed.

### How we respond

* **Acknowledgment:** Maintainers aim to acknowledge new accessibility reports within **3 business days**.
* **Updates & Workarounds:** If a workaround exists (such as a keyboard shortcut, alternative export format, or `.txt` documentation file), we will share it while investigating a fix.
* **Verification:** Once a fix or documentation improvement is shipped in a release, we will update the issue and invite you to verify that the barrier is resolved.

## Ownership and maintenance

Accessibility across WADRACC, its documentation, and community templates is maintained by the project author (**Askarali Mattummal**). This statement is reviewed alongside major public releases and updated whenever supported platforms, shortcuts, or known limitations change.

## Supported environments

WADRACC is designed for and tested on:

* **Operating Systems:** Windows 10, Windows 11, and Windows Server 2012 R2, 2016, 2019, 2022, and 2025 (64-bit)
* **Runtime:** .NET Framework 4.0+ / 4.8
* **Input Methods:** Mouse, keyboard shortcuts, and standard Windows window switching (`Alt + Tab`, `ESC`)
* **Themes & Formats:** Built-in Light and Dark UI themes; Markdown (`.md`) and plain-text (`.txt`) documentation; HTML, CSV, Excel, and PDF report exports

Combinations involving third-party screen readers or custom high-contrast Windows themes have not yet been formally evaluated across all 20+ feature suites.

## Known limitations

No formal accessibility evaluation has been completed across every screen, and the following user-experience limitations are known today:

* **Complex data visualizations:** Interactive 3D cushion disk treemaps, live telemetry sparklines, and drag-and-drop server topology diagrams are primarily visual and may not convey full structural context to screen readers; tabular views and CSV/HTML/Excel exports provide an alternative way to inspect underlying data.
* **High display scaling:** Dense multi-column inventory and monitoring tables may require horizontal scrolling on smaller screens or at Windows display scaling above 150%.
* **Some dialogs and grids:** Certain secondary diagnostic tables and custom controls have not been fully audited for complete screen-reader focus narration and tab-order consistency.

## Feedback and improvements

Suggestions for improving this accessibility statement or WADRACC's usability practices are always welcome in [GitHub Discussions](https://github.com/SuperUser-exe/Windows-Active-Directory-Remote-Administration-Control-Center/discussions) or via a documentation pull request. For active barriers, please use the reporting steps above.
