# Conditional Formatting 1.2.2 (Beta)

> **BETA. Not for a production system yet.** Install it on a test copy of your database first, and make a backup before every install or update.
> The plugin comes **without any warranty**. Please read [Beta and warranty](#beta-and-warranty) and [What changes in your system](#what-changes-in-your-system).

Conditional formatting for the grid of every iDempiere window. The administrator makes the rules, every role sees the
same result. The grid of iDempiere is not replaced: Conditional Formatting only adds color, small marks and one line of numbers.

## What it does

A rule has three parts:

| Part | Choices |
|---|---|
| **Where** | one window (and tab), all windows that have the column, or a kind of column (amounts, quantities, dates, yes/no, users) |
| **When** | every record, is, is not, less, more, one of, contains, empty; compared with a value, today plus or minus days, another column or the user who is logged in; more conditions, one per line |
| **Look** | one or more of the looks below |

A rule can have several looks. Each group is a place in the cell and shows one look; the group Text can have several.

| Group | Look | Shows |
|---|---|---|
| Cell | Row or cell color | The classic one |
| Cell | Heat scale | Light to dark, one color |
| Cell | Red to green scale | Lowest red, highest green |
| Edge | Color stripe | A line at the left side |
| Edge | Outline | A colored frame around the cell |
| Label | Label | Filled, one color for each value |
| Label | Outline label | The same with only a frame |
| Label | Color dot | Only a dot in front of the text |
| Text | Bold | Thicker letters |
| Text | Colored text | Letters in the color of the rule |
| Text | Strike through | A line through the text |
| Text | Faded | Steps back, still readable |
| Sign in front | Person | Initials and a color for each user |
| Sign in front | Top list | The highest of the page, 1, 2, 3 |
| Sign in front | Traffic light | Green, amber or red |
| Sign in front | Arrow | Up, level or down |
| Sign in front | Flag | In the color of the rule |
| Sign in front | Warning | Triangle with a mark |
| Sign in front | Check mark | Done or in order |
| Words | Days left or late | Darker the longer it waits |
| Words | How long ago | 3 weeks ago |
| Words | Up or down | Percent against the record before |
| Words | Unusual amount | Far above the partner average |
| Words | Over or short | Difference with the target |
| Words | Share of page | Percent of the total of the page |
| Words | Against average | Percent above or below the page |
| Words | Rank | 2 of 20 |
| Words | Same value twice | Finds doubles on the page |
| Picture | Bar with target | Size of the amount, line for the goal |
| Picture | Plus and minus bar | Below zero left, above right |
| Picture | Progress ring | One column as part of another |
| Picture | Steps | Five blocks, filled by size |
| Picture | Stars | One to five, by size |
| Picture | Position | Between the lowest and the highest |
| Picture | Trend line | Last six amounts of the partner |
| Picture | Trend columns | The same as small columns |
| Nothing | Count only | Just the number above the grid |

- **Top list, Unusual amount and Same value twice** choose records themselves. The colors, letters and marks of the same
  rule then go to those records only: Top list with Row color gives the best three a colored row.
- **Target** is a number or a column: the goal of the bar, the whole of the progress ring. Traffic light and Arrow use it
  as reached, from 80 percent, less; Steps and Stars as parts of five. Without a target they compare the page.

With the setting GRIDTINT_COUNTS = Y any rule can show its number above the grid (**Late 5**, **Drafted 6**). A click makes the other records step back; it
does not filter and runs no query. The numbers count the page on the screen, not the whole table.

## Where is the difference with Field Style?

iDempiere already has **Field Style** (window CSS Style): display logic and CSS per field, set field by field. It stays
the right tool for one exact style on one field, also in the form view, and Conditional Formatting keeps such a style in place.
Conditional Formatting adds what CSS on one field cannot do: one rule for all windows, looks that need the other records of the page or
earlier records (bar, heat scale, top list, trend, unusual amount), the numbers above the grid and a form with a preview,
without writing CSS.

## Beta and warranty

This is a beta version. Functions, settings and the tables of the plugin can still change in later versions, and there can be mistakes that nobody has found yet.

The plugin is free software under the GNU General Public License, version 2. It is provided **"as is", without warranty of any kind**, to the extent permitted by law. There is no promise that it is free of errors, that it suits your purpose, or that it works with your version, your theme and your other plugins. The risk of using it is yours. The author is not liable for damage, such as lost data, downtime, wrong decisions or costs. The full text is in LICENSE, sections 11 and 12.

Before you install:

1. Make a backup of the database, and test that you can restore it.
2. Install on a test copy first and let real users try it.
3. Install on the production system at a quiet time, with a fresh backup.

## What changes in your system

| | What happens | Can it be undone? |
|---|---|---|
| **New table** | `GTT_Rule`, made by the 2Pack | The table stays after an uninstall. It does no harm |
| **New records in the dictionary** | Entity type GTINT: one table with its columns, lists, one window, one form, two menu entries (one switched off), messages and four settings. They are stored in core tables such as AD_Table, AD_Column, AD_Window and AD_Menu | They stay after an uninstall. Switch off the menu entry to hide it |
| **Example rules** | Nine rules are added once to every client without rules. **The grids of all users show colors right after the install** | Switch the rules off, or set GRIDTINT_ENABLED to N |
| **Grid on the screen** | Colors, marks and sometimes a wider column. Only the display, nothing is saved | Gone when the plugin is stopped |

**What it does not do:** it does not change the structure of a core table, a core window, tab or where clause, and it does not use or change Field Style. It never writes to business documents such as orders, invoices or payments, and it has no delete function.

**What can go wrong:**

- **Another version, theme or plugin** that also works on the grid can clash with it. Colors can be missing or a grid can look wrong. Set GRIDTINT_ENABLED to N or stop the bundle.
- **Slower grids** are possible with many rules, and with Trend line, Up or down and Unusual amount, which read earlier records. Set GRIDTINT_HISTORY to N.
- **The 2Pack can fail** halfway, for example when another plugin has records with the same names. Look at the window Pack In, and restore the backup when the dictionary is not complete.
- **A wrong rule gives a wrong picture.** The color is a help for the eye, not a control. Check the record itself before you decide.

**When something is wrong:** set GRIDTINT_ENABLED to N, or stop the bundle in the console and log in again. The grids are plain again and your documents are as they were.

## Update from GridTint 1.0.0

This is the same plugin under a new name. In the console, **stop and uninstall `idempiere.gridtint` first**, then install this
one. The rules stay: table, records and settings keep their names (`GTT_Rule`, `GRIDTINT_...`), and the 2Pack adds three
columns. While the old bundle is active, the new one waits and writes a warning in the log.

## Install

1. Install `idempiere.conditionalformatting_1.2.2.jar` from the OSGi or Felix console (or copy it to `plugins` and add it to
   `bundles.info`) and start it. The 2Pack adds the dictionary by itself.
2. Run **Role Access Update** as System, or give the form and the window to the administrator roles by hand.
3. Log out and in once. Open **Sales Order** and switch to the grid.
4. Open **Conditional Formatting** to change the rules.

Uninstall: stop and uninstall the bundle. The grids are plain again at the next refresh; the records stay in the database.

## Who can change rules

The table, window and form have the access level *System+Client*. A role for organizations only (user level Organization)
cannot open them. Do not give the form to other roles. Rules made in the System client work in every client.

## Settings (System Configurator)

| Name | Default | Meaning |
|---|---|---|
| GRIDTINT_ENABLED | Y | N leaves all grids as they are |
| GRIDTINT_COUNTS | N | Y shows the numbers above the grid, for rules that ask for it, and the look Count only |
| GRIDTINT_HISTORY | Y | N switches off Trend line, Up or down and Unusual amount, which read earlier records |
| GRIDTINT_SEED_DEFAULTS | Y | adds the example rules once to every client without rules; then the plugin sets it to N |

The words in the grid (`GTT_DaysLate`, `GTT_InDays`, ...) are records of the window **Message** and can be translated there.

## What it adds to the database

Entity type GTINT, table GTT_Rule, window Conditional Formatting Rule, form Conditional Formatting, one menu entry (the entry of the window is there, switched off), seventeen messages,
four settings, and nine example rules in every client. The records go into the dictionary of iDempiere; no existing record, table or window of iDempiere is changed.

**Database writes at run time:** GTT_Rule when an administrator saves a rule; GRIDTINT_SEED_DEFAULTS once. Nothing else.

**Database reads at run time:** the rules (cached), and for the three looks with history one query per page: at most 60
records per partner, only records the role may see, stopped after five seconds and then left out for five minutes.

## Good to know

- Columns must be in the tab. Columns that are encrypted are never read.
- The first rule wins for each place in a cell: rules for one window go first, then all windows, then kinds of columns.
- The row that is being edited shows the fields of iDempiere; its looks come back when the user leaves it.
- A column that is too narrow becomes wider once, except when the user has customized the grid; then the look adapts.
- Unusual amount and Trend line do not convert currencies.
- Info windows and reports are not formatted. Detail tabs are formatted, without the line of numbers.

## Status

Beta. The author has seen it work on one iDempiere server with the grid of Business Partner. The full test was made outside iDempiere: compiled against the iDempiere 11 and ZK 9.6 sources; the 2Pack
checked; the plugin run with the original grid classes of iDempiere 11 (GridView, GridTabRowRenderer, GridTableListModel)
on ZK 9.6.4 and PostgreSQL 16 with GardenWorld orders, with stand-ins for the rest of iDempiere; clicked through on a
desktop and a phone screen. Not checked: every window and theme, Oracle, clusters, versions other than iDempiere 11.

## Changes

- 1.2.2: looks also work on yes/no columns such as IsActive: labels, letters and words show Yes or No instead of the box, signs stand next to the box.
- 1.2.1: the numbers above the grid are off. Setting GRIDTINT_COUNTS = Y brings them back.
- 1.2.0: one menu entry, **Conditional Formatting**; the form is one short page: Look is a box with check marks and an example for
  each look, other questions appear only when a look needs them.
- 1.1.0: new name; several looks in one rule; 36 looks instead of 12, three more colors.
- 1.0.0: first version, called GridTint.

License: GPL 2, see LICENSE. Author: Rusli.
