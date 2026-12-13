# Necroptosis: The RIPK1–RIPK3–MLKL Regulated-Necrosis Pathway (Nobel Physiology or Medicine-track Candidate)

- **Date**: 2026-12-13 08:15 (Asia/Shanghai)
- **Field**: Physiology or Medicine (regulated necrosis, necroptosis, RIPK1/RIPK3
  kinases, MLKL pseudokinase, necrostatin-1, inflammatory and neurodegenerative
  disease)
- **Status**: Open — formal statement, NOT proved (open-problem placeholder, proof unfinished)
- **License**: Apache-2.0

> Honesty boundary: the "candidate" label here is a topic judgment based on public
> heat and influence. It is **not an award prediction and not original research**.
> The cloud has no Lean toolchain or Mathlib cache, so `lake build` is not
> guaranteed; `sorry` is not a completed proof. This repository is a cell-death
> research dossier and does not offer a single provable mathematical theorem; the
> Lean scaffold is kept for repository consistency only and is neither compiled
> nor verified in the cloud.

## 1. Background

For a long time cell necrosis was thought to be passive, unregulated death caused
by external injury, in contrast to gene-programmed, caspase-executed apoptosis
(awarded the 2002 Nobel Prize in Physiology or Medicine to Brenner, Horvitz and
Sulston). In 1988 Laster and colleagues observed that tumor necrosis factor alpha
(TNFalpha) could induce either apoptotic or necrotic morphology depending on the
cell type; in 2000 Holler et al. found that, when initiator caspase-8 is
inhibited, the receptor-interacting serine/threonine kinase RIP1 (now RIPK1)
governs Fas/TNF-induced necrosis, hinting that necrosis could also be regulated.

In 2005, Degterev et al. in Junying Yuan's group reported a small-molecule screen
in *Nature Chemical Biology* that identified necrostatin-1 (Nec-1), a highly
selective inhibitor of TNF-induced necrosis, and named this caspase-independent
yet regulated death **necroptosis**, overturning the dogma that necrosis is
passive and undruggable. In 2008 the same team identified RIPK1 kinase as the
specific cellular target of the necrostatins. In 2009 three groups (Cho, He,
Zhang) independently found the downstream kinase RIPK3 to be required; in 2012
Sun et al. identified mixed lineage kinase domain-like protein MLKL as the RIPK3
downstream executor. The RIPK1–RIPK3–MLKL axis was thereby established.

## 2. Core Topic (Cell-Death Dossier Frame, Not a Provable Theorem)

This dossier tracks: when caspase-8 is absent or inhibited and apoptosis cannot
start, how RIPK1 recruits and phosphorylates RIPK3 to assemble the amyloid
oligomeric necrosome, how RIPK3 phosphorylates MLKL, and how MLKL oligomerizes
and translocates to the plasma membrane to mediate rupture; as well as how the
non-canonical route (TLR3/4 via TRIF, viral nucleic acid via ZBP1) activates
RIPK3 independently of RIPK1. The topic belongs to regulated cell death and
does not offer a provable mathematical theorem.

## 3. Landmark Papers and Evidence (per official and public sources)

- **2005 Naming necroptosis and Nec-1**: Degterev A., Huang Z., Boyce M.,
  Li Y., Jagtap P., Mizushima N., Cuny G.D., Yuan C., ..., Yuan J.,
  *Nature Chemical Biology* 1(2):112-119 (DOI 10.1038/nchembio711), "Chemical
  inhibitor of nonapoptotic cell death with therapeutic potential for ischemic
  brain injury." Screening about 15,000 molecules in a TNFalpha plus pan-caspase
  inhibitor z-VAD and protein-synthesis-inhibitor system yielded Nec-1, validated
  the non-apoptotic, caspase-independent nature of the death, and pointed to
  therapeutic potential in ischemic brain injury.
- **2008 RIPK1 target**: Degterev A., Hitomi J., Germscheid M., ..., Yuan J.,
  *Nature Chemical Biology* 4(5):313-321 (DOI 10.1038/nchembio.83),
  "Identification of RIP1 kinase as a specific cellular target of necrostatins,"
  showing Nec-1 blocks necrosis by inhibiting RIPK1 kinase activity.
