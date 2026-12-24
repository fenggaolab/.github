# FengGao Lab @ SYSU

We are a research laboratory led by Professor Feng Gao at the Sixth Affiliated Hospital of Sun Yat-sen University in Guangzhou, China. We advance **closed-loop medical intelligence**—*understanding patients, understanding disease, and taking action*—bringing together clinical expertise, multimodal modeling, and governed AI agents for cancer research and precision care, with colorectal cancer as our flagship setting.

[Lab Website (`fenggaolab.org`)](https://fenggaolab.org/) · [Research](https://fenggaolab.org/project/) · [AI Systems](https://fenggaolab.org/systems/) · [Publications](https://fenggaolab.org/publication/) · [People](https://fenggaolab.org/people/) · [**MedOPL Platform (`medopl.com`)**](https://medopl.com/)

This organization hosts FengGao Lab's research software packages, analysis repositories, and publishing templates, and indexes representative lab studies. Our production cloud consoles, cross-platform clients, and the One Person Lab agent ecosystem are maintained on our sibling platform **[medopl.com](https://medopl.com/)** and [@gaofeng21cn](https://github.com/gaofeng21cn).

## Open-Source Packages & Tools

| Package | Focus | Resources |
| --- | --- | --- |
| **clinstats** (`R`) | Clinical research statistics toolkit: tidy ROC summaries, regression tables, survival cut points, expression cleaning, TCGA clinical extraction, and curated colorectal cancer datasets. | [Code](https://github.com/fenggaolab/clinstats) · [Docs](https://fenggaolab.github.io/clinstats/) |
| **gfplot** (`R`) | Publication-ready figures for cancer bioinformatics: Kaplan–Meier and time-dependent ROC curves, risk scores, PCA, UMAP, LASSO, GSEA, and immune-infiltration plots. | [Code](https://github.com/fenggaolab/gfplot) · [Docs](https://fenggaolab.github.io/gfplot/) |
| **StromaRank** (`Python`) | Fixed-panel benchmark comparing epithelial–stromal expression contrasts, patient rankings, and five-year survival concordance across senescence-related gene panels. | [Code](https://github.com/fenggaolab/stromarank) · [Zenodo](https://doi.org/10.5281/zenodo.25492745) |

R package build configuration is tracked in [fenggaolab.r-universe.dev](https://github.com/fenggaolab/fenggaolab.r-universe.dev).

## Selected Research Projects

This organization indexes representative studies presented on the lab website. Earlier and collaborative studies remain available in their original repositories, preserving their publication links and project-specific licenses. Code links below lead to verified public repositories; availability of code does not imply that every experiment, dataset, or model weight is included.

| Project | Research focus | Resources |
| --- | --- | --- |
| INTELCAPE | Multi-task capsule endoscopy AI for small-intestine localization, lesion detection, and clinician-assisted Crohn's disease diagnosis. | [Code](https://github.com/liuzh385/INTELCAPE) · [Paper](https://doi.org/10.1016/j.cgh.2026.02.026) · [Project](https://fenggaolab.org/project/intelcape/) |
| MotifCC | Multi-omics immune subtyping in colorectal cancer linking WNT-active immune-cold tumors to experimental intervention hypotheses. | [Paper](https://doi.org/10.1016/j.canlet.2026.218425) · [Project](https://fenggaolab.org/project/motifcc/) |
| FSA-Net | Fractal-guided segmentation of the White Line of Toldt in laparoscopic colorectal surgery images. | [Paper](https://doi.org/10.1007/978-3-032-05114-1_28) · [Project](https://fenggaolab.org/project/fsa-net/) |
| SegMamba-V2 | Long-range volumetric modeling for 3D medical image segmentation across organs and modalities. | [Code](https://github.com/ge-xing/SegMamba-V2) · [Paper](https://doi.org/10.1109/TMI.2025.3589797) · [Project](https://fenggaolab.org/project/segmambav2/) |
| PIANOS | A normalization-free, single-sample classifier for colorectal cancer risk stratification across platforms. | [Code](https://github.com/LidocaineQ/PIANOS) · [Paper](https://doi.org/10.1038/s41467-025-61713-1) · [Project](https://fenggaolab.org/project/pianos/) |
| Brim | Interpretable fusion of histology and molecular data for pan-cancer prognosis. | [Code](https://github.com/dingjunxiang/Brim) · [Paper](https://doi.org/10.1002/advs.202407060) · [Project](https://fenggaolab.org/project/brim/) |
| CRCFound | A self-supervised CT foundation model for colorectal cancer diagnosis, staging, molecular prediction, and prognosis. | [Code](https://github.com/Yjing07/CRCFound) · [Paper](https://doi.org/10.1002/advs.202407339) · [Project](https://fenggaolab.org/project/crcfound/) |
| TMO-Net | Explainable multi-omics pretraining for transferable prediction and pathway-level interpretation in oncology. | [Code](https://github.com/FengAoWang/TMO-Net) · [Paper](https://doi.org/10.1186/s13059-024-03293-9) · [Project](https://fenggaolab.org/project/tmonet/) |
| SOUSA | Weakly and semi-supervised medical image segmentation using sparse annotations and unlabeled images. | [Paper](https://doi.org/10.1016/j.media.2022.102515) · [Project](https://fenggaolab.org/project/sousa/) |
| 3D RP-Net | Longitudinal multi-task MRI modeling for treatment response prediction in rectal cancer. | [Paper](https://doi.org/10.1038/s41467-021-22188-y) · [Project](https://fenggaolab.org/project/rpnet/) |
| DeepCC | Pathway-informed deep learning for cancer molecular subtype classification. | [Code](https://github.com/CityUHK-CompBio/DeepCC) · [Paper](https://doi.org/10.1038/s41389-019-0157-8) · [Project](https://fenggaolab.org/project/deepcc/) |

For each project, consult its repository README for installation, data access, reproducibility scope, and citation instructions. Where no code link is listed, consult the project page or publication for availability information.

## One Person Lab & MedOPL Platform

Originating from FengGao Lab, **One Person Lab** provides the governed agent infrastructure and cloud services powering our clinical, scientific, and professional knowledge workflows:

- **[MedOPL Platform (`medopl.com`)](https://medopl.com/)**: Unified portal for Cloud Workspaces, multi-model Gateway, cross-device Link, MailX, Desk, NetFleet, and desktop/mobile clients. · [Tutorials](https://medopl.com/docs/) · [Live Status](https://status.medopl.com/)
- **[AI Systems & Foundries (`fenggaolab.org/systems/`)](https://fenggaolab.org/systems/)**: Specialist research and creative agents—including Med Auto Science, Med Auto Practice, Med Auto Grant, Med Auto Cast, OPL SlideForge, and OPL BookForge.
- **Open-Source Core (`@gaofeng21cn`)**: [One Person Lab Framework](https://github.com/gaofeng21cn/one-person-lab) · [OPL App](https://github.com/gaofeng21cn/one-person-lab-app) · [OPL Cloud](https://github.com/gaofeng21cn/one-person-lab-cloud) · [Package Catalog (`opl-catalog`)](https://github.com/gaofeng21cn/opl-catalog) · [Med Scholar Skills](https://github.com/gaofeng21cn/med-scholar-skills) · [Architecture Whitepapers](https://gaofeng21cn.github.io/one-person-lab/latest/whitepapers/)

## Research Data & Cohorts

- **[ICGC-ARGO CRC](https://fenggaolab.org/project/icgcargo/)**: A colorectal cancer clinical genomics program supporting translational research and biomarker development. Consult the project page for program and access information.
- **[PCsRNAdb](http://pcsrnadb.cloudna.cn/#/Home)**: A pan-cancer small-RNA resource integrating 190 datasets and 11,114 samples across 19 cancer types. · [Paper](https://doi.org/10.1093/nar/gkaf992) · [Code](https://github.com/labcbb/sRNA)

The [lab research portfolio](https://fenggaolab.org/project/) provides further context and related publications.

## Collaboration and Contact

We welcome research collaborations, student inquiries, and contributions to our software. For questions about a particular tool or a reproducibility issue, please use that repository's Issues and consult our [contribution guidance](https://github.com/fenggaolab/.github/blob/main/CONTRIBUTING.md).

For research collaborations, prospective student inquiries, or lab visits, contact [Feng Gao](mailto:gaof57@mail.sysu.edu.cn) or visit the lab's [contact page](https://fenggaolab.org/#contact). Current team information is available on the [People page](https://fenggaolab.org/people/).

## For Lab Members

Start with the [research repository template](https://github.com/fenggaolab/research-template/generate) and the [Research Software Publishing Guide](https://github.com/fenggaolab/.github/blob/main/PUBLISHING.md). Members can create repositories and collaborate directly; templates and review practices can be adapted to each project.

New lab open-source code and packages use **Apache License 2.0** by default, with documentation in professional academic English. Each repository identifies its authors, maintainers, license, and publication-specific versions. Data and model licenses are stated separately. Patient-level data must not be uploaded to GitHub, including private repositories.
