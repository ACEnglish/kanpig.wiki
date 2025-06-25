Kanpig offers no internal genotype filters on things such as minimum depth. This means a single read supporting an SV can produce a present genotype. However, `bcftools` offers lots of functionality to implement custom filters. As a basic example, masking alternate alleles' genotypes that aren't supported by at least 3 reads and genotypes at sites without 5x coverage can be accomplished via

```bash
bcftools filter -e '(AD[*:1] > 0 & AD[*:1] < 3) | DP < 5' \
    -S . kanpig.vcf.gz \
    -O z -o kanpig.filtered.vcf.gz
```