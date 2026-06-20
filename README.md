# Help America Vote Verification (HAVV) Analysis

Related technical article:

[New Help America Vote Verification files from Social Security Administration in June 2026](https://watchdoglab.substack.com/p/new-help-america-vote-verification)
*SSA introduced new files in June after failing to update machine readable HAVV files for over a year*

## Old SSA HAVV Data

In June 2026 the Social Security Adminstration changed the release of HAVV data after not reliably publishing updates for nearly a year in a machine-readable format.

An [HAVV-analysis](https://github.com/EarlGlynn/HAVV-analysis) repository documented the older version of HAVV data.

In the past the weekly HAVV data was released as a new tab in an ever-growing "entire HAVV dataset," which was an Excel file.

The last weekly update SSA made to this this Excel file was the 2025-04-05 tab.  This "final" old-style `havv-weekly-usage.xlsx` file can still be [downloaded from the Wayback Machine](https://web.archive.org/web/20260427033723/https://www.ssa.gov/data/havv/havv-weekly-usage.xlsx)
from the [April 27, 2026 HAVV Transactions by State page](https://web.archive.org/web/20260427033723/https:/www.ssa.gov/data/havv/).

HTML versions of the weekly HAVV releases from Jan. 8, 2011 through Apr. 11, 2026 can be viewed on Wayback using the "Choose a Week" selection.

For example, [view the final week of HAVV data by state before the change from Apr. 11, 2026 here](https://web.archive.org/web/20260520222611/https://www.ssa.gov/data/havv/havv-weekly-2026-04-11.html).

This old data may be useful in exploring irregularities in the current HAVV data files.

![alt text](graphics/Final-Old-SSA-HAVV-Page.png "Final SSA HAVV Page Before 2026 Re-organization")

---

## New SSA HAVV Data Portal (June 2026)

![alt text](graphics/New-SSA-HAVV-page-2026.png "SSA Open Data Portal in 2026 for HAVV Transactions by State")

## Step 1. Convert HAVV archive data to "tidy" format

![alt text](graphics/HAVV-Archive-Data-to-Tidy-Format.png "Convert HAVV archive to tidy format")

## Step 2. Reconcile HAVV archive data with current update

![alt text](graphics/HAVV-Updates-Reconciles-with-Archive.png "Reconcile HAVV archive with current update")

## Step 3. Plot HAVV time series for state(s)

Let's use the State of Alabama for the example plots.

Plots for other states can be [viewed in this folder](https://github.com/EarlGlynn/Help-America-Vote-Verification/tree/main/HAVV-Plots-2026-06-13/State-2011-2026).

### 2011 - 2026 HAVV Data Series

![alt text](graphics/Alabama-2011-2026.png "HAVV Transactions / No Match / Deceased Match")

### 2023 - 2026 HAVV Data Series

![alt text](graphics/Alabama-2023-2026.png "HAVV Transactions / No Match / Deceased Match")

