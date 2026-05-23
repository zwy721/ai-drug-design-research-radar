# Frontier Radar Reference

## Default Topic Taxonomy

Prioritize these AI drug design and AI4Science directions:

1. Protein design: sequence design, inverse folding, structure-conditioned generation, fold design, function-conditioned generation, protein stability, enzyme design.
2. Protein language models: sequence embeddings, masked modeling, autoregressive protein generation, structure-aware PLMs, function prediction, variant effect prediction.
3. Protein structure and complex modeling: monomer/multimer prediction, conformational ensembles, protein-ligand/protein-protein interactions, flexibility and dynamics.
4. Small molecule generation: graph/string/3D molecule generation, scaffold hopping, fragment linking, constrained optimization, synthesizability-aware generation.
5. Structure-based drug design: docking, binding pose prediction, scoring functions, ligand-protein co-design, generative docking, pocket-conditioned generation.
6. Virtual screening: hit identification, active learning loops, assay prediction, zero-shot screening, library triage, uncertainty-aware ranking.
7. Pocket and binding-site discovery: pocket detection, cryptic pocket mining, residue-level binding prediction, druggability estimation.
8. Peptide design: cyclic peptides, macrocycles, cell-penetrating peptides, antimicrobial peptides, peptide-protein binding, stability/developability constraints.
9. Antibody and nanobody design: CDR generation, affinity maturation, developability, humanization, specificity, immunogenicity, antigen-antibody co-design.
10. Molecular property and ADMET prediction: toxicity, solubility, permeability, metabolism, off-target risk, multi-task learning, uncertainty.
11. Biomedical multimodal foundation models: text, assays, omics, molecule graphs, protein sequences, structures, images, EHR or literature.
12. Scientific agents and automated discovery: literature agents, experiment planning, tool-using LLMs, hypothesis generation, closed-loop optimization.

## Transferable AI Topics

Track general AI/ML work when it can plausibly transfer:

1. LLM reasoning and test-time scaling: planning, tree search, verifier-guided reasoning, self-consistency, debate, reflection.
2. Agentic systems: tool use, retrieval, code execution, experiment orchestration, autonomous literature review, lab automation interfaces.
3. Search and optimization: MCTS, evolutionary search, Bayesian optimization, active learning, bandits, RL, preference optimization.
4. Diffusion and flow matching: generative modeling for molecules, proteins, conformers, trajectories, conditional design.
5. Multimodal foundation models: text-structure-graph-sequence alignment, retrieval-augmented generation, instruction tuning.
6. Geometric deep learning: SE(3)/E(3)-equivariant models, graph transformers, neural fields, 3D diffusion, contact maps.
7. Robustness and uncertainty: OOD detection, calibration, conformal prediction, data leakage checks, benchmark contamination.
8. Efficient inference and training: adapters, LoRA, distillation, token pruning, long-context models, retrieval, sparse attention.
9. Synthetic data and weak supervision: simulated assays, docking labels, active learning acquisition, label-noise robust training.

For each transferable AI candidate, write an AI-to-drug-design transfer note:

- Transferable component: model, loss, search strategy, agent workflow, benchmark protocol, or evaluation idea.
- Required adaptation: molecular graphs, protein sequences, 3D coordinates, equivariance, assay noise, wet-lab constraints, synthesizability, safety.
- Candidate task: molecule generation, protein design, antibody optimization, virtual screening, pocket detection, ADMET prediction, literature agent.
- First validation: smallest public dataset or benchmark that can test the transfer.
- Risk: data leakage, docking artifacts, unrealistic molecules, weak novelty, compute cost, assay mismatch, wet-lab validation gap.

## Dual-Track Radar Strategy

Use a dual-track strategy by default. Do not force journal papers and preprints into a single flat ranking when the user's goal includes both learning how to do complete research and tracking frontier ideas.

### Journal Track: complete research craft

Use peer-reviewed or editorially mature papers to learn how a publishable scientific story is built:

- How the problem is framed.
- Whether the evidence chain is complete.
- How benchmarks, ablations, case studies, and validation are organized.
- How biological or chemical insight is connected to model design.
- How limitations are handled.
- Whether the paper is a good template for a high-impact manuscript.

