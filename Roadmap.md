# Roadmap — TETRAS-IIIF/mirador-multi-user

Below is a concise, actionable roadmap grouped by **code**, **frontend**, and **features**. Each item includes a brief acceptance criterion.

---

## Code

- [ ] **Adopt Factory Design Pattern for domain objects**  
  _Create factories for entities returned by the backend (e.g., Media, Project, Group, Annotation) and use them across the app to normalize/validate data._  
  **Done when:** all object creations in services/hooks/components use factories; type guards provided; tests in place.

- [ ] **Generalize TanStack React Query usage**  
  _Introduce standardized query/mutation hooks, query keys, error handling, retries, and caching across all requests._  
  **Done when:** all network calls go through React Query hooks; shared `queryClient` config; devtools wired; stale times documented.

- [ ] **Monitoring of backend requests & errors**  
  _Add request/response logging, user-facing toasts, and error boundaries; optional integration point for Sentry/LogRocket._  
  **Done when:** errors surface with actionable messages; global error boundary present; 4xx/5xx rates observable.

- [ ] **Disk usage limit per user — backend plumbing**  
  _Add endpoints/fields to compute and enforce user quota; return remaining/used bytes._  
  **Done when:** API exposes usage and enforcement; exceeding uploads fail with clear errors; unit/integration tests exist.

- [ ] **Refactor SideDrawer component (core infra)**  
  _Extract layout, state management, and focus-trap logic; remove ad-hoc styling; ensure composability._  
  **Done when:** SideDrawer is a standalone, accessible primitive with tests and story.

- [ ] **Backend tests**  
  _Add unit and integration tests for API endpoints, services, and database operations._  
  **Done when:** coverage for critical paths >80%, CI runs backend test suite on every push/PR.

---

## Frontend

- [ ] **Fix media type detection in `ManifestCreationFormCanvases.tsx`**  
  _In `handleMediaURLChange`, PDF links are recognized (mimetype/extension) instead of defaulting to Image._  
  **Path:** `frontend/src/features/manifest/component/ManifestCreationFormCanvases.tsx`  
  **Done when:** entering a `.pdf` URL sets type=PDF; unit tests cover common types.

- [ ] **UI: Side panel should not overlap modals**  
  _Resolve z-index/focus stacking and scroll locking between SideDrawer and modal components._  
  **Done when:** opening any modal pins backdrop above side panel; no scroll bleed; ESC/focus works.

- [ ] **Side panel overlaying Mirador “Add resource” input**  
  _Adjust layout so inputs remain accessible; add responsive breakpoints._  
  **Done when:** input fully visible and clickable at common widths.

- [ ] **Mirador is vertically scrollable inside MMU (should not)**  
  _Contain Mirador in a non-scrolling pane; delegate scroll to main content only._  
  **Done when:** only the main page scrolls; Mirador canvas area stays fixed.

- [ ] **Display image full-size on manifest creation preview click**  
  _Open a lightbox/zoom overlay from media preview._  
  **Done when:** clicking preview opens full-size with zoom/pan and keyboard nav.

- [ ] **Caps Lock alert on password fields**  
  _Detect CapsLock on key events and show a non-blocking hint._  
  **Done when:** clear visual hint appears while CapsLock is active.

- [ ] **Refactor `MMUCard.tsx` (too abstract/complex)**  
  **Path:** `frontend/src/components/elements/MMUCard.tsx`  
  _Flatten component, remove unnecessary indirection, split into smaller presentational parts; improve prop typing._  
  **Done when:** cyclomatic complexity ↓, props well-typed, storybook examples added.

- [ ] **Refactor SideDrawer Component (frontend usage)**  
  _Replace custom behaviors with accessible patterns; unify animations; add ARIA & focus trapping._  
  **Done when:** SideDrawer passes accessibility checks and has consistent API.

- [ ] **Advanced Editor UX improvements**  
  - [ ] Fullscreen toggle  
  - [ ] Auto-sort objects  
  - [ ] Collapse all by default  
  - [ ] Undo/redo (local history)  
  **Done when:** all controls present with keyboard shortcuts; stable across refresh.

- [ ] **Unselect all annotations when adding/editing one**  
  _Prevent conflicting selections; ensure single-edit focus._  
  **Done when:** starting add/edit clears existing selections reliably.

- [ ] **Frontend tests**  
  _Add unit tests for components, hooks, and utils, plus e2e tests for main user flows._  
  **Done when:** coverage for UI-critical components >80%, CI runs frontend test suite on every push/PR.

---

## Features

- [ ] **Categories → Filtering**  
  _Once categories (as tags from motivation tagging or multibody purpose) are implemented everywhere, add UI filters (multi-select, search)._  
  **Done when:** users can filter lists and views by category tags; filters persist in URL.

- [ ] **Drag & drop on Manifest**  
  _Reorder canvases/items via drag & drop; keyboard-accessible ordering._  
  **Done when:** order persists; ARIA reorder controls available.

- [ ] **Disk usage limit (UI)**  
  _Show usage meter, quota warnings, and block oversize uploads gracefully._  
  **Done when:** users see used/remaining; upload flow enforces limits with guidance.

- [ ] **Project snapshots (named)**  
  _Create/read/restore named snapshots of a project state._  
  **Done when:** snapshot list with names & timestamps; diff/restore works.

- [ ] **User can leave a group voluntarily**  
  _Provide “Leave group” action with confirmation; handle ownership edge cases._  
  **Done when:** non-owner users can leave; ownership transfer rules documented.

- [ ] **Integrate Mirador download plugin**  
  _Add `mirador-dl-plugin` to enable downloads where appropriate._  
  **Repo:** https://github.com/ProjectMirador/mirador-dl-plugin  
  **Done when:** plugin loads, conforms to permissions, and appears in UI.

---

## Engineering Notes

- **Testing:** add component tests for media type detection, drawer/modals focus, and editor undo/redo; e2e for drag & drop and “leave group” flow.  
- **Accessibility:** verify with axe; ensure keyboard paths for all new interactions.  
- **Docs:** update contribution guidelines with React Query patterns, factory usage, and error reporting conventions.  
- **CI improvements:**  
  - Run frontend + backend tests on every PR  
  - Add linting, type checking, and formatting checks  
  - Add code coverage reports  
  - Consider adding Playwright or Cypress for e2e in CI  
  - Ensure Docker build passes before merge
