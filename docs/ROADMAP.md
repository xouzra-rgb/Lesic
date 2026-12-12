# Lesic Roadmap

This document records the current product direction. It is a planning document, not a claim that every item is implemented.

## 1. Windows desktop foundation

**Priority: highest**

- Stabilize the Windows desktop application.
- Preserve core playback and existing user functionality.
- Verify installation, upgrade, uninstall, and user-data behavior.
- Improve error handling, reliability, and startup behavior.
- Resolve or clearly document Windows-specific native-component limitations.
- Establish repeatable build, test, and packaging workflows.

Android development is deferred until the Windows version reaches a mature and reliable state.

## 2. Product identity and interface redesign

- Replace remaining user-facing BitChord branding with Lesic branding where appropriate.
- Redesign the UI and UX so the product has a distinct visual identity.
- Keep interaction patterns consistent across the application.
- Preserve upstream legal attribution and notices; rebranding must not remove required credits.

## 3. Design system and themes

- Establish a centralized design system.
- Centralize reusable colors, typography, spacing, shapes, and component styles.
- Build a consistent theme system.
- Allow visual direction to be guided by references selected by the user.

## 4. Interactive album artwork (PC-exclusive)

Explore an interactive desktop album-artwork experience:

- Artwork responds subtly to pointer hover.
- Clicking artwork triggers a flip interaction.
- The reverse side can reveal track metadata.
- Motion and transitions should remain smooth and should not interfere with playback or accessibility.

## 5. Quality and release readiness

- Add and maintain regression tests for critical desktop behavior.
- Validate MSI and portable distribution workflows.
- Verify clean installation and upgrade scenarios without risking existing user data.
- Document build prerequisites and known platform limitations.
- Prepare complete source and third-party license notices before distributing binaries.

## Deferred

- Android application development: deferred until Windows is mature.
- Extension and marketplace ecosystem: excluded from the current roadmap to keep the product focused.