Score journal items with a `research-craft score` from 0-10:

- 9-10: exemplary scientific story; read carefully and imitate structure.
- 7-8: strong paper with useful evaluation or framing.
- 5-6: useful background or method detail.
- below 5: cite only if needed.

### Preprint Track: frontier ideas

Use arXiv, bioRxiv, ChemRxiv, medRxiv, Research Square, OpenReview, and project pages to detect fast-moving ideas:

- New model classes, losses, data recipes, agents, search methods, or benchmarks.
- Methods that are not fully validated yet but have high upside.
- Open-source projects that can be reproduced quickly.
- Obvious weaknesses, missing controls, or extension points.
- Ideas likely to become mainstream in the next 3-12 months.

Score preprint items with a `frontier score` from 0-10:

- 9-10: urgent frontier idea; reproduce or adapt quickly.
- 7-8: promising idea with clear follow-up path.
- 5-6: watchlist or background.
- below 5: skip unless it fills a gap.

### Transfer Track: adjacent AI4Science methods

Use adjacent AI/AI4Science papers to borrow methods even when they are not directly about drug discovery:

- Proteomics, glycoproteomics, mass spectrometry, and biomarker modeling.
- ML interatomic potentials, molecular simulation, materials/catalyst foundation models.
- Autonomous labs, active learning, uncertainty, OOD, and experimental planning.
- General AI agents, search, test-time scaling, verifiers, and retrieval.

For transfer-track items, require an explicit adaptation path: transferable component, needed changes, candidate drug-discovery task, first validation dataset, and risk.

### Synthesis rule

Generate publishable research ideas by combining:

```text
journal paper problem framing
+ preprint frontier method
+ transfer-track technique
+ user's target application
= concrete publishable research idea
```

Example:

```text
TxPert's cell-state problem
+ flow-matching molecular generation preprint
+ OOD calibration method
+ cancer transcriptomic reversal task
= Cell-state-guided molecular generation with calibrated perturbation uncertainty
```

## Query Expansion

Core search phrases:

- AI drug design foundation model
- protein design generative model
- protein language model drug discovery
- small molecule generation diffusion model
- flow matching molecular generation
- structure-based drug design deep learning
- protein pocket detection foundation model
- virtual screening deep learning benchmark
- antibody design language model
- peptide design generative model
- drug target interaction prediction foundation model
- molecular property prediction foundation model
- ligand protein docking deep learning
- protein ligand co-design
- geometric deep learning drug discovery
- AI4Science foundation model drug discovery
- autonomous scientific discovery agent drug design

Transfer search phrases:

- LLM agent scientific discovery drug design
- test time scaling scientific reasoning
- search augmented language model scientific discovery
- reinforcement learning molecular optimization
- active learning virtual screening
- uncertainty estimation molecular property prediction
- diffusion model protein generation
- flow matching protein design
- equivariant transformer molecular modeling
- retrieval augmented generation biomedical literature
- multimodal foundation model molecule protein text
- long context language model literature review AI4Science
- machine learning interatomic potential foundation model transfer drug design
- proteomics machine learning glycopeptide spectrum prediction
- mass spectrometry foundation model proteomics drug discovery
- materials foundation model molecular simulation protein ligand
- graph diffusion realistic molecules chemistry

Adjacent AI4Science transfer phrases:

- glycoproteomics machine learning Nature Machine Intelligence
- peptide spectrum prediction machine learning Nature Machine Intelligence
- machine learning interatomic potentials Nature Machine Intelligence
- molecular simulation foundation model Nature Machine Intelligence
- catalysts materials foundation model Nature Machine Intelligence
- autonomous lab chemistry machine learning Nature Machine Intelligence

Source-specific query examples:

- arXiv: `protein design foundation model site:arxiv.org`
- bioRxiv: `protein language model drug discovery site:biorxiv.org`
- medRxiv: `drug discovery foundation model site:medrxiv.org`
- ChemRxiv: `molecular generation diffusion model site:chemrxiv.org`
- Research Square: `AI drug design foundation model site:researchsquare.com`
- OpenReview: `AI drug design foundation model site:openreview.net`
- GitHub: `protein design generative model GitHub`
- Hugging Face: `protein language model drug discovery site:huggingface.co`

