Welcome to the NP-KG wiki!

## NP-KG
**NP-KG is a knowledge graph (KG) framework to generate hypotheses for pharmacokinetic natural product-drug interactions (NPDIs).** 

#### What are natural products?
Natural products include herbal and other botanical products used for complementary health approaches. Traditional herbal medicines have been used for centuries and are now being used to supplement modern pharmacotherapy. Sale of herbal products continue to grow all over the world, however, botanical natural products sold as dietary supplements in the United States are regulated differently than pharmaceutical drugs. While many natural products have purported benefits and widespread usage, understanding the potential risks and benefits of use of natural products is important.

#### What are NPDIs?
Botanical and other natural products are being increasingly used for complementary health and co-consumption of natural products (such as dietary supplements) is common with pharmaceutical drugs. This co-consumption can lead to pharmacokinetic NPDIs and unexpected drug responses. Pharmacokinetic NPDIs occur when a natural product alters the absorption, distribution, metabolism, and/or excretion of a co-consumed drug, potentially resulting in reduced treatment efficacy or adverse events. Many food items also interact with drugs (food-drug interactions) and co-consumption of dietary supplements and drugs can cause adverse events due to drug-supplement interactions.

#### What is NP-KG for?
NP-KG aims to generate mechanistic hypotheses for pharmacokinetic NPDIs concerning popular botanical natural products (such as green tea and kratom) to understand the mechanisms underlying the interactions and prevent adverse interactions. NP-KG contains biomedical ontologies, drug databases, linked open data, and triples extracted from biomedical literature related to 30 natural products. [See list of natural products in NP-KG](https://github.com/sanyabt/np-kg/wiki/Natural-Products-in-KG).

#### What does NP-KG contain?
NP-KG is an integration of biomedical ontologies and databases from the [PheKnowLator workflow](https://github.com/callahantiff/PheKnowLator) and relation extraction from natural products-related scientific literature. The [ontology-grounded KG](https://github.com/sanyabt/np-kg/wiki/Ontology-grounded-KG) and [literature-based graph](https://github.com/sanyabt/np-kg/wiki/Literature-based-Graph) are then combined to create NP-KG. Details of each version are in separate wiki pages.

### NP-KG Releases
**Current release**
* [v2.0.0](https://github.com/sanyabt/np-kg/wiki/v2.0.0)
    * [Download NP-KG (v2.0.0)](https://doi.org/10.5281/zenodo.10059190)

**Previous releases**
* [v1.0.0](https://github.com/sanyabt/np-kg/wiki/v1.0.0)
    * [Download NP-KG (v1.0.1)](https://doi.org/10.5281/zenodo.7011488)

### Contributors
* Sanya B. Taneja
* Tiffany J. Callahan
* Richard D. Boyce [primary mentor]
* Mary F. Paine [research mentor]
* Marcin P. Joachimiak
* Halil Kilicoglu
* Sandra Kane-Gill


### Publications and Presentations
* [NP-KG](https://doi.org/10.1016/j.jbi.2023.104341): Developing a Knowledge Graph for Pharmacokinetic Natural Product-Drug Interactions
* [Poster](https://doi.org/10.1007/s40264-023-01289-1) related to generating hypotheses for pharmacovigilance signals using NP-KG presented at the Advances in Pharmacovigilance for Herbal Medicines Conference 2023.
* [Talk and poster](https://doi.org/10.5281/zenodo.6941350) related to named entity recognition evaluation in NP-KG presented at the Intelligent Systems for Molecular Biology (ISMB) Bio-ontologies COSI 2022
* [Poster](https://sanyabt.github.io/files/talks/AMIA_2022_poster.pdf) on relation extraction evaluation presented at the AMIA Informatics Summit 2022.
* [Talk and poster](https://doi.org/10.5281/zenodo.5736386) on the natural product ontology extensions presented at the Intelligent Systems for Molecular Biology (ISMB) Bio-ontologies COSI 2021
* NP-KG preliminary work presented at the Pitt-CMU Medical Informatics Colloquium ([Recorded Talk](https://pitt.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a65ba3b6-3680-4b1f-ac34-adf301405b94))

***

This project is licensed under Apache License 2.0 - see the [LICENSE.md](https://github.com/sanyabt/np-kg/blob/main/LICENSE) file for details. If you intend to use any of the information on this Wiki, please cite:

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.10059190.svg)](https://doi.org/10.5281/zenodo.10059190)

**Zenodo**

```
@dataset{taneja_sanya_bathla_2022_6814507,
  author       = {Taneja, Sanya Bathla},
  title        = {{NP-KG: Knowledge Graph Framework for Natural 
                   Product-Drug Interactions}},
  month        = oct,
  year         = 2023,
  note         = {{Supporting Grant - National Institutes of Health 
                   National Center for Complementary and Integrative
                   Health Grant U54 AT008909}},
  publisher    = {Zenodo},
  version      = {v2.0.0},
  doi          = {10.5281/zenodo.6814507},
  url          = {https://doi.org/10.5281/zenodo.6814507}
}
```
