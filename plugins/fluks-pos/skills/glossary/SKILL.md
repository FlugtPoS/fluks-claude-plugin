---
name: glossary
description: Maps a restaurant or bar owner's own words in English, Romanian and Russian to Fluks terms and to the connector tool and field that answers them. Covers tech card (carte tehnologică, fișă tehnică, техкарта, технологическая карта, калькуляционная карта) as the recipe of a menu item or of a semi-finished product (semifabricat, полуфабрикат); goods versus menu items; packages (ambalaj, bax, упаковка); write-off (casare, списание); stock count (inventariere, инвентаризация); supplier invoice (factură, накладная); supplier debt and payments; purchase orders; Z report; receipts; reservations; staff shifts; cost price versus price; food cost; margin versus markup (adaos, наценка); VAT (TVA, НДС); stock (stoc, остатки). Use it when a question uses such a word and its Fluks meaning or the right tool is not obvious. Not for sales or trend reviews.
---

# Owner words → Fluks terms

The tools named here belong to FluksPOS, the Fluks connector in the Claude directory. If they are not available,
say that the owner needs to add the FluksPOS connector in Claude first.

`get_context` returns a `glossary` field that defines each report column and period name in data; use it for the exact
meaning of a column. This page adds the words owners use in English, Romanian and Russian, the tool that
answers each, and the traps.

Answer in the owner's language. Tool columns and labels are English; translate them. Keep names of goods, menu items
and suppliers exactly as typed in Fluks. The first time a term appears, put the owner's word next to the Fluks word, for
example "fișa tehnică (rețeta în Fluks)" or "техкарта (рецепт в Fluks)".

Some areas are off by default and only the Owner turns them on (purchase orders, supplier payments, prices and
promotions, Z reports, receipts, open tables, reservations, staff shifts, invoice scans). If `get_context` shows an area
as `off_by_owner`, the data exists in Fluks: say that the Owner turns it on in Integrations → Claude (or ChatGPT) →
Permissions.

## Things and documents

| owner says | Fluks term (RO / RU) | read with | traps |
| --- | --- | --- | --- |
| recipe, tech card, tech sheet; carte tehnologică, fișă tehnică, fișă tehnologică, rețetă; техкарта, технологическая карта, калькуляционная карта, рецепт | Recipe (Rețetă / Рецепт): the goods and intermediate goods one menu item or intermediate good uses | `get_recipes` (up to 20 menu items: ingredient, quantity, unit, cost per unit, line cost); `list_menu_items` (cost per item, filter `usesIngredient`); `find_problems` areas `recipes`, `setup` | The connector returns ingredient lines and costs only, not yield, gross and net weight or preparation steps; say so instead of inventing them. An intermediate good's own recipe shows as a line (`intermediateGood`) in the menu items that use it. |
| goods, ingredients, raw materials; marfă, ingrediente, materie primă; товар, сырьё, ингредиенты | Good (Marfă / Товар): what you buy and keep in stock, with one unit and a cost per unit | `list_goods` (group, unit, cost per unit, packages, suppliers with the last invoiced price); `get_stock_history` | "Produse" can mean goods bought or menu items sold; decide from the sentence. |
| menu items, dishes, drinks; preparate, feluri, produse din meniu, articole din catalog; блюда, позиции меню, позиция каталога | Catalog item (Articol din catalog / Позиция каталога): what the till sells, with a price and a stock source | `list_menu_items`; sales in `run_report` (`top_items`, `slowest_items`, `item_margins`) | Stock tracking is `recipe`, `linkedGood`, `notTracked` or `needsSetup`. |
| semi-finished product, prep, sauce or syrup made in house; semifabricat; полуфабрикат, заготовка | Intermediate good (Semifabricat / Полуфабрикат): made from goods, with its own recipe and cost, used in menu items | `get_recipes` (as a line); `get_stock_history` with `itemType: intermediateGood` and `itemId` | It is not sold and not bought. "Preparat" in Romanian can mean a menu item or an intermediate good; decide from context. |
| package, case, crate, box; ambalaj, bax, cutie; упаковка, ящик, короб | Package of a good: a named size in the good's unit | `list_goods` (packages); `find_problems` areas `setup`, `invoices` | Cost per unit is for ONE unit of the good, not a package: package price = cost per unit × size. A case of 6 entered as 1 bottle shows as `unit_mixup` with a factor of about 6. |
| write-off, waste, spoilage; casare, a casa, pierderi, expirat, stricat; списание, порча | Stock write-off (Casare / Списание): a document that removes stock from a storage for a reason | `run_report` `waste`; `get_stock_history` (`type: writeoff`) | Not "încasare" (takings). Not a till write-off (`till_writeoffs`: an item removed from an order, a void or one on the house). In Russian "списание" is also used for ingredients leaving stock when a dish is sold; that is a sale movement, not a write-off. |
| stock count, inventory, shortage, surplus; inventariere, lipsă, plus, diferență; инвентаризация, недостача, излишек, расхождение | Stock count (Inventariere / Инвентаризация): a physical count of one storage that posts the differences | `run_report` `count_losses`; `find_problems` area `counts` | A shortage is counted less than Fluks expected. A good not counted is not zero. `count_loss` findings list shortages only; surpluses are in `count_losses`. |
| supplier invoice, delivery note, purchase; factură, factura furnizorului; накладная, приходная накладная, приход | Invoice (Factură / Накладная): a purchase from a supplier; submitting it adds stock and updates costs | `run_report` `purchases_by_supplier`, `purchases_by_item`; `find_problems` areas `invoices`, `imports` | Not a sales invoice or a till receipt. A scan or e-Factura import not yet submitted is checked by `imports`. `get_invoice_scan` only shows one named invoice's original on request. |
| supplier debt, what I owe, overdue, supplier payment; datorie, restanță, plată furnizor; долг поставщику, просрочка, оплата поставщику | Supplier account: open balance, overdue part, payments | `get_supplier_accounts` (`kind` owed or payments) | Area Supplier payments, off by default. |
| purchase order, order to a supplier; comandă către furnizor; заказ поставщику | Purchase order: an intent; it moves no stock | `get_supplier_accounts` (`kind: purchase_orders`: ordered against invoiced per good) | Area Purchase orders, off by default. Fluks records no separate goods receipts. |
| supplier; furnizor; поставщик | Supplier (Furnizor / Поставщик) | `list_goods` (`supplier` filter); `run_report` `purchases_by_supplier` | Names are text typed in Fluks. |
| receipt, check, bill; bon, bon fiscal, notă; чек, счёт | Receipt (Bon / Чек): a completed sale | counts and totals in `run_report` `sales_overview`; one receipt or a filtered list in `get_receipts` | Area Individual receipts, off by default. "Notă" can be an open bill, not yet a sale: `get_receipts` `status: open` (area Open tables). The list is cut; quote the exact `match` count and total. |
| Z report, fiscal shift; raport Z, tură fiscală; Z-отчёт, фискальная смена | Fiscal shift: the register's fiscal day, from opening to the Z report | `get_z_reports` (takings per method, cash over or short, printed Z against Fluks) | Area Z reports, off by default. Report days are fiscal-shift days. |
| staff shift, hours worked; tură de lucru, ore lucrate; рабочая смена, часы | Staff shift: one person's working time | `get_staff_hours`; staff sales in `run_report` `sales_by_staff` | Area Staff shifts and hours, off by default. Shifts closed by the end of the fiscal day can overstate hours; the result labels them. |
| reservation, booking, no-show; rezervare; бронь, бронирование | Reservation | `list_reservations` (party size, tables, status, no-shows, covers per day) | Area Reservations, off by default. Guest names and phones are never read. |
| discount, promotion, price rule; reducere, promoție; скидка, акция | Discount (a positive amount); promotion; price rule | `run_report` `discounts_by_staff`; `get_prices_and_promotions` | Not a till write-off. |
| payment method: cash, card, split; numerar, card, mixtă; наличные, карта, смешанная | Payment method | `run_report` view `SalesSummaryPayments`; `get_receipts` (`paymentMethod`) | |
| storage, store room, cellar; depozit; склад | Storage (Depozit / Склад): a place with its own stock inside a venue | `get_stock_history` (`storageId`) | A storage is not the venue. The venue (local / заведение) is the store; most tools take one store. |
| stock, remains, how much is left; stoc, rămas; остатки | Balance: quantity in the good's own unit | `get_stock_history` (balance at start and end, movements) | One item at a time; no tool lists the stock of every good at once. |
| modifier, option, extra; modificator; модификатор | Modifier: an option on a menu item, with its own price and recipe | `find_problems` area `recipes` (`priced_modifier_without_ingredients`) | |