High-priority journal and publisher query examples:

- Nature Machine Intelligence: `AI drug design foundation model site:nature.com/articles/s42256`
- Nature Machine Intelligence issue sweep: `site:nature.com/articles/s42256 \"Nature Machine Intelligence\" \"2026\" \"machine learning\"`
- Nature Machine Intelligence chemistry/protein sweep: `site:nature.com/articles/s42256 molecular OR protein OR peptide OR drug OR chemistry OR glycopeptide OR interatomic`
- Nature Computational Science: `protein design machine learning site:nature.com/articles/s43588`
- Nature Communications: `molecular generation drug discovery site:nature.com/articles/s41467`
- Nature Methods: `protein language model site:nature.com/articles/s41592`
- Nature Biotechnology: `drug discovery AI foundation model site:nature.com/articles/s41587`
- Nature Medicine: `AI drug discovery site:nature.com/articles/s41591`
- Nature Chemical Biology: `chemical biology machine learning drug discovery site:nature.com/articles/s41589`
- JCIM: `molecular generation drug design site:pubs.acs.org/journal/jcisd8`
- Journal of Medicinal Chemistry: `AI drug design site:pubs.acs.org/journal/jmcmar`
- Chemical Science: `molecular generation machine learning site:pubs.rsc.org`
- Digital Discovery: `AI drug discovery site:pubs.rsc.org`
- Bioinformatics: `protein language model drug discovery site:academic.oup.com/bioinformatics`
- Nucleic Acids Research: `protein language model site:academic.oup.com/nar`
- Cell Systems / Patterns / Cell Reports Methods: `AI drug discovery site:cell.com`
- PLOS Computational Biology: `drug discovery machine learning site:journals.plos.org/ploscompbiol`
- PNAS: `AI drug discovery site:pnas.org`

Common abbreviation expansion:

- NMI -> Nature Machine Intelligence
- NCS -> Nature Computational Science
- NC -> Nature Communications
- NM -> Nature Methods when the context is methods; Nature Medicine when the context is clinical/biomedical medicine. If ambiguous, search both.
- NBiotech -> Nature Biotechnology
- NBE -> Nature Biomedical Engineering
- NCB -> Nature Chemical Biology
- JCIM -> Journal of Chemical Information and Modeling
- JMedChem -> Journal of Medicinal Chemistry

For weekly and monthly radars, run at least one query group for preprints and one query group for journals/publishers. If results are mostly arXiv, explicitly add bioRxiv/ChemRxiv/Nature/ACS/RSC/OUP/Cell queries before final ranking.

Journal issue sweep rule:

- For high-priority journals such as NMI, NCS, NC, NM, Nature Biotechnology, JCIM, JMedChem, Chemical Science, and Digital Discovery, do not rely only on topical keyword search.
- First run a broad journal sweep for the time window or recent article IDs, then screen the returned table-of-contents/article list manually.
- Keep direct drug/protein papers in the main ranked table.
- Include adjacent AI4Science papers as transfer candidates when they involve proteomics, mass spectrometry, molecular simulation, ML interatomic potentials, materials/catalyst foundation models, graph generation, active learning, or autonomous chemistry labs.
- Example: a glycopeptide MS/MS model is relevant as a proteomics/drug-discovery evidence-generation tool; an ML interatomic potential paper is relevant as a transferable molecular simulation/foundation-model method even if it is not directly about drugs.

## Exclusion and Downranking

Downrank by default:

- Pure wet-lab papers without an AI/modeling method.
- Papers with only docking-score improvements and no robust validation.
- Molecule generation papers that ignore synthesizability, novelty, property tradeoffs, or assay relevance.
- Biomedical LLM papers with no concrete drug-discovery or AI4Science adaptation path.
- Closed demos without paper, code, data, model card, or reproducible benchmark unless the trend signal is exceptional.

Flag but do not automatically exclude:

