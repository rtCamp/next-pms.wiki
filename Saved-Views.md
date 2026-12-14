# Saved Views

## Introduction

Saved Views let you save and switch between named filter and layout setups on the [Projects](Projects) page, so you don't have to re-apply the same filters every time you open it. Each person has their own set (see [Roles & permissions](#roles--permissions)). You reach them from the view switcher in the Projects breadcrumb: select the current view's name (next to the **Projects** crumb, with the down chevron) to open the dropdown.

A saved view remembers the filters and sort you currently have applied, its view type (List or Kanban), and the List view's column layout: which columns are shown, their order, and which are pinned. Each view is private to you by default — only you see it — or you can make it public to share it with everyone on the site.

## What you can do

Public and private views work differently. A private view is stored against your account and shows only to you. A public view is shared and appears in everyone's Projects view switcher. Anyone can apply a public view, but only its owner (or an Administrator) can edit or delete it (see [Roles & permissions](#roles--permissions)).

### View switcher

The view switcher is the dropdown you use to change which view the Projects page shows. Select the current view's name next to the **Projects** crumb to open it, then select any view to apply its filters, sort, type and column layout to the Projects list.

| Control | Description |
| --- | --- |
| **List view** / **Kanban view** | The built-in views. They are always available and sit at the top of the dropdown, above your own **Saved Views**. They cannot be edited or deleted. |
| **Saved Views** | Your own saved views, listed below the built-in views. Select one to switch to it. Public views shared by others also appear in your view switcher. |
| **Create View** | At the bottom of the dropdown. Opens the [Create View dialog](#create-view-dialog) to save your current filters, sort and column layout as a new view; the new view is applied immediately. |

### Projects toolbar buttons

These buttons in the [Projects](Projects) toolbar save or discard changes you make to a view. They appear once your filters, sort or columns differ from the view you are on.

| Control | Description |
| --- | --- |
| **Create view** | Appears on the built-in **List view** or **Kanban view** whenever the current filters, sort or columns differ from the built-in view's. The built-in views have no filters, so it already shows when the page loads: a **Currency** is always applied, and opening Projects from the sidebar also applies the **Open** status filter. Opens the Create View dialog to save the current setup as a new view. |
| **Save changes** | Shown on a saved view when its filters, sort or columns differ from what was saved. Opens the Edit View dialog; select **Update** to save the current filters, sort and column layout into the view. |
| **Cancel** | Shown with **Save changes**. Puts the filters, sort and columns back as saved. |

### More (⋯) menu

The ⋯ (more) menu manages a single saved view. Each saved view has one: the ⋯ button at the right end of the view's row in the view switcher dropdown, always shown (not only on hover). Select it to open these options in a menu beside the dropdown.

| Control | Description |
| --- | --- |
| **Duplicate** | Creates a private copy of the view, named after it with " (Copy)" added — for example "At-risk projects (Copy)". |
| **Edit** | Opens the **Edit View** dialog to rename the view, change its icon, or toggle **Make this view public**; select **Update** to save. Editing from here also folds in whatever filters and sort you currently have applied, but not column changes; use **Save changes** in the toolbar to save those — it opens the same **Edit View** dialog. |
| **Make Public** / **Make Private** | Toggles whether the view is shared with everyone or kept to yourself. |
| **Delete** | Shown in red. Removes the view after a confirmation prompt; this cannot be undone. |

The ⋯ menu appears only on saved views — the built-in List and Kanban views cannot be edited or deleted. On a public view that someone else owns, the menu offers only **Duplicate**; **Edit**, **Make Public** / **Make Private** and **Delete** appear only for the view's owner or an Administrator. **Make Public** and the **Make this view public** toggle also need the **Projects Manager**, **PMS Leadership** or **System Manager** role.

### Create View dialog

The Create View dialog names your current setup and saves it as a new view. Select **Create View** at the bottom of the view switcher, or **Create view** in the Projects toolbar, to open it.

What a view stores is the filters and sort you had applied, its type (List or Kanban) and the column layout, along with the name and icon you give it. You arrange the columns with **Columns** on the Projects List view before saving (see [Projects](Projects#columns)); the dialogs themselves only ask for the name, icon and sharing choice.

![Create View dialog with the name field, emoji icon button, make-public toggle, and the Create and Cancel buttons highlighted](public/saved-views/saved-views-create.png)

1. **Name** — the view's name (required), for example **At-risk projects**.
2. **Icon** — an emoji icon for the view, chosen from the icon button.
3. **Make this view public** — shown only to **Projects Manager**, **PMS Leadership** and **System Manager**; off keeps the view private to you; on shares it in everyone's Projects view switcher.
4. **Create** — saves the view and applies it immediately; it then appears under **Saved Views**.
5. **Cancel** — closes the dialog without saving.

## How to use

### Create a saved view

1. Open [Projects](Projects) and apply the filters and sort you want to keep. For example, as Marcus Reed (Projects Manager), narrow the four Lumina projects to RAG **Amber** and **Red** to watch the at-risk work.
2. Optionally, in List view, arrange the columns with **Columns** — for example, pin **Project name** and add **Client POC**.
3. Select the current view name in the breadcrumb (next to **Projects**) to open the view switcher.
4. Select **Create View**. You can also select **Create view** in the toolbar, which appears on a built-in view whenever your setup differs from it (already the case when the page loads).
5. In the dialog, enter a **Name**, for example **At-risk projects**.
6. Select an icon.
7. Leave **Make this view public** off to keep the view private, or turn it on to share it with the team.
8. Select **Create**.

The view is saved and applied, and now appears under **Saved Views** in the dropdown.

### Switch to another view

1. Select the current view name in the breadcrumb to open the view switcher.
2. Select the view you want. For example, jump between **At-risk projects** and the built-in **Kanban view**.

You can switch views at any time.

### Update a saved view's filters, sort or columns

1. Apply the saved view.
2. Change its filters, sort or columns.
3. Select **Save changes** in the toolbar.
4. Select **Update** in the Edit View dialog.

To go back to the saved version instead, select **Cancel** in the toolbar.

### Manage a saved view

1. Open the view switcher and select the ⋯ at the right end of the saved view's row.
2. Select **Edit** (rename, re-icon, or change sharing), **Duplicate**, **Make Public** / **Make Private**, or **Delete**.
3. If you selected **Edit**, make your changes in the **Edit View** dialog and select **Update**.

### Share a view with the whole team

1. Open the private view's ⋯ menu.
2. Select **Make Public**. For example, publish **At-risk projects** so everyone who can open Projects sees the same shortlist. Making a view public needs the Projects Manager, PMS Leadership or System Manager role.

## Behaviour & states

- **Save changes** and **Cancel** appear only on a saved view whose filters, sort or columns differ from what was saved; on the built-in List and Kanban views, **Create view** appears instead whenever the filters, sort or columns differ from the built-in view's, which is already the case when the page loads because a **Currency** is always applied.
- Switching views applies that view's saved column layout; the built-in List view always uses the default columns.
- **Edit** on the ⋯ menu saves your current filters and sort into the view but keeps its saved column layout; only **Save changes** saves column changes into an existing view.

## Roles & permissions

Saved views are per-user: everyone sees their own private views plus every public view.

- Anyone who can open [Projects](Projects) (Projects User, Projects Manager, PMS Leadership or System Manager) can create a view and duplicate any view. Making a view public needs the Projects Manager, PMS Leadership or System Manager role.
- Only a view's owner (or an Administrator) can modify or delete a public view: the ⋯ menu's **Edit**, **Make Public** / **Make Private** and **Delete** are shown only to them. Making a view public also needs the **Projects Manager**, **PMS Leadership** or **System Manager** role.
- **Save changes** in the toolbar is shown on any saved view you have changed, including someone else's public view, but saving another person's public view is refused with an error and the view is not changed.

See [Who can see what](Roles-and-Access#who-can-see-what) for the full breakdown.
