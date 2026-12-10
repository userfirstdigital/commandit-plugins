---
name: build-a-quote
description: "Build or revise a CommandIT quote: sections, lines, distributor parts, tax and costs. A quote reaches its contact only through propose_quote_send, which the person sends from the quote."
---

# Build a quote

Use this to build a quote for a client, revise one, or add distributor parts and their costs. Edit only a Draft; a quote that was sent is revised as a new Draft version.

## How to work

1. Find a quote with `search_quotes`, or read one with `get_quote` by number or id. Start a new one with `create_quote` for a client.
2. Edit the Draft only. Change its header with `update_quote_header`, its sections with `add_quote_section`, `update_quote_section` and `delete_quote_section`, its lines with `add_quote_lines`, `update_quote_line` and `delete_quote_line`, and the order of everything with `arrange_quote`.
3. Price parts: `search_products` finds catalog products in one currency; `lookup_distributor_part` finds a manufacturer part number at the connected distributors; `add_distributor_line` adds an offer as a line.
4. Check tax with `list_tax_codes`, and refresh the distributor costs of lines that carry a part number with `refresh_quote_costs`.
5. For a quote already sent, start a Draft with `create_quote_version`, or return a Lost or Rejected quote to Draft with `reopen_quote`. Edit that Draft by its own id, not by the quote number.
6. A quote reaches the client only through `propose_quote_send`: it prepares the quote for the person to review, and the person sends it from the quote.

## Tools

- `search_quotes`: list quotes by tab: open, accepted, declined, lost or all; search matches the quote number; mine limits to the quotes you are salesperson on.
- `get_quote`: read a quote by its number or id: header, sections, lines, totals, versions and status.
- `create_quote`: start a Draft quote for a client; a Draft does not reach the client, and only `propose_quote_send` prepares one.
- `update_quote_header`: change a Draft's title, contact, salesperson, expiry, notes, currency or option group.
- `add_quote_section`: add a section to a Draft.
- `update_quote_section`: rename a section of a Draft, or move it.
- `delete_quote_section`: delete a section of a Draft; its lines are deleted with it or moved, as the call says.
- `arrange_quote`: set the order of every section and line of a Draft in one call, and the section each line sits in.
- `add_quote_lines`: add one to 100 catalog or free-text lines to a Draft.
- `update_quote_line`: change a line of a Draft: description, quantity, price, discount, tax, section or note.
- `delete_quote_line`: delete a line of a Draft.
- `add_distributor_line`: add a line to a Draft from a distributor offer for a manufacturer part number; the cost is the distributor's, and no product is saved to the catalog.
- `search_products`: search the catalog for products to add to a quote; currency is required.
- `lookup_distributor_part`: look up a manufacturer part number across the connected distributors; it counts against the 30-a-minute lookup quota.
- `refresh_quote_costs`: re-read the distributor costs of a Draft's lines that carry a distributor part number and write any new cost to its line, so it changes the Draft; a line with no offer is left unchanged. Don't use it to answer a price question without saying it changes the Draft.
- `list_tax_codes`: the tax codes of this workspace, for a quote line.
- `create_quote_version`: start a new Draft version of a quote that was sent, so it can be revised.
- `reopen_quote`: return a Lost or Rejected quote to Draft as a new version.
- `duplicate_quote`: copy a quote into a new Draft, for the same client or for another organization.
- `propose_quote_send`: prepare a quote to send to its contact for the person to review; nothing is emailed, and the person sends it from the quote.

## Don't

- Don't edit a quote that was sent; start a version with `create_quote_version` first.
- Don't expect `add_distributor_line` to save a product to the catalog; it never does.
- Don't say a quote has reached the client; `propose_quote_send` only prepares it for the person to send.