- Dual-use biological design topics.
- Claims about clinical efficacy or therapeutic impact without experimental validation.
- Benchmarks with likely train/test leakage, near-duplicate proteins/molecules, or contaminated language-model pretraining.

## Scoring Rubric

Score each item from 0-10:

- Novelty: new task, method, dataset, benchmark, or strong reframing.
- Technical depth: model/algorithm contribution beyond engineering assembly.
- Scientific relevance: realistic chemistry/biology constraints and meaningful tasks.
- Evidence: benchmark quality, ablations, retrospective/experimental validation, generalization tests.
- Reproducibility: code/data/model weights, clear setup, standard benchmarks.
- Trend signal: strong lab/company, fast GitHub activity, venue signal, benchmark adoption.
- Transferability: clear path from broader AI to drug-discovery constraints.
- User fit: matches requested focus and time window.

When source types are mixed, report two scores instead of one:

- Frontier score: novelty, speed, upside, reproducibility, follow-up potential.
- Research-craft score: problem framing, evidence chain, validation quality, manuscript/story value.

Interpretation:

- 9-10: read immediately; possible research anchor.
- 7-8: strong candidate; compare with nearby work.
- 5-6: useful background or baseline.
- below 5: mention only if it fills a gap.

## Research Idea Template

For each proposed idea, include:

- Problem: unresolved gap.
- Hypothesis: testable claim.
- Method sketch: model, data, training, search, and evaluation plan.
- Datasets: likely public datasets or construction plan.
- Baselines: recent foundation models, task models, docking/physics baselines, classical methods if relevant.
- Metrics: task metrics plus uncertainty, generalization, novelty, diversity, synthesizability, compute, or calibration metrics.
- Expected contribution: why this could be publishable.
- Risk: data leakage, compute, weak novelty, benchmark artifacts, assay transfer, wet-lab validation.
- First experiment: smallest experiment that can falsify or support the idea.

## Suggested Benchmarks and Data Sources

Use task-appropriate benchmarks; verify current status before citing:

- Molecules/properties: MoleculeNet, Therapeutics Data Commons, ChEMBL, PubChem, BindingDB, ZINC, Enamine REAL, GuacaMol, MOSES.
- Structure-based design: PDBbind, CrossDocked, Binding MOAD, DUD-E, LIT-PCBA, CASF, PoseBusters.
- Proteins: UniProt, RCSB PDB, AlphaFold DB, ProteinGym, PEER, CATH, SCOPe, EC/GO benchmarks.
- Antibodies: SAbDab, OAS, Observed Antibody Space, antibody-antigen structure datasets.
- Peptides: DBAASP, SATPdb, APD, CPPsite, peptide-binding datasets.
- General AI4Science: Open Catalyst, MatBench, Materials Project, PubMed/PMC, Semantic Scholar, OpenAlex.

## Weekly Radar Template

```text
Weekly takeaways
- Trend 1
- Trend 2
- Trend 3

Journal Track: complete research craft
| Rank | Title | Source/Date | Task | Evidence chain | Code/Data | Research-craft score | What to learn |

Preprint Track: frontier ideas
| Rank | Title/Project | Source/Date | Task | New idea | Code/Data | Frontier score | Follow-up path |

Transfer Track: adjacent AI4Science methods
| Rank | Title/Project | Source/Date | Transferable component | Drug-design adaptation | First validation | Risk |

Top 3 deep dives
1. Title
   - Core problem:
   - Method:
   - Evidence:
   - Limitations:
   - Extension:

AI-to-drug-design transfer notes
- Paper/project:
- Transferable component:
- Required adaptation:
- Candidate datasets/benchmarks:
- First experiment:
- Risk:

5 publishable research ideas
1. Idea name
   - Problem:
   - Hypothesis:
   - Method:
   - Datasets/Metrics:
   - Baselines:
   - First experiment:
   - Source combination: journal framing + preprint idea + transfer technique

Reading queue
- Journal Queue: 2-3 papers to read deeply for research craft.
- Preprint Queue: 5-8 papers/projects to scan or reproduce for frontier ideas.
- Transfer Queue: 1-3 adjacent methods to adapt.
```

For related work, group by method family rather than chronology unless the user asks for historical development.
