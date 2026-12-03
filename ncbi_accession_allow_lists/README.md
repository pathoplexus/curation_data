# NCBI accessions allow lists

TSV files in this folder indicate, per Loculus accession, the NCBI accessions that entries are allowed to link to (see [this PR](https://github.com/loculus-project/loculus/pull/7929) for details).
Direct submissions linking any other NCBI accession are rejected by the preprocessing pipeline. 


## Columns

| column        | description                                                                 |
| ------------- | --------------------------------------------------------------------------- |
| `accession`   | Loculus accession **without version**, e.g. `PP_000QFTH` |
| `biosampleAccession` | The NCBI biosample accession that this Loculus accession is allowed to link to (may be empty) |
| `insdcRawReadsAccession`        | The NCBI raw reads accession(s) that this Loculus accession is allowed to link to. Multiple accessions can be provided as a comma-separated list (may be empty) |

The TSV file may contain other columns, but these will be ignored by the preprocessing pipeline.
Multiple rows per Loculus accession are supported: the preprocessing pipeline will collect the NCBI biosamples and raw reads accessions from all rows related to a Loculus accession.

## Generating the allow list

You can get an allow list by connecting to the database and running the following SQL:

```sql
SELECT DISTINCT
  se.accession,
  se.submitted_data->'metadata'->>'biosampleAccession'     AS "biosampleAccession",
  se.submitted_data->'metadata'->>'insdcRawReadsAccession' AS "insdcRawReadsAccession"
FROM public.sequence_entries se
WHERE se.group_id <> 1
  AND NOT se.is_revocation
  AND (
        upper(se.submitted_data->'metadata'->>'biosampleAccession') ~ '^\s*SAMN'
     OR upper(se.submitted_data->'metadata'->>'insdcRawReadsAccession') ~ '(^|,)\s*SRR'
  )
ORDER BY se.accession;
```
