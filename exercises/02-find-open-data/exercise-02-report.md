# Exercise 2 – Find Open Data

**Project:** Diagnostic Deserts in Italy

## Dataset information

- **Dataset:** Apparecchiature Sanitarie (Sanitary Equipment)
- **Publisher:** Italian Ministry of Health
- **Catalogue:** [dati.gov.it](https://www.dati.gov.it/)
- **Search query:** Apparecchiature sanitarie
- **Format:** CSV
- **Licence:** Italian Open Data Licence 2.0 (IODL 2.0)
- **Update frequency:** Daily

## Dataset inspection

The original CSV was downloaded and inspected using Python.

- Total records: 7,024
- Total columns: 15
- Separator: Semicolon (`;`)
- TAC (CT) records: 1,924
- RMN (MRI) records: 1,800

Important fields include regional codes, equipment types, CND classifications, equipment counts and healthcare facility information.

## Data dictionary and licence

The official Ministry of Health data dictionary was consulted to understand the CSV columns and equipment characteristics.

The IODL 2.0 licence permits reuse and modification with appropriate source attribution.

## Evidence collected

1. Catalogue search screenshot.
2. Dataset metadata screenshot.
3. IODL 2.0 licence document.
4. Official data dictionary.
5. Python equipment classification output.

## Conclusion

The dataset provides suitable information for investigating CT and MRI equipment distribution across Italian regions. Further quality assessment and cleaning will be performed in subsequent exercises.

**Discovery method:** Manual search through the Italian open-data catalogue; ckan-mcp-server was not used.	