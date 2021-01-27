[[Home]] > **Introduction**

# Introduction

## Background

Structural biology is undergoing a revolutionary change with significant advances in
automation in crystallography (MX) and radical improvements in resolution achieved by electron
microscopy (EM). EM and integrative/hybrid methods (IHM) nowadays allow routine studies of large
macromolecular machines, previously inaccessible to structural biology. Yet, the number of atomic
resolution structures in the PDB [2] is orders of magnitude lower than the total number of protein
sequences in UniProtKB [3] and the rate of growth is also slower with the holdings of the PDB
doubling every 6-7 years, compared to every 18 months for sequence data. The structure data is
essential for the elucidation of protein function and the impacts of genetic variations, and to achieveits full potential, it must be placed in its proper biological context. Furthermore, structural insights
into effects of variants are also important in understanding altered drug responses, which has a
direct impact on healthcare budgets and personalised medicine [4].

Compensating for the sparsity of experimental structures, rapid advances in structure prediction,
particularly technologies exploiting residue co-variation, have significantly enhanced the quality of
predicted structures as shown by recent CASP analyses [5]. Not only can these more reliable models
be routinely used in experimental structure determination, e.g., through molecular replacement [6]
but they provide valuable insights for functional site determination and variant analyses [7]. There
are multiple model repositories and servers providing models on request. Since no method is without
errors, especially when modelling remote homologues, mechanisms are needed for comparing
models to find the most reliably modelled residues and highlight possible errors. The BBR funded
Genome3D resource [8] is already tackling this by integrating models for 14 model organisms from
5 UK model providers (PHYRE, GenTHREADER, Fugue, CATH-Gene3D, SUPERFAMILY).

## Objectives

1.) A major aim of the 3D-Gateway project is to combine access to experimental and predicted
structures to increase the coverage of structure data and structure-based functional annotations
available for UniProt sequences from key model organisms linked to human health and agriculture.
To increase the predicted structural data we will expand Genome3D and develop a mechanism
(3D-Beacons network) for providing access to models from other model providers (i.e., SWISSMODEL, Rosetta, ModBase) in order to significantly increase coverage and reliability when
assessing agreement across multiple models. 3D-Gateway will increase the amount of structural
the information available for UniProt sequences at least 10-fold based on Genome3D data and
considerably more taking into account projected model acquisition from the other external resources.


2.) As well as increasing the structural information
available for UniProt, the 3D-Gateway project will
integrate structure-based functional annotations
from the PDBe Knowledge base (PDBe-KB) with
the predicted models. These annotations will also be
used to build new UniRules [3] – consensus rules
used in the annotation of UniProt sequences,
including the assignment of functional residues. This
data on functional motifs on 3D structures/models
will enable a significant expansion of annotations
of automatically curated sequences in UniProt.

3.) Another goal is to make these structural data
and added value annotations available to non-expert users by building web-pages for displaying
the 3D structure models (both experimental and
predicted) and added value annotations for UniProt
sequences. We will ensure that the information is presented in a way that clearly demonstrates data
provenance. Web-based teaching materials and workshops will help biologists to exploit the new
data and understand their benefits and limitations.

## The scale of experimental structural data in the PDB and predicted functional annotations in the PDB Knowledge Base (PDBe-KB)

