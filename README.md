# srsjony

Software for Indian jewellery hallmarking and jewellery retail.

## Featured: Old Gold Calculator

A free old-gold purchase calculator and printable purchase voucher for jewellers
and hallmarking centres.

- gross weight, stones, net weight, touch, melt loss, fine gold, amount payable
- seller name, PAN, HUID, test method, voucher number, declaration, signatures
- ₹2 lakh PAN / no-cash compliance warning
- works offline, no signup

**Live:** https://srsjony.github.io/old-gold-calculator/

The fine-gold step uses the same cornet-weight formula as BIS hallmarking
software: `(weight − returnWeight) × (assay1 + 0.01 × assay2) × 0.01`.

Guides: [bill format](https://srsjony.github.io/old-gold-calculator/old-gold-purchase-bill-format.html) ·
[declaration form](https://srsjony.github.io/old-gold-calculator/old-gold-purchase-declaration-form.html) ·
[wastage](https://srsjony.github.io/old-gold-calculator/gold-wastage-calculator.html) ·
[RCM & GST](https://srsjony.github.io/old-gold-calculator/old-gold-purchase-rcm.html)

## Featured: blood-anything

Port one function to [Blood](https://github.com/anomalyco/blood), compare it against the
original, and gate the result.

- records the original's behavior, replays it against the Blood port
- mines `requires`/`ensures` clauses from the recording and installs the ones you accept
- checks held-out inputs, mutation testing, benchmarks, and a stdio MCP server
- 12 types: u8-u64, i8-i64, f32, f64, bool, str

**Repo:** https://github.com/srsjony/blood-anything

```sh
cargo install --path .
blood-anything selftest
```

## What else is here

Windows desktop software for hallmarking centres and jewellers — HUID billing,
hallmarking cards, XRF and fire assay, laser marking control, weight capture,
jewellery certification cards, barcode and label printing.
