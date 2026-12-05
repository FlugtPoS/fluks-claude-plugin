# Fluks plugin for Claude

Fluks is a back office for restaurants and bars: point of sale, menu and recipes, stock, supplier invoices and reports.
This plugin adds two skills that help Claude understand an owner's words and check setup data for mistakes. It contains
no connector and no code: the data comes from **FluksPOS**, the Fluks connector in the Claude directory, which you add
separately.

## What you need

- The FluksPOS connector (see Install).
- A Fluks account whose organization has the connector switched on. It is off by default; ask Fluks support to switch it
  on ([support@fluks.md](mailto:support@fluks.md)).
- On Claude Team and Enterprise plans, an owner of your Claude organization may need to allow the connector first.

The first time Claude uses the connector, a Fluks page opens: sign in with your Fluks account, check what it may read
and press Allow. You can see and end every connection in Fluks, on the Integrations page (Claude card, Connected apps).

## Install

1. Add the connector. In Claude, open Settings → Connectors, find **FluksPOS** in the directory and connect it. In Claude
   Code you can instead run:

   ```
   claude mcp add --transport http fluks https://fluks.md/api/mcp
   ```

2. Add the plugin in Claude Code:

   ```
   /plugin marketplace add FlugtPoS/fluks-claude-plugin
   /plugin install fluks-pos@fluks-pos
   ```

The skills use the connector's tools; without the connector they have no data to work with.

## Skills

| skill | what it does |
| --- | --- |
| `check-setup` | Checks recipes, goods, packages, supplier invoices, costs and stock counts for errors with the connector's `find_problems` checks (including unit slips, duplicate ingredients and archived ingredients in recipes, price jumps and duplicate invoices), reads the area itself on a broad check, ranks findings by money at stake and says where to fix each one in Fluks. It quotes exact totals and never estimates. |
| `glossary` | Maps the words an owner uses in English, Romanian and Russian (tech card, carte tehnologică, техкарта, semi-finished product, package, write-off, stock count, supplier invoice, Z report, cost, food cost, margin, markup, VAT) to the Fluks term and the tool that answers it, and warns about traps such as cost versus price, with and without VAT, and package versus unit. |

The skills hold no organization data. Every figure comes from the FluksPOS connector.

## What the connector can read

The connector reads only your own organization, with your own Fluks role: if your role cannot open a page, Claude cannot
read it either. By default it only reads. The Owner of your organization chooses which areas AI apps may read, in Fluks
under Integrations → Claude → Permissions; some areas, such as receipts, reservations and staff hours, are off until the
Owner turns them on. Some data is never read, whatever the settings: phone numbers and emails, ID numbers, passwords and
PINs, card details and bank accounts, guest names, and free-text notes.

## Making changes (optional)

The same connector can also propose changes, such as sale prices, write-offs, supplier invoice drafts, recipe and
package fixes or menu changes, when the Owner turns on "Allow the AI to make changes" in Fluks (Integrations → Claude →
Permissions) and sets Change for the areas allowed. A connection gets its rights when you press Allow, so connect again
after changes are turned on. Every change is shown as a preview first, nothing changes until you confirm it in the chat,
and an applied change can be undone in Change history unless the record was changed or used since.

## Privacy and support

- Your questions and the Fluks data needed to answer them are sent to Claude under your own agreement with Anthropic.
- Privacy policy: https://fluks.md/en/privacy/
- Website: https://fluks.md
- Support: [support@fluks.md](mailto:support@fluks.md)

## License

MIT, see [LICENSE](../../LICENSE). The Fluks name and logo are trademarks of Fluks and are not covered by the license.
