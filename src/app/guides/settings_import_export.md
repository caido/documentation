---
description: "A step-by-step guide to exporting and importing keyboard shortcuts and sidebar layout settings in Caido."
---

# Importing and Exporting Settings

You can save your keyboard shortcuts and sidebar layout to a JSON file, then restore that file later or share it with someone else.

**Click** on the account button <code><Icon icon="fas fa-user" /></code> in the top-right corner of the Caido user-interface, select `Settings`, and open the `Import & Export` tab.

<img alt="The Import & Export settings tab." src="/_images/settings_import_export.png" center/>

The file can include:

- `Shortcuts`
- `Sidebar layout and position`

Workflows, filters, scopes, match and replace rules, and environment variables stay on their own pages. Export those separately.

## Exporting Settings

1. In the `Export` section, leave `Shortcuts`, `Sidebar layout and position`, or both selected.
2. **Click** `Export settings`.

Caido downloads the selected settings as a JSON file.

## Importing Settings

1. In the `Import` section, **click** `Choose file` and select a settings JSON file.
2. In the `Review import` dialog, choose `Merge` or `Replace`.
3. Clear the checkbox for any setting you want to leave unchanged.
4. **Click** `Apply`.

<img alt="The Review import dialog with Merge selected." src="/_images/settings_import_review.png" center/>

The dialog lists how many settings are new, changed, removed, or in conflict. Review that summary before you apply the file.

### Merge

`Merge` adds settings from the file. Settings that are not in the file stay as they are.

Use `Merge` when you want to add shortcuts or a sidebar layout from someone else without removing the settings you already have.

### Replace

`Replace` makes your settings match the file. Settings that are not in the file are removed.

::: warning
`Replace` removes shortcuts and sidebar layout settings that are not in the imported file. Export your current settings first if you want a copy you can restore.
:::

## Shortcuts from Another Instance

Shortcuts for plugins or workflows that are not installed on this instance are grouped under `Not available on this instance`. Those checkboxes stay cleared.

::: info
These shortcuts belong to plugins or workflows that are not installed here. If you import them, they start working once that plugin or workflow is installed.
:::
