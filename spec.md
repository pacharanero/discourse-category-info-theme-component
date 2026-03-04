# Specification

## Goal

Add a small “info” button to each category row in the category listing view. Clicking it opens an unobtrusive UI (popover/drawer) that shows:

- Which groups can **see** the category
- Which groups can **reply** in the category
- Which groups can **create** topics in the category
- Optionally, a short excerpt from the category’s **About Topic**

This extra detail is only visible to a configurable set of users (by group membership).

## Non-goals

- Redesign the category page itself
- Replace or remove core Discourse permission management UX
- Expose confidential category settings to unauthorized users

## User story

As a user who has permission to view “category info”, I want to quickly see who can view/reply/create topics in a category from the category list, so that I can choose the correct place to post.

## Acceptance criteria

1. In the category listing view, each category row shows an “info” button.
2. Clicking “info” opens an unobtrusive UI attached to that category row.
3. The UI displays:
	- Visible groups (who can **see**)
	- Reply groups (who can **reply**)
	- Create groups (who can **create**)
4. If configured, the UI also shows a short excerpt of the category’s About Topic (first post).
5. Only users allowed by theme component settings can see the button and popup.
6. The UI is accessible:
	- Button has an ARIA label
	- Popup is keyboard reachable and dismissible (Escape / click outside)
7. The UI is performant: it does not load About Topic data for all categories upfront.

## Settings

Add/confirm theme component settings in [settings.yml](settings.yml):

- `allowed_groups` (list): groups that can see the info button and popup.
  - Semantics: if empty, default to staff-only (safe default).
- `show_about_excerpt` (bool): whether to show About Topic excerpt.
- `about_excerpt_max_length` (int): maximum characters for excerpt (e.g., 280).
- `show_permission_details_to_staff_only` (bool, optional): if true, only staff see permissions even if in allowed groups.

## UX / UI behavior

### Placement

- Add the “info” button near the category name in the category list item.
- The button should be visually subtle and not break existing layout.

### Interaction

- Default state: button visible (for allowed users), popup hidden.
- Click button:
  - toggles popup open/closed
  - closes any other open category-info popups on the page
- Close conditions:
  - Escape key
  - click outside popup
  - navigating away / rerendering list

### Popup content

Render in this order:

1. Category name (header)
2. Permissions (three rows):
	- “Can see:” group list
	- “Can reply:” group list
	- “Can create:” group list
3. About excerpt (optional):
	- Title: “About”
	- Excerpt text
	- Link to the About Topic (or category page) if available

### Group list formatting

- Display group names as plain text or pills.
- If a permission is granted to “everyone” (e.g., `everyone` / `trust_level_0` depending on Discourse semantics), render as “Everyone”.
- If no groups exist for a permission (unexpected), render “(none)”.

## Data requirements

### Permission data

The theme component must determine the category’s allowed groups for:

- See
- Reply
- Create

Implementation notes:

- Prefer using data already present in the category list payload if it includes permission/group IDs.
- If not available in the category list serializer, fetch details on demand for the clicked category.
  - Use the category endpoint (or a small custom endpoint if needed) that returns group permissions.
  - Cache results per category ID for the session to avoid repeated requests.

### About Topic excerpt

- Only fetch About Topic content when:
  - `show_about_excerpt` is enabled, and
  - the popup is opened for a category, and
  - the excerpt is not already cached.
- Excerpt should use plain text (strip HTML) and be truncated to `about_excerpt_max_length`.

## Security / privacy

- If a category is not visible to the current user, it will not appear in the list; do not attempt to fetch or display it.
- Even for visible categories, do not expose additional permission detail unless the user is in `allowed_groups` (or staff).
- When fetching additional data, handle 403/404 gracefully: show “Permission details unavailable”.

## Implementation plan (step-by-step)

### Step 1 — Document settings and defaults

1. Define/confirm settings in [settings.yml](settings.yml): `allowed_groups`, `show_about_excerpt`, `about_excerpt_max_length`.
2. Ensure safe defaults: if `allowed_groups` is empty, treat as staff-only.

### Step 2 — Add “info” button to category listing rows

1. Identify the category list row component/connector used by this theme component (likely in [javascripts/discourse/api-initializers/discourse-category-info-theme-component.gjs](javascripts/discourse/api-initializers/discourse-category-info-theme-component.gjs)).
2. Render an “info” icon/button per row.
3. Gate visibility:
	- Resolve current user group membership
	- Show button only if user is staff OR in `allowed_groups`.
4. Add accessibility attributes:
	- `aria-label="Category info"`
	- `aria-expanded` reflecting popup state

### Step 3 — Build the unobtrusive popup UI

1. Create a small popup component that can be anchored to the clicked row.
2. Ensure only one popup is open at a time.
3. Implement dismissal:
	- click outside
	- Escape key
4. Add basic styling in [common/common.scss](common/common.scss) (or appropriate stylesheet):
	- compact layout
	- max width
	- subtle border/shadow
	- respects light/dark themes

### Step 4 — Permissions data resolution

1. Decide data source:
	- If category list payload already contains group permission fields: map them directly.
	- Otherwise implement on-demand fetch per category.
2. Implement a `CategoryInfoService` (or module) that provides:
	- `getPermissions(categoryId) -> { seeGroups, replyGroups, createGroups }`
	- in-memory cache keyed by categoryId
3. Add loading states to the popup:
	- “Loading…” while fetching
	- error message on failure

### Step 5 — About Topic excerpt (optional)

1. Only if `show_about_excerpt` is enabled:
	- fetch About Topic first-post cooked/raw content on-demand.
2. Convert to plain text and truncate to `about_excerpt_max_length`.
3. Display excerpt in popup under an “About” heading.
4. Add a link:
	- Prefer linking to the About Topic if URL is available
	- Otherwise link to the category page

### Step 6 — Internationalization

1. Add locale strings in [locales/en.yml](locales/en.yml):
	- “Can see”, “Can reply”, “Can create”, “About”, “Loading”, “Permission details unavailable”, “Everyone”
2. Ensure UI uses I18n keys, not hardcoded strings.

### Step 7 — Automated tests

1. Add/update acceptance tests in [test/acceptance](test/acceptance):
	- button visible only to allowed users
	- clicking opens popup
	- popup shows three permission rows
	- popup closes on Escape
	- if `show_about_excerpt` enabled, excerpt appears after fetch
2. Add/update system spec(s) in [spec/system/core_features_spec.rb](spec/system/core_features_spec.rb) if appropriate for theme component behavior:
	- verify staff-only default when `allowed_groups` empty

### Step 8 — Performance and edge cases

1. Ensure no mass-fetching on initial page load.
2. Cache per category for the session.
3. Handle missing permission data gracefully.
4. Ensure mobile layout is usable (popup can switch to full-width panel on small screens).

## Open questions (to resolve during implementation)

1. What exact API/serializer fields are available in the category list response for permission groups?
2. What’s the canonical mapping in this Discourse version from permissions to group lists (especially for “everyone”)?
3. Should moderators be treated like staff for gating (common in Discourse), or strictly staff?
