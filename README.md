![](figures/banner.png)
# Homology-aware validation of amyloid hexapeptide prediction

Short peptide segments, not whole proteins, nucleate the amyloid fibrils found in
Alzheimer's disease, Parkinson's disease and type 2 diabetes. Around 1400
hexapeptides have been assayed experimentally for fibril formation, which makes
aggregation propensity one of the few problems in this area that can be posed as a
supervised classification task with unambiguous labels.

This repository asks three questions of that dataset. First, how much of the
reported performance of such classifiers survives when near-identical peptides are
prevented from straddling the train/test boundary. Second, whether encoding residue
properties per position outperforms plain amino acid composition. Third, whether a
model trained on isolated hexapeptides locates the aggregation-prone regions (APRs)
of full-length disease proteins.

## Data

| file | contents |
|---|---|
| `hex1421.fasta` | 1421 hexapeptides, 512 amyloid-forming |
| `hex31.fasta` | 31 hexapeptides, 25 amyloid-forming |

Both come from the benchmark collection of ref. 1, which merges WALTZ-DB 2.0
(ref. 2) and CPAD (ref. 3); labels derive from transmission electron microscopy,
Thioflavin-T binding and FTIR. The script retrieves them on first run from
`web.iitm.ac.in/bioinfo2/fileShare/fileShare/static/seqs/`. The primary WALTZ-DB
server (`waltzdb.switchlab.org`) is frequently unreachable.

All 31 peptides of Hex31 are present in Hex1421, so it is a carve-out of the
training data rather than an independent collection, and is treated as such below.

## Methods

**Grouping.** Much of Hex1421 derives from mutational scans around parent peptides,
so a random split trains and tests on peptides differing by one or two residues.
Sequences are therefore clustered by Hamming distance and whole clusters assigned to
a single fold. Complete linkage is used in preference to single linkage, which
chains: if A–B and B–C both fall within the threshold, A and C are merged however
dissimilar they are, and at threshold 3 the entire dataset collapses into one
cluster (Figure 1). Every result is reported under both random and clustered
cross-validation, repeated over ten fold assignments.

**Controls.** Two baselines isolate what the positional encoding contributes. Amino
acid composition discards position entirely. A scrambled control permutes residues
within each peptide while retaining its label, preserving composition and destroying
register.

**Importance.** Permutation importance is used rather than Gini impurity, which
favours features with many distinct values and assigns zero to the five-valued
charge scale. Values are averaged over the five clustered folds; a single fold does
not rank positions reliably.

**Held-out evaluation.** Hex31 is scored under three training regimes: with exact
matches removed, with all peptides within Hamming 2 removed, and with a random
subset matched in size to the second. The third regime controls for the loss of
training data that cluster-disjoint training necessarily incurs.

**Scan significance.** Adjacent sliding windows overlap by five residues and APR
annotations are contiguous blocks, so permuting window labels destroys the
correlation structure and yields optimistic p-values. The annotation is instead
rotated around the sequence, which preserves it. The test is exact over n rotations
and therefore cannot return a value below 1/n: on a 37-residue peptide the smallest
attainable p is 0.027. Individual p-values are reported alongside their Fisher
combination.

**APR boundaries** follow the ordered β-strands resolved in fibril structures rather
than the single canonical hexapeptide. For amyloid-β this is material: the central
hydrophobic cluster at 16–21 is the textbook segment, but residues 30–42 form the
second strand in every published polymorph, and annotating only the former scores a
correct prediction as an error.

## Results

**Grouping.** Hex1421 contains 1421 peptides, 512 of them amyloid-forming. All 31
peptides of Hex31 are present in it, leaving 1390 peptides after exact matches are
removed and 1176 after all neighbours within Hamming 2 are removed.

The two linkage criteria behave very differently. At Hamming 2 single linkage
returns 489 clusters of which the largest holds 489 peptides, 51% of the data
falling in the two largest; at Hamming 3 it returns 28 clusters, the largest holding
1358 of 1421. Complete linkage at the same thresholds gives 754 and 455 clusters
with a largest cluster of 103, and never places more than 15% of the data in two
clusters (Figure 1). Complete linkage at threshold 2 is used throughout.

**Cross-validation.** Mean ± SD of AUC over ten fold assignments (Figure 2):

