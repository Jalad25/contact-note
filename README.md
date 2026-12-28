<p align="center">
  <img src="assets/PluginBanner.png" alt="Contact Note" align="center" width=800>
</p>

<p align="center">
  <a href="https://github.com/jalad25/contact-note/releases/latest"><img src="https://img.shields.io/github/v/release/Jalad25/contact-note?label=Latest%20Release&logo=Github" alt="GitHub release"></a>
	<a href="https://community.obsidian.md/plugins/contact-note"><img src="https://img.shields.io/badge/Obsidian-Install-7c3aed?logo=obsidian&logoColor=white"></a>
</p>
<p align="center">
  <a href="https://community.obsidian.md/plugins/contact-note"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fobsidianmd%2Fobsidian-releases%2Fmaster%2Fcommunity-plugin-stats.json&query=%24%5B%22contact-note%22%5D.downloads&label=Obsidian%20Downloads&color=7c3aed&logo=obsidian&logoColor=white" alt="Obsidian Downloads"></a>
  <a href="https://github.com/jalad25/contact-note/releases"><img src="https://img.shields.io/github/downloads/Jalad25/contact-note/total?label=Assets%20Downloaded&logo=Github" alt="Assets downloaded"></a>
</p>
<p align="center">
		<a href="https://community.obsidian.md/plugins/contact-note#scorecard"><img alt="Obsidian Scorecard" src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Jalad25/contact-note/badges/contact-note.json"></a>
	<a href="https://obsidianpluginaudit.com/audit/contact-note/latest"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.obsidianpluginaudit.com%2Fbadge%2Fcontact-note%2Flatest.json&cacheSeconds=60&label=3rd%20Party%20Obsidian%20Plugin%20Audit"></a>
</p>

# Contact Note

