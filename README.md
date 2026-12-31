# Household Inventory

A local-first inventory for ordinary household objects and supplies.

![Household Inventory in the browser](docs/preview.jpg)

## MVP contract

- Add named items with quantity, unit, physical location, low-stock threshold, barcode/QR value, and notes.
- Scan EAN/UPC/QR codes with the camera; an existing code opens the matching item and a new code prefills a new item.
- Adjust quantities without allowing negative stock.
- Surface low-stock items without engagement mechanics.
- Hand an inventory item to Borrowed & Lent, Home Maintenance, Household Documents or Event Workboard through the links below.
- Accept `inventory://open?itemId=…` callbacks from linked apps.
- Persist inventory on-device with AsyncStorage.
- No account, analytics, ads, cloud dependency, or proprietary remote inventory service.

## Boundary

This app owns household inventory state. Borrowing and maintenance records remain authoritative in their own apps. Handoffs carry only the minimum fields needed to start the receiving workflow.

## Links with other apps

Opened by other apps:

- `inventory://open?itemId=<id>` shows an item.

Opens in other apps:

- `borrowed://add?itemId=<id>&name=<name>` starts a record in Borrowed & Lent.
- `maintenance://add?itemId=<id>&name=<name>&location=<optional location>` starts a maintained item in Home Maintenance.
- `documents://add?source=inventory&sourceId=<id>&label=<name>` starts a document record in Household Documents.
- `eventworkboard://add?source=inventory&sourceId=<id>&label=<name>` offers the item to Event Workboard as something to bring.

Ids stay references: the app that an item comes from keeps owning it. In a browser the same links lead to the web versions, for example `inventory://` to `https://st-boniface.github.io/inventory/#`. What follows the `#` stays in the browser.

## Development

```sh
bun install
bun run start   # Expo development server
bun run verify  # tests, type check and web build
```

## License

[MIT](LICENSE)
