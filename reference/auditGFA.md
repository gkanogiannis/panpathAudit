# Audit FASTA sequences against GFA traversals

Compares source sequences with named GFA `P` paths and coordinate-aware
`W` walks. Graph topology is not validated.

## Usage

``` r
auditGFA(
  fasta,
  gfa,
  mapping = NULL,
  statistics = c("basic", "comprehensive"),
  threads = 1L,
  memoryMiB = 1024L,
  alignmentMaxCells = 10000000
)
```

## Arguments

- fasta:

  The source sequences, as one of:

  - a [`character()`](https://rdrr.io/r/base/character.html) vector of
    paths to one or more FASTA files, plain or gzip-compressed, with no
    `NA` or empty strings;

  - a
    [`Biostrings::DNAStringSet`](https://rdrr.io/pkg/Biostrings/man/XStringSet-class.html)
    of sequences already in memory, treated as one source; every
    sequence must be named;

  - a `list` (or
    [`Biostrings::DNAStringSetList`](https://rdrr.io/pkg/Biostrings/man/XStringSetList-class.html))
    in which each element is a single path or a `DNAStringSet`, one
    element per source.

  Records are matched to GFA traversals by name, after applying
  `mapping`. As in a FASTA header, a record's name is the first word of
  its name, so a sequence named `"chr1 assembled"` matches `chr1`. Each
  `DNAStringSet` is written to a temporary FASTA file in
  [`tempdir()`](https://rdrr.io/r/base/tempfile.html) for the duration
  of the call, so it needs that much free disk space; it is shown as
  `<DNAStringSet name>` (or its position) in provenance and diagnostics.
  Biostrings is only needed for `DNAStringSet` input.

- gfa:

  `character(1)`. Path to one GFA file, plain or gzip-compressed.

- mapping:

  `NULL` (default), or a `data.frame` or `DataFrame` with one row per
  source in `fasta` (one per path, `DNAStringSet`, or list element), in
  the same order. It says how each FASTA file's record names map to GFA
  path or walk names. Columns:

  `mode`

  :   Required. One of `"exact"` (use the record name as is), `"pansn"`
      (`sample#haplotype#name`), or `"prefix"` (`prefix` followed by the
      record name).

  `sample`

  :   Sample name. Required for `"pansn"` rows.

  `haplotype`

  :   Haplotype number, given as digits (e.g. `"1"` or `1`). Required
      for `"pansn"` rows.

  `prefix`

  :   Non-empty prefix string. Required for `"prefix"` rows.

  Columns that a row's mode does not use may be omitted or left as `""`
  or `NA`. With `NULL`, every file uses `"exact"`.

- statistics:

  `character(1)`. `"basic"` (default) reports outcomes and digests only.
  `"comprehensive"` also aligns every divergent pair and reports
  base-level statistics; see
  [`auditStatistics`](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md).

- threads:

  `numeric(1)`. Number of worker threads; a positive whole number.
  Default `1L`. Results do not depend on the thread count.

- memoryMiB:

  `numeric(1)`. Limit, in MiB, on the memory used by sequences held at
  the same time; a positive whole number. Default `1024L`. A single
  sequence larger than the limit is still audited, on its own, and is
  counted in `auditTelemetry(x)$oversized_contigs`.

- alignmentMaxCells:

  `numeric(1)`. Maximum number of alignment matrix cells per divergent
  pair when `statistics = "comprehensive"`; a positive whole number.
  Default `1e7`. If the limit is reached, that row gets
  `alignment_status = "limit_exceeded"` and the audit continues. Ignored
  when `statistics = "basic"`.

## Value

A
[PanPathAuditResult](https://gkanogiannis.github.io/panpathAudit/reference/PanPathAuditResult-class.md).

## Details

Gzip input is detected from file content. GFA `P` records must use blunt
overlaps (`*` or `0M`). `W` identifiers are formed as
`sample#haplotype#sequence`; their ranges are zero-based and half-open.

Use `mapping` when FASTA record names differ from the GFA path or walk
names, for example when walk names follow the PanSN convention
(`sample#haplotype#name`). See the `mapping` argument for the supported
modes and columns.

A running audit can be interrupted with Ctrl-C (or Esc in the R GUI).
Worker threads are stopped, and an R `interrupt` condition is signalled;
no partial result is returned.

Argument, input, and operational failures raise conditions with classes
`panpathAudit_argument_error`, `panpathAudit_input_error`, and
`panpathAudit_operational_error`. Each inherits from
`panpathAudit_error` and carries a `diagnostics` `DataFrame`. Diagnostic
positions are one-based.

## Examples

``` r
fasta <- system.file("extdata", "example.fa", package = "panpathAudit")
gfa <- system.file("extdata", "example.gfa", package = "panpathAudit")
result <- auditGFA(fasta, gfa)
auditOutcomes(result)
#> DataFrame with 1 row and 39 columns
#>    identifier source_index      status record_type source_start_0based
#>   <character>    <numeric> <character> <character>           <numeric>
#> 1      sample            1   IDENTICAL           P                  NA
#>   source_end_0based_exclusive source_length graph_length addressed_source_bases
#>                     <numeric>     <numeric>    <numeric>              <numeric>
#> 1                          NA             4            4                      4
#>   divergence_kind source_position_1based graph_position_1based     segment
#>       <character>              <numeric>             <numeric> <character>
#> 1              NA                     NA                    NA          NA
#>   orientation traversal_position_1based segment_position_1based range_length
#>   <character>                 <numeric>               <numeric>    <numeric>
#> 1          NA                        NA                      NA           NA
#>   walk_length          source_sha256 addressed_source_sha256
#>     <numeric>            <character>             <character>
#> 1          NA 1dff3e84fe7877e0673b..  1dff3e84fe7877e0673b..
#>             graph_sha256          source_blake3 addressed_source_blake3
#>              <character>            <character>             <character>
#> 1 1dff3e84fe7877e0673b.. 6ddb6a816aee59efb419..  6ddb6a816aee59efb419..
#>             graph_blake3 source_ambiguous_bases graph_ambiguous_bases
#>              <character>              <numeric>             <numeric>
#> 1 6ddb6a816aee59efb419..                     NA                     0
#>   ambiguous_columns length_delta   matched substituted source_only graph_only
#>           <numeric>    <numeric> <numeric>   <numeric>   <numeric>  <numeric>
#> 1                NA           NA        NA          NA          NA         NA
#>   not_embedded missing_path_bases missing_source_bases
#>      <numeric>          <numeric>            <numeric>
#> 1           NA                 NA                   NA
#>   unaligned_divergent_source unaligned_divergent_graph edit_distance
#>                    <numeric>                 <numeric>     <numeric>
#> 1                         NA                        NA            NA
#>   alignment_status
#>        <character>
#> 1               NA
```
