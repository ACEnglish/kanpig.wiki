## Documentation in progress

A Project-Level VCF (pVCF) contains variants across multiple samples and genotypes for every variant from every sample. Below is a description of steps to create a pVCF.

### Step 1: SV Discovery
First we'll need to discover the structure of all SVs across the samples. Here we'll be using sniffles. However, any variant discovery tool that produces sequence-resolved, breakpoint exact SVs will suffice. This means SV callers that report symbolic alleles (e.g. `<DEL>`, `<DUP>`, BNDs) cannot be handled by kanpig.

```bash
describe sniffles command
```

### Step 2: Merging SVs
With all the SVs discovered, we now want to consolidate all the variants and collapse redundant variant representations. This will produce the alleles that compose the variant-graph which kanpig will genotype. 

First, SVs should be consolidated using bcftools.

```bash
bcftools merge
```

Next, redundant SVs should be identified and removed from the consolidated VCF in order to simplify the variant-graphs kanpig will genotype.

```bash
truvari collapse
```

### Step 3 (optional): Clean the VCF
Since kanpig will be replacing all of the genotypes we can remove the sample columns from the VCF. However, we'll keep the first sample column just to make sure the VCF stays compliant.

```
gunzip -c regen.2examples.vcf.gz| cut -f1-9 | bgzip > nosamp.vcf.gz
tabix nosamp.vcf.gz
```

Additionally, we can remove large/small variants that kanpig won't be analyzing
```bash
bcftools view ...
```

One final filter we can apply is removing regions of the reference with an abnormal number of variants. This will help kanpig's runtime and will help exclude variants in problematic regions early. 

```
truvari anno chunks
bedtools ...
```

This output bed file can be fed to kanpig.

#### Step 4: Running kanpig

```bash
kanpig --fpenality ... etc
```

#### Step 5: Creating the pVCF.
Since kanpig runs on a per-sample basis, you'll have one VCF for each sample. These SVs can be recombined to make the project level VCF. While recombining samples, we can also fill in some basic annotations and remove putative false positive variants which kanpig wasn't able to find support for in any sample.


```bash
bcftools merge \
    bcftools +fill-tags \
    bcftools view -i "AC != 0" -O z -o output.vcf.gz
```