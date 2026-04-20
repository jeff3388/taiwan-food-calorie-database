# Contributing to Taiwan Food Calorie Database

Thank you for helping improve this dataset. Accurate nutritional data helps developers, researchers, and health professionals build better tools for the Taiwanese public.

## Who Should Contribute

This project especially benefits from contributions by:
- **Registered dietitians (營養師)** — verify or add nutritional values
- **Food scientists** — improve methodology and data quality
- **App / web developers** — add items needed for specific use cases
- **Researchers** — add items from published food surveys

## How to Add a New Food Item

1. Fork the repository
2. Add your item to the appropriate file in `data/categories/`
3. Follow the JSON schema in `data/schema.json`
4. **Every entry must include a `source` field** citing the original data

## Data Quality Standards

### Required for every entry
- `id` — unique kebab-case identifier
- `name_zh` — Chinese name as commonly used in Taiwan
- `per_100g_or_100ml` with at least `calories_kcal`
- `source` — citation (TFND entry ID, brand label, published survey)

### Acceptable sources (in order of preference)
1. 台灣食品營養成分資料庫 (TFND) — cite by item name and year
2. Official brand nutritional labels — cite brand name and product
3. Published peer-reviewed food composition studies
4. Government survey reports (衛福部, 國健署, 癌症基金會)

### Not acceptable
- Estimates without citation
- Values copied from non-Taiwan databases without verification (e.g., USDA values for Taiwan-specific foods like 滷肉飯 or 珍珠奶茶 are not representative)

## Reporting Errors

If you find an incorrect value, please open an issue including:
- The item `id`
- The incorrect field
- The correct value
- Your source

## Code of Conduct

Be respectful. Disagreements about nutritional values should reference published sources, not personal opinion.
