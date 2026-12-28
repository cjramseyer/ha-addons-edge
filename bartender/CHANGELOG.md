# Changelog since v0.26.3
- Merge pull request #228 from cjramseyer/dev

fix(release-drafter): use correct change-template variables 
- Merge pull request #227 from cjramseyer/fix/release-drafter-variables

fix(release-drafter): use correct change-template variables 
- fix(release-drafter): use correct change-template variables

Replace undefined \ with \ which provides
the PR number or commit reference.

Updated template:
  FROM: - \ @\ (#\)
  TO:   - \ (\) \

This ensures release notes display PR/commit references correctly instead
of showing literal variable names.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #226 from cjramseyer/dev

fix(release-drafter): revert to working labels syntax 
- Merge pull request #225 from cjramseyer/fix/release-drafter-labels-syntax

fix(release-drafter): revert to working labels syntax 
- fix(release-drafter): revert to working labels syntax

The 'when' field with array syntax was invalid. Reverted to the proven
'labels' field syntax which is widely supported and has worked reliably.

Also updated change-template to use new namespaced variables:
- \ instead of \
- \ instead of \
- \ instead of \

Added 'Breaking Changes' category, 'bugfix' and 'new-feature' labels
to match the repository's label scheme.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #224 from cjramseyer/dev

fix(release-drafter): migrate to new syntax 
- Merge pull request #223 from cjramseyer/fix/release-drafter-config

fix(release-drafter): migrate to new syntax 
- fix(release-drafter): migrate to new release-drafter syntax

- Replace deprecated 'labels' field with 'when' conditions in categories
- Replace deprecated 'version-resolver' structure with 'semver-increment' in categories
- Update 'change-template' to use new namespaced variables (\, \, \)
- Add 'Breaking Changes' category with 'major' semver-increment
- Include 'bugfix' label in patch version category
- Include 'new-feature' label in minor version category

Fixes release-drafter workflow failures due to deprecated configuration syntax.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #222 from cjramseyer/dev

Release: Improve category management and shopping list UX 
- Merge pull request #221 from cjramseyer/fix/category-dropdown-stock-and-shopping

Improve category management and shopping list UX 
- Filter out removed categories from saved hidden categories

Updated normalize_hidden_stock_categories() to only include categories that
are in the current DEFAULT_HIDDEN_STOCK_CATEGORIES list. This removes Ice,
Ingredients, and Garnishes from existing saved settings that may contain them.

Changes:
- Added validation to filter old/removed categories when normalizing
- Only categories in DEFAULT_HIDDEN_STOCK_CATEGORIES are retained
- Existing saved data with removed categories will be cleaned on load

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Remove Garnishes from default hidden stock categories

Garnish is already in the category list; Garnishes is redundant.

Changes:
- Removed 'Garnishes' from DEFAULT_HIDDEN_STOCK_CATEGORIES in bar_stock.py

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Remove Ingredients from default hidden stock categories

Ingredients is too general and not suitable for the hidden categories list.

Changes:
- Removed 'Ingredients' from DEFAULT_HIDDEN_STOCK_CATEGORIES in bar_stock.py

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Remove Ice from default hidden stock categories

Ice is assumed to be available and doesn't need to be managed or hidden
from shopping lists by default.

Changes:
- Removed 'Ice' from DEFAULT_HIDDEN_STOCK_CATEGORIES in bar_stock.py

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Display Bar Stock Categories in two-column layout

Updated the stockCategoryList grid to display category rows in two columns
for better use of horizontal space.

Changes:
- Changed stockCategoryList from stack-gap-sm to 2-column grid layout
- Grid columns: 1fr 1fr (equal width)
- Gap: 1rem between items

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Fix: Ensure all categories are displayed and sorted alphabetically

Merge stock_category_choices and public_stock_hidden_categories to show all
items (some categories may only exist in the app-only list). Sort alphabetically
to maintain consistency. Preserve original app-only checkbox state when loading.

Changes:
- loadStockCategories() now merges both category lists
- replaceStockCategories() merges incoming categories with existing app-only ones
- All categories sorted alphabetically by locale
- collectStockCategories() and collectAppOnlyCategories() return sorted results
- No categories are lost during load/save cycles

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Simplify category management with inline app-only checkboxes

Combined category and app-only status into a single row with:
- Text input for category name
- Inline checkbox to mark as app-only (hide from shopping lists)
- Remove button

Changes:
- Each category row now has an app-only checkbox (not a separate section)
- Preserves the original category order and checked state
- Added collectAppOnlyCategories() to gather checked categories
- Updated loadStockCategories() to load with correct app-only state
- Removed the separate publicStockHiddenCategories section
- Form now collects both stock_category_choices and public_stock_hidden_categories

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Combine Bar Stock Categories and App-Only Stock Categories into one section

Merged the 'App-Only Stock Categories' checkboxes into the 'Bar Stock Categories'
section for a cleaner, more intuitive UI. The app-only category checkboxes now
dynamically update whenever the category list is modified, allowing users to
manage both the available categories and their visibility in one place.

Changes:
- Moved app-only categories checkboxes to Bar Stock Categories section
- Added updateAppOnlyCategoriesCheckboxes() function to sync checkboxes
- Checkboxes update when categories are added, removed, or edited
- Removed the now-redundant separate section from General settings

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Fix: Use custom stock categories in App-Only Stock Categories selector

The 'App-Only Stock Categories' section in Settings was showing all possible
categories from various sources instead of using the user's custom categories
from the 'Bar Stock Categories' section.

Changed to use stock_category_choices directly from settings, which ensures
the hidden categories selector is always showing the same categories that the
user has configured in the Bar Stock Categories management section.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- UX: Add chevron indicator to collapsible settings sections

Add a visual chevron (▼) indicator to the left of each settings section title
to clearly show that the sections are expandable/collapsible. The chevron
rotates 90 degrees with a smooth animation when sections are expanded.

This improves discoverability and provides visual feedback for the
collapsible/expandable state of each settings section.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Feat: Make bar stock categories editable in settings

Add the ability to manage bar stock categories from the Settings page. Users
can now:
- Add or remove categories from the available list
- Reset categories to built-in defaults
- Categories are stored in settings and sync across all pages

Backend changes:
- Add stock_category_choices to default settings
- Create _normalize_stock_category_choices() function
- Add /api/settings/stock-categories/reset endpoint
- Include stock_category_choices in allowed settings fields

Frontend changes:
- Add 'Bar Stock Categories' section in Settings
- Implement category management UI with Add/Remove buttons
- Load categories from settings.stock_category_choices in stock.html
- Update settings.html with stock category form handling

This allows users to customize the list of categories shown in the bar stock
dropdown instead of being limited to hardcoded defaults.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Feat: Preserve scroll position and add scroll-to-top button on shopping list

When editing a bar stock item from the shopping list and saving, the page now
remains at the same scroll position instead of jumping to the top.

Changes:
- Save scroll position to sessionStorage before redirecting to shopping list
- Restore scroll position when page loads
- Add a scroll-to-top button that appears when scrolled down more than 300px
- Button is hidden during print view and styled with smooth animations

Fixes: Shopping list scrolls to top after editing stock item

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Fix: Repopulate category dropdown when opening stock item modal

When editing a bar stock item or clicking 'Add to Bar Stock' from the shopping
list, the category dropdown was only showing the current category instead of
all available categories.

The fix ensures populateCategoryOptions() is called each time the modal is
opened, which rebuilds the datalist with all available categories from both
the default list and existing stock items.

Fixes: Category dropdown only shows current category when editing stock items
       or adding items from shopping list

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
