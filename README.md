# Taiwan Food Calorie Database (台灣食物熱量資料庫)

A community-maintained, machine-readable nutritional database focused on foods commonly consumed in Taiwan — including items absent from Western databases like USDA FoodData Central.

## Why This Exists

Major nutritional databases (USDA, EFSA, UK Biobank) have poor coverage of:
- Hand-shaken beverages (手搖飲) — Taiwan's ~25,000 drink shops
- Taiwanese-style bento boxes (便當)
- Night market foods (夜市小吃)
- Convenience store prepared foods (7-11, FamilyMart, Hi-Life)

This database fills that gap using values from Taiwan's official food composition tables and published nutritional analyses.

## Primary Source

All base values are derived from:
> **衛生福利部食品藥物管理署 — 台灣食品營養成分資料庫（TFND）**  
> https://consumer.fda.gov.tw/Food/TFND.aspx  
> Updated continuously; current data as of 2024.

Category-specific sources are noted in each JSON file's `_meta.source` field.

## Data Structure

```
data/
  categories/
    hand-shaken-beverages.json   # 手搖飲
    bento-items.json             # 便當菜色
    night-market.json            # 夜市食物
    convenience-store.json       # 超商食品
    staple-foods.json            # 主食（飯、麵、地瓜...）
    common-vegetables.json       # 常見蔬菜
    common-proteins.json         # 常見蛋白質來源
  schema.json                    # JSON Schema for all food entries
```

## Entry Format

```json
{
  "id": "bubble-tea-standard",
  "name_zh": "珍珠奶茶（全糖）",
  "name_en": "Bubble milk tea (full sugar)",
  "serving_size_ml": 500,
  "per_serving": {
    "calories_kcal": 400,
    "carbohydrates_g": 72,
    "sugar_g": 60,
    "fat_g": 8,
    "protein_g": 4,
    "sodium_mg": 80
  },
  "per_100ml": {
    "calories_kcal": 80
  },
  "notes": "Values are estimates based on standard recipe (full sugar). Actual values vary by shop.",
  "source": "HPA 手搖飲含糖量調查 2023",
  "tags": ["drink", "high-sugar", "hand-shaken"]
}
```

## Coverage

| Category | Items | Status |
|----------|-------|--------|
| 手搖飲 (Hand-shaken beverages) | 28 | ✅ |
| 便當菜色 (Bento items) | 32 | ✅ |
| 夜市食物 (Night market) | 24 | ✅ |
| 超商食品 (Convenience store) | 20 | ✅ |
| 主食 (Staple foods) | 15 | ✅ |
| 常見蔬菜 (Vegetables) | 20 | 🔄 In progress |
| 常見蛋白質 (Proteins) | 15 | 🔄 In progress |

## Contributing

We welcome contributions, especially for:
- Regional specialties (regional bento styles, local snacks)
- Updated convenience store nutritional labels
- Corrections to existing entries with source citations

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting.

## License

[CC0 1.0 Universal](LICENSE) — Public Domain Dedication.  
Underlying values derived from Taiwan FDA public nutritional data.

## Related

- [Taiwan Health Standards](https://github.com/twjojo/taiwan-health-standards) — official health reference values (BMI, DRIs, waist circumference)
- [metabolab.tw](https://metabolab.tw) — interactive calorie and diet tools using this dataset
