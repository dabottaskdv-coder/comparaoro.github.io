# Comparaoro

Compares physical gold prices from dealers, country by country.
Live at https://dabottaskdv-coder.github.io/comparaoro.github.io/

## Files

- `index.html` — the whole site (design and code). The same page serves every country.
- `countries.json` — the list of countries shown in the country menu.
- `prices/<code>.json` — the dealers and prices for one country (for example `prices/es.json` for Spain).

## Adding a country

1. Create `prices/<code>.json` (for example `prices/gb.json`), copying the structure of `prices/es.json`:
   - `updated`, `updatedLabel`: when the prices were checked.
   - `spotOz`: spot gold price for 1 troy ounce, in that country's currency.
   - `spotNote`: where the spot price comes from.
   - `dealers`: each dealer's id, name and website.
   - `products`: each product with `id`, `name`, `kind`, `fineOz` (fine gold content in troy ounces) and `offers` (dealer, item, price, note, url).
2. Add the country to `countries.json`:

```json
{"code": "gb", "name": "United Kingdom", "flag": "🇬🇧", "currency": "GBP", "locale": "en-GB",
 "taxNote": "VAT-free (investment gold)", "file": "prices/gb.json"}
```

`currency` is the 3-letter currency code and `locale` sets the number format (en-GB, en-US, de-DE…).
`taxNote` completes the sentence "Price per unit, …".

Visitors get their country from the link (`?country=gb`), their last choice, or their browser language, in that order; otherwise the first country in the list.
