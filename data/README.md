# Data access

The study uses **Dunnhumby — The Complete Journey**, Mendeley Data version 1, deposited by Luiz Guilherme Nascimento (2026). [Dataset record](https://data.mendeley.com/datasets/7myy93ym6k/1) · [DOI 10.17632/7myy93ym6k.1](https://doi.org/10.17632/7myy93ym6k.1) · [Original provider](https://www.dunnhumby.com/source-files/).

Download the following five CSVs from the source and retain their original names:

- `transaction_data-YJ8RJS.csv`
- `product-bjVJpA.csv`
- `campaign_table-HhhgtL.csv`
- `campaign_desc-TMvOIP.csv`
- `coupon_redempt-htNUQq.csv`

Place them in `household_spending_data/` at the notebook working directory, or create a ZIP named `household_spending_data.zip` with these five files at the archive root and upload it when prompted in Colab. Do not put input files in the repository's `data/` documentation folder. The SHA-256 values in `input_sha256.json` identify the exact files used in the study; the notebook verifies these automatically. If a download has been renamed, restore its original filename, but do not bypass a hash mismatch.

The Mendeley record lists CC BY 4.0; the underlying data originates with dunnhumby. This repository does not redistribute the source records or assert independent redistribution rights. Obtain the data from the provider and comply with applicable terms. Regenerated household-level outputs should remain local.
