---
name: ai-drug-design-research-radar
description: Track, retrieve, screen, and synthesize AI drug design and AI4Science frontiers, including protein design, small molecules, peptides, antibodies, pocket discovery, virtual screening, protein language models, structure-based design, molecular property prediction, and transferable AI methods from LLMs, agents, search, diffusion, flow matching, RL, geometric deep learning, and foundation models. Use for recent paper/project scans, weekly research radars, related work, publishable research ideas, Reading Queue selection, Markdown-prompted paper notes, and Obsidian daily-journal literature notes.
metadata:
  short-description: Track AI drug design and AI4Science frontiers
---

# AI Drug Design Research Radar

## Scope

Track AI methods and open-source systems for drug discovery and molecular/protein science:

- Protein design, inverse folding, structure generation, sequence-structure-function modeling.
- Protein language models, protein foundation models, protein representation learning.
- Small molecule generation, molecular property prediction, molecular optimization, retrosynthesis-aware design.
- Peptide design, antibody design, nanobody design, affinity maturation, developability optimization.
- Protein pocket discovery, binding-site prediction, docking, virtual screening, scoring functions, drug-target interaction prediction.
- Structure-based drug design, generative docking, ligand-protein co-design, geometric deep learning.
- Multimodal biomedical foundation models that combine sequence, structure, text, assay data, omics, images, graphs, or literature.
- AI4Science methods that plausibly transfer into drug discovery: LLM reasoning, agentic search, retrieval, active learning, Bayesian optimization, reinforcement learning, diffusion, flow matching, equivariant networks, world models, test-time scaling, uncertainty, robustness, and scientific foundation models.

When a general AI or CV/NLP/ML paper is included, require an explicit adaptation hypothesis for AI drug design or AI4Science before ranking it highly.

For detailed topic taxonomy, keyword sets, scoring rubrics, and output templates, read `references/frontier-radar.md` when producing a radar report, transfer scan, related work section, or research plan.

For Reading Queue selection, paper-note generation, or Obsidian daily-journal writing, read `references/obsidian-literature-notes.md`.

## Workflow

1. Clarify or infer the research focus: modality, task, molecule/protein family, time window, desired output depth, and whether to include broader AI-transfer papers.
2. Search current sources when freshness matters: arXiv, bioRxiv, medRxiv, ChemRxiv, Research Square, OpenReview, conference pages, publisher pages, GitHub, Papers with Code, Hugging Face, benchmark leaderboards, and dataset/model pages. Do not rely on arXiv alone for biomedical or chemistry topics.
3. Use query expansion from the reference file. Combine domain terms with general AI terms because high-impact methods often appear first in ML/NLP/CV venues.
4. Prefer primary or near-primary sources: paper pages, official repositories, project pages, benchmark pages, model cards, and dataset pages.
5. Filter for relevance, freshness, reproducibility, scientific validity, open-source availability, benchmark strength, and plausible biological or chemical impact.
6. Score candidates using novelty, technical depth, biological/chemical relevance, evidence quality, reproducibility, trend signal, transferability, and user fit.
7. Use the dual-track radar strategy by default: journal papers teach complete research craft, preprints reveal frontier ideas, and adjacent AI4Science papers provide transferable methods.
8. Produce a compact synthesis first, then deeper notes for top items.
9. Convert the frontier scan into actionable research ideas by combining journal problem framing, preprint methods, transfer-track techniques, and the user's application setting.
10. When the user selects papers from a Reading Queue, retrieve primary sources, follow any user-provided Markdown prompt, generate literature notes, and save them to the configured Obsidian daily journal path when requested.

## Source Priorities

Prefer primary sources:

- Preprints: arXiv, bioRxiv, medRxiv, ChemRxiv, Research Square, SSRN, Preprints.org.
- High-priority journals and publishers: Nature Machine Intelligence, Nature Computational Science, Nature Communications, Nature Methods, Nature Biotechnology, Nature Biomedical Engineering, Nature Chemical Biology, Nature Medicine, Science, Science Advances, Cell, Cell Systems, Cell Reports Methods, Patterns, Briefings in Bioinformatics, Bioinformatics, Nucleic Acids Research, Journal of Chemical Information and Modeling, Journal of Medicinal Chemistry, Chemical Science, Digital Discovery, Machine Learning: Science and Technology, PNAS, PLoS Computational Biology, IEEE/ACM TCBB.
- Venues and proceedings: NeurIPS, ICML, ICLR, AAAI, KDD, ACL/EMNLP, RECOMB, ISMB, ACM-BCB, OpenReview, CVPR/ICCV/ECCV when methods transfer clearly to AI4Science.
- Publisher pages: Nature Portfolio, Science/AAAS, Cell Press, ACS Publications, RSC Publishing, Oxford Academic, PLOS, PNAS, Springer, Wiley, Elsevier/ScienceDirect, IEEE, ACM.
- Author/project pages: lab websites, institutional pages, official project pages, and author-maintained repositories.
- Code: official GitHub repositories before third-party reimplementations.
- Benchmarks: Papers with Code, Therapeutics Data Commons, CASP, CAMEO, Docking/VS benchmarks, Open Catalyst, MoleculeNet, PEER, ProteinGym, CASP/CAMEO-related leaderboards, official competition pages.
- Model/data hubs: Hugging Face, Zenodo, Figshare, institutional model pages, EMBL-EBI, RCSB PDB, AlphaFold DB, UniProt, ChEMBL, PubChem, BindingDB, PDBbind, MOAD, ZINC, Enamine REAL.

When using web results, cite links in the final answer. For claims about the latest work, verify dates and prefer the most recent authoritative page.

## Report Modes

Choose a mode based on the user request:

- Daily radar: 5-8 items from the last 1-3 days, concise trend notes.
- Weekly radar: 10-15 items from the last 7-14 days, ranked with scores and research ideas.
- Monthly scan: 15-25 items from the last month, grouped by protein, molecule, antibody/peptide, screening, and AI-transfer.
- Deep dive: 1-5 papers/projects, method and experiment analysis, limitations, reproducibility plan.
- Related work: grouped by problem family, with comparison table and narrative gaps.
- Transfer scan: recent general AI/ML work ranked only when it has a concrete path into AI drug design.
- Idea generation: 5 publishable research ideas for high-impact AI4Science/drug-discovery papers.
- Literature note: selected Reading Queue items turned into paper introductions, summaries, critiques, and research-use notes in Obsidian-compatible Markdown.
- Obsidian journal update: append selected paper notes into the daily journal at `/Users/zhiwuyua/Documents/大四/obsidian/daily/journal/{YYYY.M}/{YYYY.M.D}.md`, using the current local date unless the user specifies another date.

## Output Rules

Default to Chinese for summaries, analysis, tables, research ideas, and recommendations. Use English only when the user explicitly requests English. Keep English paper titles, benchmark names, model names, dataset names, and repository names unchanged.

For radar reports, include:

- Executive summary: 3-5 bullets on frontier movement.
- Dual-track sections: Journal Track for complete research craft, Preprint Track for frontier ideas, and Transfer Track for adjacent AI4Science methods.
- Ranked tables with both frontier score and research-craft score where useful.
- Top picks: 3 deeper analyses with method, experiments, limitations, and extension ideas.
- AI-transfer notes when general AI papers are included: transferable component, required adaptation, likely datasets/benchmarks, first validation, and risk.
- Research ideas: 5 concrete ideas with hypothesis, method sketch, datasets, metrics, baselines, risk, and first experiment.
- Reading queue split into Journal Queue and Preprint Queue when both source types are present.

Avoid biomedical overclaiming. Distinguish verified source facts from inference. Flag wet-lab validation, data leakage, benchmark saturation, docking-score artifacts, and assay-transfer risk.