The scale of structural data has continued to expand, especially
driven by new technologies in electron microscopy and integrative hybrid methods. As of October
2018, there are >145,000 structures referencing over 45,000 unique UniProtKB accessions. In April
2018, a new community-driven resource – PDBe-Knowledge Base (PDBe-KB; pdbe-kb.org) – was
launched whose primary role is to enrich structures in the PDB with valuable functional annotations
contributed by a growing number of partner resources. PDBe-KB consolidates two BBR-funded
projects (SIFTS, 2015-2018 [9] and FunPDBe (2017-2020) and has already attracted multiple
participants from the UK, EU and overseas, becoming an international collaboration of more than 10data resources, together with providing 366,000 entries, which include computational predictions for
ligand binding sites, catalytic sites, protein-protein interfaces, post-translational modification (PTM)
sites and other types of sites as well as selected physicochemical parameters. Manual annotations
(i.e., literature-based) of functional sites and quaternary structure, assemblies are currently being
added, starting with PTM sites and ligand interactions, while predictions of the effects of residue
mutations will be the focus in 2019-2020. PDBe-KB is also one of the core activities for the proposed
ELIXIR 3D-BioInfo community in structural bioinformatics.

## The scale of predicted structural data in Genome3D
The BBR funded Genome3D resource [8]
integrates structural annotations and predicted 3D models, from 5 leading UK structure prediction
and structure annotation groups (Phyre (Sternberg), GenTHREADER (Jones), FUGUE (Blundell),
SUPERFAMILY (Gough), CATH-Gene3D (Orengo); see collaboration letters). The methods range
from simple homology-based approaches for relatively close homologues of experimentally
determined structures to approaches that exploit statistical potentials and co-variation protocols to
build models for remote homologues. Combining predictions leads to increased coverage of the
protein sequence space and identifying high-confidence consensus predictions. For example,
whilst <5% of human genes have experimental structures, Genome3D currently predicts 3D models
for 17,793 (88%) of human sequences in UniProt and for 15,994 of these genes there are two or
more models provided. More recently, ELIXIR funding has established a pipeline which imports
SWISS-MODEL homology models for human proteins in CATH FunFams (described below) to
further increase coverage and confidence in consensus predictions for human proteins in
Genome3D. Currently Genome3D comprises over a million structural annotations and 3D models
for 14 model organisms and representative sequences from 16,000 Pfam families.

## Scale of sequence data in UniProt
UniProt Knowledgebase (UniProtKB, uniprot.org) is a universal
resource for sequence and functional information on proteins [3]. One of the unique features of
UniProt is the manually curated sequences (~500,000; UniProtKB/Swiss-Prot) and the
computationally curated sequences (over 120,000,000; UniProtKB/TrEMBL) based on a rules-based
system UniRule [3]. Of the 120 million new protein sequence records in UniProtKB/TrEMBL, over 80
million were added in the last two years alone. This massive influx of data requires efficient
workflows to predict functional information using computational methods and to add a consistent and
accurate functional annotation for uncharacterized protein sequences. The UniRule system is
currently used to annotate millions of protein sequences, by abstracting functional information into
“annotation rules” which link specific annotations and the prerequisites for their application - such as
protein family membership or the presence of specific domains or functionally important sites. We
will incorporate the homology models from Genome3D to increase structure coverage in UniProtKB
and add “annotation rules” to UniRule system based on structure-based functional site annotation in
PDBe-KB, to greatly expand the specific site information currently available in UniRule

## References

1. Mir, S., et al. Nucleic Acids Res (2018) 46:D486-D492. 
2. wwwPDB Consortium. Nucleic Acids Res, (2018) DOI: 10.1093/nar/gky949 
3. UniProt Consortium. Nucleic Acids Res, (2018) DOI: 10.1093/nar/gky1049 
4. Hauser, A.S., et al. Cell, (2018) 172:41-54 e19. 
5. Moult, J., et al. Proteins, (2018) 86 Suppl 1:7-15. 
6. Keegan, R.M., et al. Acta Crystallogr D, (2015) 71:338-43. 
7. Porta-Pardo, E., et al., A. Nucl Acids Res, (2014) 43: D968-D973. 
8. Lewis, Orengo, et al. (2018) Nucleic. Acid. Res. 46:D1282. 
9. Velankar, S., et al. Nucleic Acids Res, (2013) 41:D483-9.
10. Sali, A, Blundell, T. J. Mol. Biol. (1993) 234: 779 – 815. 
11. Men-Yi, S., Sali, A. Protein Science (2006) 15: 2507-2524. 
12. Das S, Lee D, Sillitoe I, Dawson NL, Lees JG, Orengo C. Bioinformatics. (2015) pii: btv398. 
13. Yiang, Y….Orengo, C….Radivojac, P. Genome Biol. (2016) 17:184. 
14. Lam SD, Das S, Sillitoe I, Orengo C. Acta Crystallogr D Struct Biol. (2017) 73:628-640. 
15. Porter, C.T., Bartlett, G.J. and Thornton, J.M., Nucleic Acid Res (2004) 32 Suppl 1: D129-D133