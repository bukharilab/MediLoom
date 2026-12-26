<p align="center"><img src="logo.svg" width="630" alt="MediLoom — Bukhari Lab"></p>

<h1 align="center">MediLoom</h1>
<h3 align="center">Accelerating Medical Knowledge Discovery through Automated Knowledge Graph Generation and Enrichment</h3>
<p align="center"><strong>Medical Knowledge Graph Automation (M-KGA)</strong><br>Project by <a href="https://bukharilab.org/">Bukhari Lab</a> / HikLab</p>
<p align="center"><a href="https://arxiv.org/abs/2405.02321"><img src="https://img.shields.io/badge/arXiv-2405.02321-b31b1b?style=for-the-badge" alt="arXiv paper"></a> <a href="https://huggingface.co/spaces/BukhariLab/MediLoom"><img src="https://img.shields.io/badge/Hugging_Face-Interactive_Project-DAA520?style=for-the-badge" alt="Hugging Face project"></a> <a href="https://bukharilab.org/"><img src="https://img.shields.io/badge/Bukhari_Lab-Research-087d79?style=for-the-badge" alt="Bukhari Lab"></a></p>
<p align="center">Mutahira Khalid · Raihana Rahman · Asim Abbas · Sushama Kumari · Iram Wajahat · Syed Ahmad Chan Bukhari</p>

## Overview

Biomedical knowledge graphs often leave gaps in semantic connectivity. MediLoom implements the research direction described as Medical Knowledge Graph Automation (M-KGA): ontology-driven graph construction and embedding-based proposals for missing relationships. The manuscript introduces both node-based and cluster-based enrichment strategies.

**Explore:** [interactive research showcase on Hugging Face](https://huggingface.co/spaces/BukhariLab/MediLoom) · [arXiv manuscript](https://arxiv.org/abs/2405.02321) · [PDF with original research figures](https://arxiv.org/pdf/2405.02321)

The Hugging Face Space is an educational illustration of the two enrichment strategies, not a deployed M-KGA inference service.

## Framework


a. Medical concepts from user-provided biomedical terms or authorized data sources.  
b. Ontology mapping and semantic enrichment using BioPortal.  
c. Construct the graph and represent concepts through pre-trained embeddings.  
d. Explore candidate links using node-based and cluster-based methods.  
e. Inspect graph enrichment and validate the proposed relations.


The following schematic summarizes the method; the original diagrams and evaluation are in the paper:


```mermaid
flowchart LR
A[Medical concepts] --> B[BioPortal mapping]
B --> C[Ontology-enriched graph]
C --> D[Embeddings]
D --> E[Node-based]
D --> F[Cluster-based]
E --> G[Candidate links]
F --> G
G --> H[Inspection and validation]
```

## Key contributions

| Component | Role |
|---|---|
| Automated KG construction | Builds structured biomedical concept networks |
| Ontology mapping | Links concepts to established semantic resources |
| Node-based inference | Explores potential connections between individual nodes |
| Cluster-based inference | Explores additional relationships across related groups |
| Enrichment and evaluation | Examines improvements in graph connectivity and completeness |

## Evaluation and scope

The paper evaluates M-KGA using 100 frequently occurring medical concepts from electronic health records. It reports promising enrichment results. Candidate edges are hypotheses requiring independent evidence; they should not be interpreted as proven mechanisms, clinical recommendations or drug-repurposing conclusions.

Potential research applications include biomedical knowledge integration, drug discovery and repurposing, and decision-support research. No original EHR records or weight files are published in the Hugging Face Space. Obtain underlying data and ontology resources from their original providers subject to access and redistribution requirements.

## Repository resources

- [IntegratedCode](IntegratedCode/) — integrated research code and related artifacts.
- [GraphGenerated_neo4j](GraphGenerated_neo4j/) — generated graph materials.
- [Mutahira_Khalid](Mutahira_Khalid/), [RaihanaRahman](RaihanaRahman/), [Sushama](Sushama/) — contributor-specific research materials.
- [TaskBreakup](TaskBreakup/) and [LatestIndustryFindings](LatestIndustryFindings/) — development and research documentation.

These directories preserve the existing research materials. Consult the individual files and paper for versions, dependencies and configuration; a verified one-command release is not asserted here.

## Authors

- Mutahira Khalid — TIB – Leibniz Information Centre for Science and Technology, Germany
- Raihana Rahman — Harvard University, USA
- Asim Abbas — University of Birmingham, UK
- Sushama Kumari — Amazon, USA
- Iram Wajahat — St. John's University, USA
- Syed Ahmad Chan Bukhari — St. John's University, USA (correspondence: bukharis@stjohns.edu)

## Citation

Khalid, M., Rahman, R., Abbas, A., Kumari, S., Wajahat, I., & Bukhari, S. A. C. (2024). *Accelerating Medical Knowledge Discovery through Automated Knowledge Graph Generation and Enrichment.* arXiv:2405.02321. https://doi.org/10.48550/arXiv.2405.02321

```bibtex
@misc{khalid2024mediloom,
  title={Accelerating Medical Knowledge Discovery through Automated Knowledge Graph Generation and Enrichment},
  author={Khalid, Mutahira and Rahman, Raihana and Abbas, Asim and Kumari, Sushama and Wajahat, Iram and Bukhari, Syed Ahmad Chan},
  year={2024},
  eprint={2405.02321},
  archivePrefix={arXiv},
  primaryClass={cs.AI},
  doi={10.48550/arXiv.2405.02321}
}
```

**Keywords:** biomedical knowledge graphs, BioPortal, ontologies, embeddings, link prediction, medical informatics.
