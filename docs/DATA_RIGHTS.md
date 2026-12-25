# Data sources and access

[Project overview](../README.md) | [Model design](METHODS.md) | [Local setup](REPRODUCIBILITY.md)

The notebooks are readable without downloading data. Reproducing the estimates requires **26 original files**. The [snapshot manifest](input-hashes.csv) lists their relative paths and SHA-256 digests. All paths below start at the repository root.

| Local directory | Files | Purpose |
| --- | ---: | --- |
| data/raw/freddie_mac/ | 8 | Loan contracts and monthly performance |
| data/raw/fed/ | 4 | Economic history, two supervisory paths and bank delinquency rates |
| data/raw/publishers/ | 14 | National, regional and household indicators |

## Mortgage histories

The [Freddie Mac Single-Family Loan-Level Dataset](https://www.freddiemac.com/research/datasets/sf-loanlevel-dataset) supplies annual sample archives for 2005, 2007, 2009, 2013, 2016, 2019, 2020 and 2022. Each contains 50,000 mortgages. The sample design gives each selected vintage equal representation at origination. National market shares will differ.

Access requires a Clarity account and the applicable agreement. [Freddie Mac's FAQ, questions 7 to 9](https://www.freddiemac.com/fmac-resources/research/pdf/faq.pdf) describes academic research and the conditions for sharing noncommercial results. The repository excludes source archives, identifiers, individual records and reconstructable extracts. The agreement governing access takes precedence.

## Economic history and stress scenarios

The Federal Reserve Board supplies the historical table and two hypothetical national projections. The delinquency table provides a separate benchmark for commercial banks.

| File | Official publication | Use |
| --- | --- | --- |
| Historic.csv | [2026 stress test scenarios, domestic historical table](https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm) | Quarterly economic history through 2025 Q4 |
| Supervisory_Baseline.csv | [Final domestic baseline](https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm) | Conditional projection |
| Supervisory_Severely_Adverse.csv | [Final domestic severely adverse path](https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm) | Conditional projection |
| delallsa.htm | [Seasonally adjusted delinquency rates at commercial banks](https://www.federalreserve.gov/releases/chargeoff/delallsa.htm) | Residential real estate column RERES, in percent |

The Board updates the HTML table regularly. Saving a browser-rendered copy can also change the bytes. The manifest refers to the original HTTP response. The [Board's reuse guidance](https://www.federalreserve.gov/disclaimer.htm) distinguishes its own material from third-party content. The scenario publication lists the underlying providers.

## Additional economic indicators

The source files come directly from the original publishers. Familiar series identifiers in the table help match concepts across catalogues. The notebooks do not request FRED downloads or train on FRED files. [Section II of the FRED terms](https://fred.stlouisfed.org/legal/) explains the restrictions relevant to this choice.

| Local file | Agency and retrieval | Series and transformation |
| --- | --- | --- |
| states.txt | [FHFA state indexes](https://www.fhfa.gov/hpi/download/quarterly_datasets/hpi_at_state.txt) | Quarterly all-transactions HPI by state. Calculate annual percentage growth. |
| us.txt | [FHFA national and census indexes](https://www.fhfa.gov/hpi/download/quarterly_datasets/hpi_at_us_and_census.txt) | USA all-transactions HPI, corresponding to USSTHPI |
| effr.csv | [New York Fed markets API](https://markets.newyorkfed.org/api/rates/unsecured/effr/search.csv?startDate=2000-01-01&endDate=2025-12-31) | Effective daily federal funds rate, EFFR. Average published days by quarter. This differs from monthly FEDFUNDS. |
| ip.txt | [Federal Reserve G.17](https://www.federalreserve.gov/releases/g17/ipdisk/ip_sa.txt) | B50001 seasonally adjusted total production, INDPRO. Annual log growth of quarterly averages. |
| nipaQ.txt | [BEA quarterly NIPA](https://apps.bea.gov/national/Release/TXT/NipaDataQ.txt) | A191RX real GDP (GDPC1), A067RX real disposable personal income, A072RC saving rate. Check against A071RC and A067RC. Quarterly frequencies can differ from monthly PSAVERT. |
| BLS-YYYY-K.json (9 files) | [Bureau of Labor Statistics API](https://www.bls.gov/developers/api_signature_v2.htm) | LNS14000000 national unemployment (UNRATE), CUSR0000SA0 all-items CPI (CPIAUCSL) and 52 regional LAUS unemployment series |

## Reconstructing the nine BLS requests

The [BLS multiple-series API](https://www.bls.gov/developers/api_signature_v2.htm) takes a JSON request at https://api.bls.gov/publicAPI/v2/timeseries/data/.

1. Start the series list with LNS14000000 and CUSR0000SA0.
2. Append one regional unemployment series for each location below, in the order shown. Each identifier joins LASST, the two-digit FIPS code and 0000000000003. California is LASST060000000000003.
3. Divide the 54 identifiers into groups of 18 starting at offsets 0, 18 and 36. Send each group as the seriesid array for 2001-2010, 2011-2020 and 2021-2025 using the startyear and endyear fields.
4. Store each original response as BLS-YYYY-K.json, where YYYY is the start year and K is the group offset. For example, BLS-2001-0.json contains the first group for 2001-2010.

~~~text
01AL  02AK  04AZ  05AR  06CA  08CO  09CT  10DE  11DC  12FL  13GA  15HI  16ID
17IL  18IN  19IA  20KS  21KY  22LA  23ME  24MD  25MA  26MI  27MN  28MS  29MO
30MT  31NE  32NV  33NH  34NJ  35NM  36NY  37NC  38ND  39OH  40OK  41OR  42PA
44RI  45SC  46SD  47TN  48TX  49UT  50VT  51VA  53WA  54WV  55WI  56WY  72PR
~~~

Response times in the JSON can change across requests. A different digest requires a comparison of the series, dates, observations and footnotes. The fingerprint alone cannot establish whether a revision changed the economics.

## Coverage and limitations

- Monthly unemployment and CPI require three readings per quarter. Incomplete quarters stay missing in the source panel. For prediction, the national series can supply missing regional unemployment, and training medians handle missing CPI growth.
- Guam and the US Virgin Islands lack local coverage in the regional panel. They retain the national predictors. The [regional experiment](../notebooks/02_default_models.ipynb) records missing observations before substitution.
- The [Labor Department's weekly claims archive](https://oui.doleta.gov/unemploy/csv/ar539.csv) returned HTTP 403 during collection. The study excludes initial claims. Unemployment rates and new claims measure different things.

## Distribution boundary

The executed notebooks share aggregate research results and static figures. The public alignment table in notebook 01 omits the historical mortgage rate and volatility columns. A local run uses both series and prints the complete table. Source files, loan-level records, fitted models and interactive reports stay local. Review the applicable terms before any further distribution. A successful file check confirms the snapshot only and grants no additional rights.