An [Obsidian](https://obsidian.md/) plugin that turns frontmatter in notes designated as contacts into visual contact cards. Browse them with a built-in searchable, filterable view or surface them through an Obsidian Bases view that adds sorting, grouping, and extensive filtering and search.

[assets/Preview.mp4](https://github.com/user-attachments/assets/f6eadae9-9225-4b7b-8591-f3df1e274632)

## Features

- **Contact Card in Note** — Renders a contact card in reading mode for any note identified as a contact.
- **Contacts View in a dedicated panel** — A dedicated sidebar view that lists all contact notes with search, alphabet filter, display options, and a filter limiting the view to entries that match one or more frontmatter conditions.
- **Contacts View in an Obsidian Base** — Render the same contact cards inside an Obsidian `.base` file, with grouping, sorting, searching, and filtering driven by Bases.
- **Contact Note Template** — Create new contacts from the contacts panel or a base view with an auto-generated frontmatter template.
- **Contact File Naming Enforcement** — Enforces file naming in `First Middle Last` format automatically. Duplicate names are disambiguated with a numeric suffix.
- **Multiple Values for Certain Frontmatter Properties** — Supports multiple emails, phone numbers, and social media profiles per contact.
- **Contact Note Identification** — Contacts identified by folder or tag.
- **Light and Dark Mode Support** — All plugin UI is styled for both Obsidian themes.
- **Desktop and Mobile Support** — Works in the Obsidian desktop application and the Obsidian mobile app.

## Installation

### Obsidian Community Plugins

1. Open Obsidian and go to **Settings → Community plugins**.
2. If restricted mode is on, select **Turn on community plugins**.
3. Select **Browse** and search for **Contact Note**.
4. Select **Install**, then **Enable**.

### BRAT

[BRAT](https://github.com/TfTHacker/obsidian42-brat) installs plugins directly from their GitHub repository and auto-updates them on each release.

1. Install **BRAT** from **Settings → Community plugins → Browse** and enable it.
2. Open the command palette (`Ctrl+P` (Windows) or `Command+P` (macOS)) and run **BRAT: Add a beta plugin for testing**.
3. Enter the repository URL: `https://github.com/Jalad25/contact-note`.
4. Choose whether to track the latest release or the latest commit, then select **Add Plugin**.
5. Open **Settings → Community plugins** and enable **Contact Note**.

To get future updates, run **BRAT: Check for updates to all beta plugins** from the command palette, or enable auto-update in BRAT's settings.

### Manual

1. Download `main.js`, `manifest.json`, and `styles.css` from the latest release.
2. In your vault, create the folder `.obsidian/plugins/contact-note/` if it does not already exist.
3. Copy the downloaded files into that folder.
4. Open Obsidian, go to **Settings → Community plugins**, and enable **Contact Note**.
## Usage

### Identifying Contact Notes

A note is treated as a contact note in one of two ways, configured in settings:

- **By folder**: any note inside a specified folder (e.g. `Contacts/`) is a contact note. The match is **recursive**, meaning every note in the folder *and any of its subfolders* is treated as a contact, so you can group contacts into nested folders (`Contacts/Work/`, `Contacts/Family/`, etc.) without losing them from the view.
- **By tag**: any note tagged with a specified tag (e.g. `#contact`) is a contact note.

### Creating a Contact Note

To manually create a new contact, create a new note with at least the `firstName` and `lastName` frontmatter properties in either the path of contact notes or with the contact tag specified in the plugin settings. For a list of all frontmatter properties recognized by the plugin, see [Contact Note Frontmatter Reference](#contact-note-frontmatter-reference) below.

To create a new contact using the plugin's template, select the **user-plus** button in the panel header or the **New** button in the base view to open the new contact dialog. Enter a first and last name and select **Create**.

A new note will be created with a pre-populated frontmatter template and opened automatically.

> [!IMPORTANT]
> The plugin automatically renames contact notes to match the format `First Middle Last` whenever the `firstName`, `middleName`, or `lastName` frontmatter values change. Manual renames are also corrected.
>
> If a file with the target name already exists, the new contact is renamed to `First Middle Last 1` (incrementing the suffix until the name is unique) and a notice is shown so you know the disambiguation happened.

### Browsing Contacts

There are two ways to browse contacts in the vault:

- **[Sidebar Panel](#contacts-view-in-a-panel)** — A dedicated sidebar panel that lists every contact's card with search, alphabet filter, and a configurable view filter.
- **[Bases View](#contacts-view-in-a-base)** — A custom view type for Obsidian Bases that lists every contact's card inside a `.base` file and adds Bases' searching, grouping, sorting, and filtering on top.

Both surfaces render the same contact cards and offer the same display options (`Condensed`, `Show contact details`, `Last name first`).

## Contact Note Frontmatter Reference

All fields are optional except `firstName` and `lastName`.

> [!NOTE]
> Any of the property names below can be renamed to suit your existing notes, and any except `firstName`, `middleName`, and `lastName` can be turned off. See [Frontmatter Properties Customization](#frontmatter-properties-customization) in the Settings Reference.

| Field | Type | Description |
|---|---|---|
| `firstName` | text | **Required.** The contact's first name. |
| `lastName` | text | **Required.** The contact's last name. |
| `middleName` | text | Middle name or initial. Used in the display name and file name. |
| `displayName` | text | Overrides the resolved display name everywhere if set. |
| `title` | text or `[[wikilink]]` | Job title or role. If set to an internal link, the contact card renders it as a clickable link. See [Internal Links](#internal-links). |
| `company` | text or `[[wikilink]]` | Company or organization name. If set to an internal link, the contact card renders it as a clickable link. See [Internal Links](#internal-links). |
| `department` | text or `[[wikilink]]` | Department, team, or division within the company. If set to an internal link, the contact card renders it as a clickable link. See [Internal Links](#internal-links). |
| `birthday` | text | Birthday. Any format works (e.g. `1990-04-15`, `April 15`, `4/15`). Only displayed on the contact card in reading mode, not in the panel or base views. |
| `lastInteraction` | text | Date you last interacted with the contact. Any format works (e.g. `2026-04-12`, `April 12`, `4/12`). Only displayed at the top-right of the contact card in reading mode, not in the panel or base views. |
| `emails` | text or list | One or more email addresses. |
| `phoneNumbers` | text or list | One or more phone numbers. |
| `photo` | text | Vault path to a photo file (e.g. `Attachments/jane.jpg`). |
| `aliases` | list | Obsidian aliases for the note. Pre-populated with `firstName` on creation when using the new contact dialog. Not used directly by plugin. |
| `socials` | list | List of social media handles. See [Socials](#socials) below. |

**Example:**

```yaml
---
firstName: Geordi
middleName: Terror
lastName: La Forge
displayName: Papa
company: Geordi Bytes LLC.
department: Snack Acquisition
title: Professional Cutie
emails:
  - geordi@notarealemail.com
phoneNumbers:
  - 123-456-7890
birthday: 2013-05-23
lastInteraction: 2026-05-18
photo: Attachments/Geordi.jpg
aliases:
  - Geordi
socials:
  - github: geordiBytes
  - linkedin: geordi-bytes
---
```

### Socials

Social profiles are defined as a list of single-key objects under the `socials` frontmatter field. The key is the platform name and the value is the handle (the `@` prefix is optional).

```yaml
socials:
  - twitter: geordibytes
  - github: geordiBytes
  - linkedin: geordi-bytes
```

Supported platforms:

| Platform | Key |
|---|---|
| Bluesky | `bluesky` |
| Discord | `discord` |
| Facebook | `facebook` |
| GitHub | `github` |
| Instagram | `instagram` |
| LinkedIn | `linkedin` |
| Pinterest | `pinterest` |
| Reddit | `reddit` |
| Snapchat | `snapchat` |
| Telegram | `telegram` |
| TikTok | `tiktok` |
| Twitch | `twitch` |
| Twitter / X | `twitter` |
| YouTube | `youtube` |

Platforms not in this list will still display the handle as plain text without a link.

## Contact Card

![Contact card](assets/screenshots/contact-card.png)

In reading mode, any contact note with a valid `firstName` and `lastName` frontmatter renders a contact card in place of the frontmatter block. The card displays the contact's photo, name, title, company, department, birthday, email addresses, phone numbers, social media profiles, the date of last interaction, and the date the note was last modified.

### Display Name Resolution

The display name is resolved in the following order:

1. `displayName` if set and not turned off in the plugin settings
2. `firstName` + `middleName` + `lastName`

### Photo Display

If the `photo` path is not set, the contact card displays a default person icon in its place. If the `photo` property is turned off in the plugin settings, the card has no photo area at all.

### Collapsible Details

By default, socials, emails, and phone numbers are always visible on the contact card. Enable **Show details as collapsible lists** in the plugin settings to show each one as a separate list that starts collapsed, with its label as the heading. Click a label to expand or collapse its list.

### Detail Labels

Socials, emails, and phone numbers each have a label above them on the contact card. Disable **Show detail labels** in the plugin settings to hide the labels. Labels are always shown when **Show details as collapsible lists** is enabled, since they are used to expand and collapse each list.

The default labels are **Socials**, **Email**, and **Phone**. To use your own, fill in the **Label** column in the plugin settings. Custom labels are used in contact notes, the panel, and bases, whether or not details are shown as collapsible lists. See [Frontmatter Properties Customization](#frontmatter-properties-customization).

### Internal Links

The `title`, `company`, and `department` properties accept Obsidian internal links (`[[Some Note]]` or `[[some-note|Display Text]]`). When the linked note exists in the vault, the contact card renders the value as a clickable internal link with hover preview support. When the linked note does not exist, the card renders the display text as plain text.

```yaml
company: "[[Acme Corp]]"
title: "[[Senior Engineer|Sr. Engineer]]"
```

If the value is plain text rather than a wikilink, it renders unchanged.

## Contacts View in a Panel

Open the contacts view in a panel by selecting the **book-user** ribbon icon or running the **Open contacts view in panel** command.

### Header Buttons

| Icon | Action |
|---|---|
| **New contact** | Open the New contact dialog. |
| **Search contacts** | Toggle the search bar (see [Search](#search)). |
| **View options** (`⋮`) | Open the view options menu. |

### Search

Select the **search** icon in the header to show the search bar. The search filters by first name, last name, middle name, and display name.

### View Options Menu

The `⋮` menu contains options that affect the current view only and are persisted across sessions:

| Option | Description |
|---|---|
| Condensed | Show only the photo and name on each card. Hides and disables **Show contact details** while enabled. |
| Show contact details | Expand each card to include emails, phone numbers, and socials. Available only when **Condensed** is disabled. |
| Last name first | Overrides the resolved display name and displays names as `Last, First Middle`. Does not affect the contact card within a note. |
| Edit view filter… | Open the [View Filter](#view-filter) editor. |

### View Filter

Add one or more filter conditions to limit which contacts appear in the panel view. All conditions must match for a contact to be shown (AND logic). Open the editor from **Edit view filter…** in the view's `⋮` menu.

Each condition targets a frontmatter property by key and supports the following operators:

| Operator | Value required | Description |
|---|---|---|
| `Contains` | Yes | Property value contains the given string, or array includes a matching item. |
| `Is` | Yes | Property value exactly equals the given string. |
| `Exists` | No | Property is present and has a non-empty value. |
| `Is true` | No | Property value is `true` (boolean or string). |
| `Is false` | No | Property value is `false` (boolean or string). |

Filters apply to any frontmatter property, including custom fields not used by the plugin.

### Alphabet Filter

Select any letter in the alphabet bar to filter contacts whose last name starts with that letter. Select the same letter again to clear the filter.

### Collapsible Details

When **Show contact details** is enabled, the panel also follows the **Show details as collapsible lists** plugin setting. Expanding a list does not open the contact note. See [Collapsible Details](#collapsible-details).

### Detail Labels

When **Show contact details** is enabled, the panel also follows the **Show detail labels** plugin setting and uses any custom labels. See [Detail Labels](#detail-labels), and [Frontmatter Properties Customization](#frontmatter-properties-customization) to change the label text.

## Contacts View in a Base

There are two commands for adding a contacts view to a base:

| Command | What it does |
|---|---|
| **Create new base with contacts view** | Creates a new `.base` file pre-configured with the `isContact` formula along with a filter using the formula to filter the contacts view to your configured contact folder or tag, sorts by last name, pre-selects properties of `firstName`, `lastName`, `middleName`, and `displayName` for searching, and seeds the default settings for the Display toggles. The file is placed in the folder set by **New base folder path** (see [Settings Reference](#settings-reference)) and is opened automatically. |
| **Add contacts view to base** | Available only when the active file is a `.base` file. Appends a new contacts view to the existing base and adds the `isContact` formula if it is not already present. |

Both commands prompt for a view name (and a base file name in the case of **Create new base with contacts view**). If the chosen file name already exists in the target folder, a numeric suffix is appended and a notice is shown.

When **Add contacts view to base** is run on a base whose existing `isContact` formula does not match your current contact identification settings, the existing formula is left untouched and a notice is shown so you can update it by hand.

> [!IMPORTANT]
> Creating a Contacts view in a `.base` file without using the listed commands will result in a view without the pre-configured sorting, formulas, and filtering.

### `+ New` Button

The New button opens the same New contact dialog as the panel view, ensuring new files land in the correct folder with the correct frontmatter shape.

### Display Options

The contacts view exposes three toggles in the Bases options panel under **Display**:

| Option | Description |
|---|---|
| Condensed | Show only the photo and name on each card. Hides and disables **Show contact details** while enabled. |
| Show contact details | Expand each card to include emails, phone numbers, and socials. Hidden while **Condensed** is enabled. |
| Last name first | Overrides the resolved display name and displays names as `Last, First Middle`. Does not affect the contact card within a note. |

> [!IMPORTANT]
> Though the Contacts view looks simliar to the Obsidian Bases built-in Cards View, the Contacts View will not change what it displays in the card based off the Properties selected (or `order` set in the raw `.base` file). The card will only change its display based on the display options set.

### Collapsible Details

When **Show contact details** is enabled, base views also follow the **Show details as collapsible lists** plugin setting. Expanding a list does not open the contact note. An open base shows a change to this setting the next time it refreshes. See [Collapsible Details](#collapsible-details).

### Detail Labels

When **Show contact details** is enabled, base views also follow the **Show detail labels** plugin setting and use any custom labels. An open base shows a change to these settings the next time it refreshes. See [Detail Labels](#detail-labels), and [Frontmatter Properties Customization](#frontmatter-properties-customization) to change the label text.

### Default New Base Configuration

The **Create new base with contacts view** command writes a `.base` file with the following structure:

```yaml
formulas:
  isContact: "file.inFolder(\"...\")"
views:
  - type: contact-note-list
    name: Contacts
    filters:
      and:
        - formula.isContact
    order:
      - note.firstName
      - note.middleName
      - note.lastName
      - note.displayName
    sort:
      - property: note.lastName
        direction: ASC
    condensed: true
    lastNameFirst: true
    showDetails: false
```

If your settings identify contacts by tag instead of folder, the formula is written as `file.hasTag("...")` (using your configured tag).

Each piece serves a purpose:

| Section | What it does |
|---|---|
| `formulas.isContact` | Captures your **Contact File Identification** setting at the moment the base was created. `file.inFolder("…")` if you were in folder mode, `file.hasTag("…")` if you were in tag mode. The expression is written into the file as a literal string and **does not** track future changes to the settings. If you switch identification mode or rename your contacts folder/tag, edit the formula in the base by hand or run **Create new base with contacts view** again to generate a fresh file. |
| `views[].type: contact-note-list` | Tells Bases to render this view through Contact Note's renderer. Without this, Bases falls back to its built-in table or card view and the plugin's contact cards are not used. |
| `views[].name` | The label shown in the base's view tabs. |
| `views[].filters.and` | Applies `isContact` as a filter to this view. |
| `views[].order` | The properties shown in the Bases property picker. The plugin ignores this for rendering, but Bases uses it for search. |
| `views[].sort` | The default sort order for the view. |
| `views[].condensed` / `lastNameFirst` / `showDetails` | The starting values for the **Display** toggles described above. |

### Editing a Base Freely

A `.base` file is plain YAML, and the plugin treats whatever Bases passes it as authoritative. You're free to edit any of the sections above, add views, change sorts, add groupings, and so on.

A few things to know before you edit:

- **`type: contact-note-list` is required.** A view without this exact value renders through Bases' built-in views, not Contact Note's. The plugin's three Display toggles, the New button, and the contact card layout only exist on views with this type.
- **`formulas.isContact` is a snapshot, not a live link.** It's written into the file once when the base is created (or when **Add contacts view to base** is run on a base that doesn't already have it) and is never touched again by the plugin. You can edit it freely to broaden or narrow the filter, but if you later change the **Identify contacts by folder** setting (or rename the folder/tag) the formula will *not* update on its own. You'll need to edit it by hand or recreate the base.
- **Removing `formulas.isContact` or the view's `filters.and` removes the contact-note guarantee.** If the filter no longer pins the view to your contacts folder or tag, non-contact notes can leak into the view, and the cards will render with whatever frontmatter happens to be present (often empty placeholders).
- **`sort` can be replaced freely.** Sort by company, by `displayName`, by any frontmatter property. Bases applies the sort before handing entries to the view.
- **Removing `order` (properties) is harmless visually but changes how Bases searches.** The plugin renders cards regardless of the `order` list, but Bases' built-in search bar only matches against properties that are listed there. Keep `note.firstName`, `note.middleName`, `note.lastName`, and `note.displayName` in `order` to keep search working the same way it does in the panel view.
- **You can have multiple views in one base.** Add another entry under `views:` (for example a Bases table view) to switch between contact cards and a tabular layout in the same file. Each view stores its own sort, group, properties, and filter. Adding a contacts view by hand (rather than via **Add contacts view to base**) will not apply the default `sort`, `order`, or per-view `filters`.
- **Search and the contact card body don't always agree.** Bases' search bar matches against the properties in `order`, not the rendered card. To add more properties to search off of, select them in the properties dropdown or add them to the `order` list.

### Creating a base without the plugin

You can also create a `.base` file the normal Obsidian way (right-click or long-press on mobile in the file tree → **New base**, or use the built-in command). When you do, none of the plugin's defaults are present. The new base ships with Bases' generic table view, no filter, no sort, and no display toggles. Specifically you will be missing:

- The `isContact` formula and the per-view filter that limits entries to your configured contact folder or tag. Every note in the vault is shown until you add one.
- The default sort by last name (entries are listed in Bases' default order, usually file name).
- The `order` list that wires Bases' search to first/middle/last/display name fields.
- The `condensed: true` / `lastNameFirst: true` / `showDetails: false` defaults for the contact card view.
- The plugin's contact card view itself. Until you change `type:` to `contact-note-list`, the file renders with Bases' generic table or card view.

The simplest way to add a contacts view to an existing base is to run **Add contacts view to base** while the base is the active file. It appends a fully configured contacts view and adds the `isContact` formula if it's missing.

## Settings Reference

### Contact File Identification

| Setting | Description | Default |
|---|---|---|
| Identify contacts by folder | When enabled, notes inside the specified folder are treated as contacts. When disabled, notes with the specified tag are used instead. | Enabled |
| Contacts folder path | Path to the contacts folder, relative to the vault root. The match is recursive: every note in this folder and in any of its subfolders is treated as a contact. Cannot be set to the vault root. | `Contacts` |
| Contact tag | Tag used to identify contact notes (without the `#`). Only shown when folder mode is disabled. | `contact` |

### Contacts View in a Panel

| Setting | Description | Default |
|---|---|---|
| View name | Name shown at the top of the panel view. | `Contacts` |

> Display options (`Condensed`, `Show contact details`, `Last name first`) and the view filter editor are managed through the view's `⋮` menu. See [View Options Menu](#view-options-menu).

### Contacts View in a Base

| Setting | Description | Default |
|---|---|---|
| New base folder path | Folder where new contacts bases are created, relative to the vault root. Leave empty to place them in the vault root. | *(empty)* |

> The base file name and the in-base view name are entered in the dialog opened by **Create new base with contacts view** or **Add contacts view to base**, not in settings.

### Contact Card

| Setting | Description | Default |
|---|---|---|
| Show last modified date | Show the date the contact note was last modified in the top-left corner of the contact card. Applies only to the card rendered inside a contact note, not the panel or base views. | Enabled |
| Show details as collapsible lists | Show socials, emails, and phone numbers as separate lists that start collapsed. Applies anywhere contact details are shown, including the panel and base views. | Disabled |
| Show detail labels | Show a label above socials, emails, and phone numbers. Labels are always shown when details are collapsible lists. Applies anywhere contact details are shown, including the panel and base views. | Enabled |

### Frontmatter Properties Customization

This section lets you turn built-in frontmatter properties on or off, override the property names the plugin reads from and writes to, and change the labels and icons it displays for properties that show them.

| Column | What it does |
|---|---|
| Enabled | Whether the plugin uses the property. Turn it off to hide the property on contact cards and leave it out of new contact notes. |
| Property | The plugin's built-in name for the property. This is fixed and is what the plugin uses internally. |
| Override name | The frontmatter key the plugin will read from and write to instead of the built-in name. Leave blank to use the built-in name. |
| Label | The text shown above socials, emails, or phone numbers on the contact card. Only these three properties have a label. Leave blank to use the default label. |
| Icon | The [Lucide icon](https://lucide.dev/icons/) name shown beside the property's value(s) on the contact card. Leave blank to use the default icon. |

#### Caveats

- **Existing notes are not rewritten.** Renaming `emails` to `email` does not touch any contact note already in your vault. Notes still using the old name will stop being read until you either rename them by hand or change the override back.
- **Existing `.base` files are not rewritten either.** A base created before you changed an override still references the old property name in its `order` (properties) and `sort`. New bases created via **Create new base with contacts view** or **Add contacts view to base** pick up the current override.
- **Icons are restricted to Lucide names.** Obsidian ships with the [Lucide](https://lucide.dev/icons/) icon set built in, so any name listed there can be used. Names not in that set will render nothing.
- **Turning a property off does not change existing notes.** Its values stay in the frontmatter and show again when you turn it back on.
- **First, middle, and last name cannot be turned off.** They identify the contact and name the file.
- **`displayName` is still searchable when off.** The card shows the first, middle, and last name instead, but you can still find the contact by its `displayName`.
- **Filters still work on properties that are off.** View filters and base filters read the note's frontmatter directly.

## Contributing

Contributions of all kinds are welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for current focus and planned features.

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE) for details.
