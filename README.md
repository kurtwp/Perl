# Perl Scripts

Perl scripts from my years working in VoIP and telecom. Most of them read a CSV file of dial codes, phone numbers or call records and write out a new, reformatted file. They're older work, kept here as examples of everyday text processing in Perl.

## What's here

**Rates and dial codes** (build or reshape carrier rate decks)

| Script | What it does |
|---|---|
| `add-digits-front.pl`, `add-zero.pl` | Add a prefix to every number in a file and write the result to a new file. |
| `rate_add_011.pl`, `regions_add_011.pl` | Add the international `011` prefix to dial codes and write a comma-separated file. |
| `rate_remove.pl`, `rate_sep.pl` | Split or clean up a rate file (`usa.csv`) into dial code and rate columns. |
| `regions.pl`, `regions_sep.pl` | Split a region file (`usa.csv`) into region and locale columns. |
| `create_rates.pl`, `create_rates2.pl` | Build a test rate deck with random rates from a list of 6-digit numbers (`datafiles/6-digit-dn.csv`). |
| `rand_DN_ANI_Comb.pl` | Make random combinations of dialed numbers and caller IDs for test calls. |

**Call records and reports**

| Script | What it does |
|---|---|
| `get-cps.pl`, `get-cps-sub.pl` | Work out calls per second (CPS) from NexTone call detail records. |
| `count_acc_dip.pl`, `lnpdip.pl` | Count number-portability (LNP) lookups per account and report their timing. |

**General examples**

| Script | What it does |
|---|---|
| `dbconnect.pl` | Shows how to log into a database from Perl. |
| `list-files.pl` | Lists the files in a folder. |

## How to run one

1. You need Perl, which comes with Linux and macOS. On Windows, install Strawberry Perl.
2. Put the input file the script expects (for example `usa.csv`) in the same folder. The file name is near the top of each script.
3. Run it: `perl add-zero.pl`

The scripts write new output files and leave your input file alone.
