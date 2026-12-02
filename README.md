# Observer Loop Dynamics (OLD) — Engineering Verification Architecture

[![Zenodo DOI](https://img.shields.io/badge/Zenodo_Preprint-10.5281%2Fzenodo.24587681-0B1622?style=flat-square&logo=zenodo&logoColor=E0AE48)](https://doi.org/10.5281/zenodo.24587681)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--6837--7802-0B1622?style=flat-square&logo=orcid&logoColor=A6CE39)](https://orcid.org/0009-0005-6837-7802)
[![Specification License: CC BY 4.0](https://img.shields.io/badge/Architecture_Spec-CC_BY_4.0-26C6DA?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)

> **Independent Methodological Research & Pre-Construction Verification Specification**  
> **Author:** István Soltész — Site Manager (15+ years on-site construction & electrical execution experience)

---

## Overview (EN)

Large-scale commercial and industrial construction packages routinely span 300–400+ 2D PDF drawing sheets, multi-chapter technical/fire-safety specifications, and multi-thousand-row Bills of Quantities (BOQ). Feeding such sets directly into probabilistic Large Language Models (LLMs) or standard RAG pipelines leads to **attention dilution**, **cross-document contamination**, and **semantic smoothing** (silently masking revision mismatches).

This repository serves as the open architectural specification and data-schema reference for applying **Observer Loop Dynamics (OLD)** to pre-construction technical audits:

1. **Hermetically Isolated Observer Channels ($O_1, O_2, O_3$):** Multimodal extraction is strictly partitioned across 2D drawings ($O_1$), tabular BOQs/schedules ($O_2$), and written specifications ($O_3$) to prevent cross-channel confirmation bias.
2. **Deterministic Python Cross-Verification (Zero LLM Math):** Language models never calculate quantities, convert units, or resolve discrepancies. Structured extractions are reconciled exclusively via deterministic Python logic.
3. **Engineering Source Hierarchy ($w_i$) — No Arithmetic Averaging:** While the underlying control-theoretic update equation $R_{t+1} = (1 - \alpha)R_t + \alpha \sum_i w_i O_i(R_t)$ ensures damped fixed-point stability under $(1 - \alpha) + \alpha \sum_i w_i L_i < 1$, in discrete engineering states $w_i$ encodes **strict contractual/technical dominance rules** rather than arithmetic smoothing (e.g., conflicting `R60` and `R90` fire ratings trigger a hard RFI flag rather than averaging to `R75`).

*Note on Repository Scope: This repository publishes the open methodological framework, system architecture, and synthetic RFI output schema. Production Python rule-engines and project-specific hierarchy calibrations are maintained privately, as dominance rules require domain-specific field engineering calibration and licensed engineer sign-off.*

---

## Magyar nyelvű összefoglaló (HU)

![Observer Loop Dynamics Architektúra](old_architecture_hu.jpg)

Ez a repozitórium az **Observer Loop Dynamics (OLD)** munkáltatótól független, saját kutatásként kidolgozott mérnöki tervaudit-architektúrájának nyílt specifikációs bázisa:

* **Izolált megfigyelési csatornák ($O_1, O_2, O_3$):** A 2D-s tervlapok, az árazatlan költségvetési kiírások (KVT) és a szakági/tűzvédelmi leírások egymástól elzárt adatkinyerő csatornákon futnak át, kizárva a keresztszennyeződést és a megerősítési torzítást.
* **Determinisztikus Python-ütköztetés:** A nyelvi modell nem számol, nem átlagol és nem hoz szakmai döntést; minden mennyiségi, anyagminőségi és paraméter-összevetést determinisztikus Python-kód végez el.
* **Szigorú mérnöki forráshierarchia és RFI-kimenet:** Ütközés esetén a rendszer tételes, tervlap- és pozícióhivatkozással ellátott tisztázandó hibalistát (**RFI-jegyzőkönyvet**) állít elő a kivitelezés megkezdése előtt. A módszertan nem helyettesíti a tervezői vagy felelős műszaki vezetői jogosultságot, hanem kivitelezés előtti döntéstámogató védőhálóként működik.

---

## Synthetic Conflict Output Schema (Sample)

See [`synthetic_rfi_sample.json`](synthetic_rfi_sample.json) for a sanitized, synthetic demonstration of how isolated channel extractions resolve into a deterministic RFI flag without probabilistic smoothing.

## Citation

Soltész, I. (2026). *Observer Loop Dynamics (v2.0)*. Zenodo. https://doi.org/10.5281/zenodo.24587681
# Observer-Loop-Dynamics-
Multi-Observer Engineering Verification Architecture &amp; Pre-Construction Audit Specification (Zenodo DOI: 10.5281/zenodo.24587681)