- **2009 RIPK3**: Cho, He and Zhang independently showed RIPK3 (RIP3), the
  downstream serine/threonine kinase, to be required for necroptosis.
- **2012 MLKL executor**: Sun L., ..., Wang X. (with the Yuan line), *Cell*
  (S0092-8674(11)01422-X), "Mixed Lineage Kinase Domain-like Protein Mediates
  Necrosis Signaling Downstream of RIP3 Kinase." Screening about 200,000
  compounds yielded necrosulfonamide (NSA), which covalently modifies human
  MLKL at cysteine 86, proving MLKL is the necrosis mediator downstream of RIP3.
- **Axis and execution**: when caspase-8 is inhibited, RIPK1 recruits and
  phosphorylates RIPK3 to form the necrosome; RIPK3 phosphorylates MLKL; MLKL
  oligomerizes and translocates to the plasma membrane to mediate permeabilization
  and rupture, releasing damage-associated molecular patterns (DAMPs) and
  inflammation. Non-canonically, TLR3/TLR4 via adaptor TRIF and viral nucleic
  acid via ZBP1 (DAI) can bind RIPK3's RHIM domain directly and activate RIPK3
  independently of RIPK1.
- **Disease and translation**: RIPK1 activation participates in Alzheimer's
  disease, amyotrophic lateral sclerosis (ALS), multiple sclerosis, enteritis,
  rheumatoid arthritis, ischemia-reperfusion injury, sepsis and cancer; RIPK1
  inhibitors have advanced into human clinical trials worldwide, and necrostatin
  tool molecules are widely used in animal models.

## 4. People and Institutions

- **Junying Yuan** (born 1955, Shanghai): B.S. biochemistry Fudan University
  (1982), Ph.D. neuroscience Harvard (1989); before and during her degree she
  contributed in Robert Horvitz's MIT lab to the pioneering work on caspases in
  mammalian apoptosis; appointed HMS assistant professor in 1992 (MGH
  Cardiovascular Research Center PI), moved to the Cell Biology Department in
  1996, full professor from 2000, and in 2014 the inaugural Elizabeth D. Hay
  Professor of Cell Biology; elected to the US National Academy of Sciences in
  2017, Fellow of the American Academy of Arts and Sciences and AAAS Fellow, and
  twice invited to the Nobel Forum. She created necroptosis and established
  RIPK1 as the key molecule and druggable target.
- **Alexei Degterev**: first author of the 2005/2008 landmarks, completing the
  Nec-1 screen and RIPK1 target identification with Yuan.
- **Other contributors**: Peter Vandenabeele (Ghent University, Belgium, RIPK1/
  MLKL structure and disease), David Wallach (Weizmann Institute, RIPK3),
  John Silke (WEHI, Australia), Kim Newton (Genentech, RIPK3 activity deciding
  apoptosis versus necrosis).

## 5. Recognition (Non-Nobel)

- Junying Yuan was elected to the US National Academy of Sciences in 2017, is a
  Fellow of the American Academy of Arts and Sciences and AAAS Fellow, and has
  twice been invited to speak at the Nobel Forum; RIPK1 inhibitors have entered
  clinical trials.
- As of this repository, the necroptosis/RIPK1–RIPK3–MLKL core direction and
  the people above have **not yet received the Nobel Prize in Physiology or
  Medicine**; this round found no Gairdner, Lasker, Breakthrough Prize or
  Clarivate Citation Laureate endorsement (a Nobel Forum invitation is an
  academic talk invitation, not an award). Selection rests on public influence
  and clinical-translational importance, stated honestly under limitations.

## 6. Expected Contribution

- Provides a traceable regulated-necrosis dossier for the Medicine track: the
  2005 Nec-1 naming, the 2008 RIPK1 target, 2009 RIPK3, 2012 MLKL, the
  non-canonical TRIF/ZBP1 route and disease translation, with verifiable
  years, journals and co-authors;