## Money and numbers

| owner says | Fluks term | read with | traps |
| --- | --- | --- | --- |
| cost, cost price, what it costs me; cost, preț de cost, cost de producție; себестоимость | Cost: per unit for a good; for a menu item the sum of its recipe lines, without VAT | `list_goods`; `list_menu_items`; `get_recipes` | Cost is what the venue pays; price is what the guest pays. |
| price, selling price; preț de vânzare; цена | Price: what the till charges | `list_menu_items` (price without VAT); `get_prices_and_promotions` (prices with VAT) | Say which basis you quote. |
| food cost; food cost, procent de cost; фудкост | Food cost: cost as a share of price | `list_menu_items` (cost ÷ price without VAT); `run_report` `cost_of_goods` (sales with VAT) | The bases differ; see the `get_context` glossary. |
| margin, profit; marjă, profit; маржа, прибыль | Margin: price less cost, in money or as a share of price | `list_menu_items`; `run_report` `item_margins`, `best_margin_items` | |
| markup; adaos, adaos comercial; наценка | Markup: price less cost as a share of cost | Not returned by any tool | Markup is not margin. Do not present a margin % as "adaos" or "наценка". Give price less cost and cost, and say the connector does not return markup. |
| VAT, with or without VAT; TVA, cu TVA, fără TVA; НДС, с НДС, без НДС | VAT (TVA / НДС) | `find_problems` area `invoices` (`vat_mismatch`) | |
| unit, kg, l, pcs; kg, l, buc; кг, л, шт | Unit of a good; costs and stock are per one unit | `list_goods` | Check units before comparing costs; ml entered as l is a common slip. |
| portion, cost per portion; porție; порция | Recipe quantities are for one portion sold | `get_recipes` | |

## Changes

The Fluks connector reads by default. When the Owner allows changes, the same connector also offers change tools for a
price change (modificare de preț / изменение цены), a write-off, an invoice draft or a recipe or package fix: Fluks
returns a preview and nothing changes until the person confirms it in the chat.
