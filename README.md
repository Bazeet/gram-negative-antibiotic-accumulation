# Gram-negative antibiotic accumulation: a protein sequence analysis

*Work in progress.*

## Background

Gram-negative bacteria have an outer membrane that Gram-positive bacteria lack, and it acts as a selective filter that reduces antibiotic entry. The outer half of this membrane is made of lipopolysaccharide (LPS), which has three parts: lipid A, the core oligosaccharide and the O-antigen. Lipid A gives the membrane a hydrophobic, tightly packed character, so most antibiotics must enter through water-filled protein channels called porins, such as OmpF and OmpC. Whether a drug gets in depends on its size, charge, polarity and shape. Once inside, antibiotics can be exported by the AcrAB-TolC efflux system. AcrB, in the inner membrane, binds antibiotics and transports them using the proton motive force, AcrA links AcrB to TolC, and TolC is the outer-membrane channel through which the drug leaves. Because it exports a wide range of antibiotics, this system reduces intracellular accumulation and contributes to multidrug resistance. The regulator MarA raises production of the efflux pump and also activates micF, a small RNA that reduces OmpF production, so it shifts the balance towards less drug entry and more drug exit. Understanding these barriers at the molecular level could guide the design of antibiotics that evade them or adjuvants that disable them. Accumulation alone is not enough, however: a drug must also reach and act on its target, either by killing the bacterium or by reducing its replication.

## Question

How conserved are the proteins that control antibiotic accumulation
across Gram-negative species, and what do their properties tell us
about their roles?

## Proteins studied

| Theme | Proteins |
|---|---|
| Entry | OmpF, OmpC |
| Exit | AcrA, AcrB, TolC |
| Regulation | MarA |
| LPS barrier | LpxC, LptD |

## Methods

*To be added as the analysis is done.*

## Results

*To be added.*

### Protein properties

### OmpF vs OmpC alignment

![OmpF vs OmpC identity, gaps scored as non-matches](ompf_ompc_identity.png)

![OmpF vs OmpC identity, aligned positions only](ompf_ompc_identity_no_gaps.png)

## Limitations

## files
- `porin_efflux_analysis.ipynb`: the Colab notebook with all code and outputs

## References
[Biopython, BLOSUM62 and your MarA paper]