| features | random CV | clustered CV |
|---|---|---|
| physicochemical, logistic regression | 0.846 ± 0.001 | 0.828 ± 0.004 |
| physicochemical, random forest | 0.879 ± 0.003 | 0.840 ± 0.004 |
| composition only, random forest | 0.883 ± 0.002 | 0.858 ± 0.004 |
| scrambled control, random forest | 0.839 ± 0.007 | 0.828 ± 0.006 |

Paired by fold assignment, the leakage gap orders with the richness of the
representation: 0.012 ± 0.007 for the scrambled control, 0.018 ± 0.004 for logistic
regression, 0.025 ± 0.005 for composition, and 0.039 ± 0.005 for the physicochemical
forest.

Under random cross-validation the forest outperforms logistic regression by 0.033
AUC on identical features; under clustered cross-validation the margin falls to
0.012. Composition alone, with 20 features, exceeds the 41 positional features by
0.018 AUC, 0.015 average precision and 0.046 MCC under clustered CV, while the two
are indistinguishable under random CV.

**Importance.** Averaged over the five clustered folds, β-sheet propensity dominates
(0.041 AUC when shuffled), followed by hydrophobicity (0.021), polarity (0.014) and
volume (0.007); aromatic count (0.0005) and charge (−0.0001) contribute nothing
measurable. No individual position is resolved: every positional bar in Figure 3 has
a standard deviation across folds spanning zero.

Positional residue enrichment reproduces the established determinants of amyloid
formation without being given them. Proline is strongly depleted at p1, p3, p4 and
p6; β-branched and aromatic residues are enriched through the central positions;
charged residues are depleted throughout. Three of 120 residue/position cells fall
below ten observations and are not plotted.

**Held-out test.** The 31 held-out peptides scored under three training regimes
(Figure 4):

| training set | n | AUC | 95% CI |
|---|---|---|---|
| exact-disjoint | 1390 | 0.900 | 0.773 – 1.000 |
| cluster-disjoint | 1176 | 0.613 | 0.346 – 0.857 |
| size-matched control | 1176 | 0.897 | 0.788 – 0.982 |

The control retains the neighbours while matching the cluster-disjoint training set
in size, and recovers essentially the full performance of the larger set. Removing
214 peptides costs 0.003 AUC; removing the homologues costs 0.287.

These intervals overlap, and that is neither evidence for the result nor against it.
All three rows are scored on the same 31 peptides, so they move together, and two
marginal intervals do not test their difference. The paired comparison does:
resampling the peptides once and scoring both models on that same resample gives
**+0.284 [+0.056, +0.552]** for the control over the cluster-disjoint model, with
the difference negative in 10 of 2000 resamples (P = 0.005). The sign is secure; the
magnitude is not pinned down closely, which is what 25 positives and 6 negatives
permit. Subset choice contributes little: the ten size-matched models have an AUC
spread of SD 0.028 against a gap of 0.287. The control row averages those ten models
per resample, so its interval carries less model-choice noise than the two
single-model rows.

**Protein scans.** Sliding-window scores separate annotated APR windows from the
remainder with AUC 0.736 for α-synuclein, 0.913 for amyloid-β 42 and 0.831 for IAPP
(Figure 5). No individual rotation test reaches significance (p = 0.052, 0.054 and
0.063), in part because the test is exact over n rotations and cannot return a value
below 0.027 for amyloid-β or 0.031 for IAPP. Combined across the three proteins,
χ² = 17.3 on 6 degrees of freedom, p = 0.008.

## Discussion

Three findings follow from the data.

The first is that how the data is partitioned matters more than which model is
fitted. The spread between the four feature sets under clustered cross-validation is
0.030 AUC; the spread introduced in a single feature set by switching from clustered
to random partitioning is 0.039. Benchmarks that report random-split performance on
this dataset are therefore measuring partly the density of mutational scans within
it. The held-out experiment puts the same effect at 0.29 AUC, an order of magnitude
larger than any difference between the models compared here. The size-matched
control establishes that this is homology rather than sample size, and the paired
bootstrap puts the difference at +0.284 [+0.056, +0.552].

The second is that the per-position encoding does not pay for itself. Reading across
the three random-forest rows separates two contributions: register is worth 0.012
AUC (scrambled 0.828 to positional 0.840), while retaining full residue identity is
worth 0.030 (scrambled 0.828 to composition 0.858). Projecting twenty amino acids
onto five scales discards more than the positional encoding recovers. The forest can
learn an arbitrary effect for a residue from a raw count, but through the scales it
only ever sees that residue as a fixed combination of five numbers. Register
evidently carries some signal at six residues, but this is not an efficient way to
capture it.

