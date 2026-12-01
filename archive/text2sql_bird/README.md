# Text-to-SQL pilot

The pilot tested GPT-4.1 and GPT-4o-mini on 19 BIRD financial questions, with three repeats per configuration. Each model ran with and without the metric dictionary and with zero or two repair attempts. The four `llm_runs_*.csv` files contain all 456 saved responses. The four `llm_summary_*.csv` files summarize strict grades. [Pilot results](RESULTS.md)

`test_suite.py` contains the case definitions. `metric_dictionary.yaml` contains the definitions supplied in the dictionary condition. The eight files in `database_description/` supply column descriptions. The separate `bird_financial_dev.json` holds the 106 official financial questions. [Data attribution](../../data/NOTICE.md)

## Reproduce the pilot summaries

From the repository root, create a working copy. The analysis script reads the saved responses and writes `results_adjudicated.csv`, `failure_catalog.csv` and `RESULTS.md` alongside them. It uses the Python standard library.

```sh
pilot_work=$(mktemp -d)
cp -R archive/text2sql_bird "$pilot_work/pilot"
python3 -B "$pilot_work/pilot/analyze_llm_results.py"
```

To rerun the case SQL in that same working copy, expand the bundled database and run the offline suite with a Python environment that has `sqlglot` installed.

```sh
gzip -dc data/financial.sqlite.gz > "$pilot_work/pilot/financial.sqlite"
python3 -B "$pilot_work/pilot/run_test_suite.py"
```

`run_llm_agent.py` is the pilot runner. Its mock provider exercises the pipeline locally. Live providers also require the corresponding Python SDK and credentials. Each new response belongs to a separate experiment. The validation commands in the [project README](../../README.md) use the saved pilot responses.

## File integrity

The manifest records the SHA-256 of the original pilot ZIP. Each file entry gives the size and digest of the repository copy, measured after decompression for the SQLite database. Entries for files that differ from the ZIP also record the original size and digest. The saved responses, numerical result CSVs, question data and metric dictionary retain their original bytes. [Checksums](../manifest.json)
