# Audit sequence preservation in GFA traversals

Audits FASTA sequences against named GFA paths and walks without
claiming to validate graph topology.

For each traversal, panpathAudit reports whether the sequence spelled by
a GFA `P` path or coordinate-aware `W` walk is identical to its source
FASTA record. Every traversal gets SHA-256 and BLAKE3 digests of the
source and graph sequences, and divergent traversals also get the
coordinates of the first difference. Optionally, the package also
computes base-level comparison statistics. Links, overlaps beyond blunt
joins, and connectivity are not checked.

## Details

The main entry point is
[`auditGFA()`](https://gkanogiannis.github.io/panpathAudit/reference/auditGFA.md),
which takes one or more FASTA files (plain or gzip-compressed), one GFA
file, and an optional mapping between FASTA files and path or walk
names. It returns a
[`PanPathAuditResult`](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md)
object, whose contents are read with these accessors:

- [`auditOutcomes()`](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md):
  one row per traversal, as a `DataFrame`.

- [`auditSummary()`](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md):
  counts and percentages per outcome status.

- [`auditStatistics()`](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md):
  base-level statistics when `statistics = "comprehensive"`.

- [`auditProvenance()`](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md):
  inputs, settings, and versions used.

- [`auditTelemetry()`](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md):
  memory limit, peak tracked memory, and thread count.

The native engine is a C++ port of the Rust command-line tool
`panpath-audit` (<https://github.com/gkanogiannis/panpath-audit>). See
`system.file("PROVENANCE.md", package = "panpathAudit")` for the port,
bundled third-party code, and example data.

The vignette gives a worked introduction:
[`vignette("panpathAudit", package = "panpathAudit")`](https://gkanogiannis.github.io/panpathAudit/articles/panpathAudit.md).

## Author

Anestis Gkanogiannis <anestis@gkanogiannis.com>

Maintainer: Anestis Gkanogiannis <anestis@gkanogiannis.com>

## References

Gkanogiannis, A. (2026). Panpath-Audit: Sequence-Level Verification of
Embedded Pangenome Paths Against Source Assemblies. *Preprints*.
[doi:10.20944/preprints202608.1872.v1](https://doi.org/10.20944/preprints202608.1872.v1)

## See also

[`auditGFA`](https://gkanogiannis.github.io/panpathAudit/reference/auditGFA.md)
to run an audit;
[`PanPathAuditResult`](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md)
for the result class and its accessors.

Package website and issue tracker:
<https://github.com/gkanogiannis/panpathAudit>

## Examples

``` r
fasta <- system.file("extdata", "example.fa", package = "panpathAudit")
gfa <- system.file("extdata", "example.gfa", package = "panpathAudit")
result <- auditGFA(fasta, gfa)
result
#> PanPathAuditResult
#>   identical: 1  divergent: 0 
#>   missing path: 0  missing source: 0 
#>   topology validated: no
summary(result)
#> List of length 4
#> names(4): counts percentages total statistics
```