The third concerns charge, and is a caution about importance measures rather than a
result. Charge scores at or below zero under both Gini and permutation importance,
yet the enrichment map shows charged residues clearly depleted among amyloid
peptides. The discrepancy is collinearity: aspartate, glutamate, lysine and arginine
are also the most polar residues, so shuffling the charge scale costs nothing while
polarity remains. Permutation importance attributes shared signal to whichever
correlated feature is left intact, and the honest conclusion is that charge is not
separately identifiable here, not that it is irrelevant to aggregation.

That β-sheet propensity dominates is the expected answer for the right reason, since
the quantity being predicted is the capacity to form cross-β structure.

The protein scans support transfer from isolated hexapeptides to full-length
sequences, with the caveat that three short sequences cannot carry an individually
significant rotation test. The three point estimates are consistent in direction and
jointly significant, which is as much as this design can establish; extending the
scan to the residue-level annotations of AmyPro would settle it properly.

## Reproducing

```
pip install -r requirements.txt
jupyter notebook amyloid.ipynb
```

Or open `amyloid.ipynb` directly in Kaggle or Colab and run all cells. CPU only,
roughly six minutes, of which section 4 accounts for most; it prints timings as it
runs. Outputs `results_cv.csv`, `results_holdout.csv`, `results_scan.csv` and five
figures in `figures/`.

## Figures

**1. Why complete linkage.** Cluster-size distributions and the chaining effect.

![clustering](figures/1_clustering.png)

**2. Performance.** ROC, and AUC by feature set under both splitting schemes.

![performance](figures/2_performance.png)

**3. What drives the prediction.** Permutation importance by property and by
position, and per-position residue enrichment.

![importance](figures/3_importance.png)

**4. Held-out test.** Hex31 under the three training regimes.

![holdout](figures/4_holdout.png)

**5. Aggregation profiles.** Window scores along three disease proteins. The shaded
bands mark APRs in residue coordinates while the abscissa is the window start, so a
band extends five residues beyond the last window it contains.

![scans](figures/5_scans.png)

## Limitations

Labels are binary outcomes of assays conducted at a single concentration and pH,
while aggregation is strongly condition-dependent, so the attainable ceiling lies
below 1.0. Hexapeptides are shorter than most physiological APRs, and neither
flanking sequence nor the gatekeeper residues that suppress aggregation in vivo are
modelled. The held-out set contains 31 peptides with no independent provenance and its AUC
rests on 150 pairwise comparisons; the interval on the cluster-disjoint estimate
(0.346-0.857) is correspondingly wide and its upper end approaches the control. The
dispersion reported for cross-validated metrics reflects variation across fold
assignments on a single dataset and is not an estimate of sampling error. The protein
scans cover three well-characterised cases and constitute a sanity check rather than
a benchmark; a proper evaluation would use the residue-level annotations in AmyPro
(ref. 4). No comparison is made against established predictors such as TANGO, WALTZ
or AGGRESCAN.

## References

1. Prabakaran R, Rawat P, Kumar S, Gromiha MM. Evaluation of in silico tools for the
   prediction of protein and peptide aggregation on diverse datasets.
   *Brief Bioinform* 22:bbab240 (2021).
2. Louros N, Konstantoulea K, De Vleeschouwer M, Ramakers M, Schymkowitz J,
   Rousseau F. WALTZ-DB 2.0: an updated database containing structural information
   of experimentally determined amyloid-forming peptides.
   *Nucleic Acids Res* 48:D389–D393 (2020).
3. Thangakani AM, Nagarajan R, Kumar S, Sakthivel R, Velmurugan D, Gromiha MM.
   CPAD, Curated Protein Aggregation Database. *PLoS One* 11:e0152949 (2016).
4. Varadi M, De Baets G, Vranken WF, Tompa P, Pancsa R. AmyPro: a database of
   proteins with validated amyloidogenic regions.
   *Nucleic Acids Res* 46:D387–D392 (2018).
5. Kyte J, Doolittle RF. A simple method for displaying the hydropathic character of
   a protein. *J Mol Biol* 157:105–132 (1982).
6. Chou PY, Fasman GD. Prediction of protein conformation.
   *Biochemistry* 13:222–245 (1974).
7. Fisher RA. *Statistical Methods for Research Workers*, 4th ed. Oliver and Boyd
   (1932).