- Displays the "caspase inhibition -> RIPK1–RIPK3 necrosome -> MLKL pore"
  paradigm of programmed death parallel to apoptosis, clearly distinguished
  from the awarded apoptosis (2002) and the covered pyroptosis, ferroptosis
  and autophagy;
- Supplies a factual baseline for comparative study of targets in
  neurodegeneration, enteritis, ischemia-reperfusion and anti-tumor necrosis.

## 7. Limitations and Risks

- The "candidate" label is a public-heat/influence judgment, not an award
  prediction; the prize is awarded by the Nobel Assembly at Karolinska Institutet,
  the people above have not received it, and this round found no recent
  Gairdner/Lasker/Breakthrough/Citation-Laureate endorsement, so the prospect is
  uncertain;
- This is experimental cell-death biology, offering no formalized mathematical
  proposition; `candidateStatement` is a placeholder `True`, `sorry` is an
  unfinished proof, and the cloud has no Lean toolchain or Mathlib cache, so
  `lake build` is not guaranteed;
- RIPK1 has both scaffold and kinase functions, RIPK1-independent routes and
  MLKL-independent necrosis remain under study, and the druggability, tissue
  selectivity and safety of RIPK1/MLKL inhibitors are not yet fully mature;
- Delimitation from awarded work: 2002 apoptosis (Brenner/Horvitz/Sulston),
  2016 autophagy (Ohsumi), 2018 immune checkpoint, 2023 mRNA, 2025 Treg peripheral
  tolerance, 2026 optogenetics are all awarded; this topic complements, without
  duplicating, the covered pyroptosis (GSDMD), ferroptosis, cGAS-STING,
  Th17/IL-17, anti-TNF and JAK-STAT pathways.

## 8. References (Key Sources, Traceable)

1. Degterev A., Huang Z., Boyce M., ..., Yuan J. 2005 *Nature Chemical Biology*
   1(2):112-119, DOI 10.1038/nchembio711 (Nec-1 discovery, naming necroptosis,
   ischemic brain injury): https://www.nature.com/articles/nchembio711
2. Degterev A., Hitomi J., ..., Yuan J. 2008 *Nature Chemical Biology* 4(5):313-321,
   DOI 10.1038/nchembio.83 (RIP1 kinase as the specific necrostatin target):
   https://www.nature.com/articles/nchembio.83
3. Sun L. et al. 2012 *Cell*, "Mixed Lineage Kinase Domain-like Protein Mediates
   Necrosis Signaling Downstream of RIP3 Kinase" (MLKL executor,
   necrosulfonamide): https://www.cell.com/fulltext/S0092-8674(11)01422-X
4. PNAS 2019 "Profile of Junying Yuan" (necroptosis and RIPK1, 2017 NAS,
   Harvard Hay professorship):
   https://www.pnas.org/content/early/2019/05/14/1906915116.full.pdf
5. US National Academy of Sciences Junying Yuan biosketch (Shanghai born,
   Fudan 1982, Harvard 1989, 1992 HMS/MGH, 2014 Hay chair):
   https://www.nasonline.org/directory-entry/junying-yuan-bbnlim/
6. CAS Institute of Biochemistry and Cell Biology, Junying Yuan lab page
   (caspase apoptosis origin, necroptosis/RIPK1, translation, two Nobel Forum
   invitations): https://ircbc.ac.cn/team/yjy/ktzz/
7. *Nature Reviews Molecular Cell Biology* 2010 "Molecular mechanisms of
   necroptosis: an ordered cellular explosion" review:
   https://www.nature.com/articles/nrm2970.pdf
8. The Nobel Foundation 2002 Physiology or Medicine (apoptosis, delimitation
   reference): https://www.nobelprize.org/prizes/medicine/2002/press-release/

## 9. Repository Structure

```
doubao-nobel-necroptosis-ripk1-mlkl-skill/
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md      # English abstract (section-by-section aligned)
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily; sorry unfinished)
├── lakefile.toml     # lake config, defaultTargets and lean_lib named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 10. License

This repository is released under Apache-2.0. The factual dossier is for
research reference only and constitutes no policy claim or endorsement of any
institution.
