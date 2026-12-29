# Dataset

This project uses the CompPhish V4 dataset for phishing website classification.

## Dataset Summary

- Records: 15,358
- Features: 70
- Legitimate records: 8,154
- Phishing records: 7,204
- Target: Phishing (1) or Legitimate (0)
- Collection period: September 2024 to August 2025
- Licence: CC BY 4.0
- Source: https://data.mendeley.com/datasets/fmbs4kp9wz/4

## Required Dataset Resources

Download the following resources from the official CompPhish V4 dataset:

- `All_Features_threshold90.xlsx` – model training and evaluation
- `Mapping_File.xlsx` – URL, serial number and label verification
- `Data_Dictionary.xlsx` – feature definitions and extraction rules
- `feature extractor.zip` – reference feature extraction code and resources
- `requirements.txt` – dependencies used by the original feature extractor
- `Readme.docx` – dataset and feature extraction documentation

The archived raw HTML collection is not required because the extracted HTML features are already available in `All_Features_threshold90.xlsx`.

The original feature and mapping files are excluded from this public repository because they contain raw URLs.

## Dataset Split

All group members use the same `split_reference.csv` file.

| Split | Records |
|---|---:|
| Training | 9,453 |
| Validation | 3,087 |
| Testing | 2,818 |
| Total | 15,358 |

These counts are before data cleaning.

The dataset is split by website to prevent site overlap.
The test set is reserved for final evaluation.
