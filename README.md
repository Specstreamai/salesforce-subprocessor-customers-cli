# Salesforce Subprocessor Customers CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `subprocessors` catalog, covering **779 verified records** in the full dataset.

* **Full downloadable CSV dataset (779 rows, $15 to $99 instant CSV export or $49/month Monthly Pro Pass for 5,000 rows/month):** [https://specstream.ai/data/subprocessors/vendor/salesforce](https://specstream.ai/data/subprocessors/vendor/salesforce)
* **Browse all subprocessors datasets:** [https://specstream.ai/data/subprocessors](https://specstream.ai/data/subprocessors)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "Salesforce Subprocessor Customers CLI" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Company` | Verified field from the live SpecStream subprocessors dataset |
| `Company domain` | Verified field from the live SpecStream subprocessors dataset |
| `Vendor` | Verified field from the live SpecStream subprocessors dataset |
| `Vendor as printed` | Verified field from the live SpecStream subprocessors dataset |
| `Service` | Verified field from the live SpecStream subprocessors dataset |
| `Processed in` | Verified field from the live SpecStream subprocessors dataset |
| `First seen` | Verified field from the live SpecStream subprocessors dataset |
| `Last seen` | Verified field from the live SpecStream subprocessors dataset |
| `Read at` | Verified field from the live SpecStream subprocessors dataset |
| `Status` | Verified field from the live SpecStream subprocessors dataset |
| `Changed on` | Verified field from the live SpecStream subprocessors dataset |
| `Pair` | Verified field from the live SpecStream subprocessors dataset |
| `Source` | Verified field from the live SpecStream subprocessors dataset |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
