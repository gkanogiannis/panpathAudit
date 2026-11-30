# Audit result class

Stores traversal outcomes, summary counts, optional comprehensive
statistics, provenance, and memory telemetry.

## Usage

``` r
auditOutcomes(x)
auditSummary(x)
auditStatistics(x)
auditProvenance(x)
auditTelemetry(x)
```

## Arguments

- x:

  A `PanPathAuditResult`.

## Value

`auditOutcomes()` returns a `DataFrame`. Other accessors return
`SimpleList` objects.
[`as.data.frame()`](https://rdrr.io/r/base/as.data.frame.html) returns
the outcomes as a base data frame.

## Outcome columns

- `identifier`:

  Mapped path or walk identifier.

- `source_index`:

  One-based FASTA index.

- `status`:

  `IDENTICAL`, `DIVERGENT`, `MISSING_PATH`, or `MISSING_SOURCE`.

- `record_type`:

  `P` or `W`.

- `source_start_0based`, `source_end_0based_exclusive`:

  Walk source range.

- `source_length`, `graph_length`, `addressed_source_bases`:

  Sequence and addressed-range sizes.

- `divergence_kind`:

  `BASE`, `END`, or `RANGE_LENGTH`.

- `source_position_1based`, `graph_position_1based`:

  First divergent base position.

- `segment`, `orientation`:

  Segment and traversal strand at the divergence.

- `traversal_position_1based`, `segment_position_1based`:

  Divergence coordinates within the traversal and segment.

- `range_length`, `walk_length`:

  Expected and reconstructed sizes for a walk range mismatch.

- `source_sha256`, `addressed_source_sha256`, `graph_sha256`:

  SHA-256 digests.

- `source_blake3`, `addressed_source_blake3`, `graph_blake3`:

  BLAKE3 digests.

- `source_ambiguous_bases`, `graph_ambiguous_bases`,
  `ambiguous_columns`:

  IUPAC ambiguity counts.

- `length_delta`:

  Graph length minus addressed source length.

- `matched`, `substituted`, `source_only`, `graph_only`:

  Aligned base counts.

- `not_embedded`, `missing_path_bases`, `missing_source_bases`:

  Unrepresented base counts.

- `unaligned_divergent_source`, `unaligned_divergent_graph`:

  Divergent bases not aligned because of a resource limit.

- `edit_distance`:

  Edit distance when alignment completed.

- `alignment_status`:

  `not_applicable`, `not_required`, `complete`, `limit_exceeded`, or
  `memory_limit_exceeded`.

Columns that do not apply contain `NA`.

## Accessor structures

`auditSummary()` contains `counts`, `percentages`, and `total`.
`auditStatistics()` is empty in basic mode; otherwise it contains
`global`, `by_source`, and `by_record_type` aggregates. Each aggregate
reports sequence and base totals, ambiguity counts, edit and alignment
totals, base-category counts, and status counts.

`auditProvenance()` records package and reference versions, normalized
input paths, mapping and resource options, compression, GFA version and
record counts, overlap interpretation, and the false
`topology_validated` flag.

`auditTelemetry()` contains `limit_bytes`, `peak_tracked_bytes`,
`oversized_contigs`, and `threads`.

## Examples

``` r
fasta <- system.file("extdata", "example.fa", package = "panpathAudit")
gfa <- system.file("extdata", "example.gfa", package = "panpathAudit")
result <- auditGFA(fasta, gfa)
summary(result)
#> List of length 4
#> names(4): counts percentages total statistics
```
