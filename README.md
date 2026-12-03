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

1. **Hermetically Isolated Observer Channels (<span translate="no">O<sub>1</sub>, O<sub>2</sub>, O<sub>3</sub></span>):** Multimodal extraction is strictly partitioned across 2D drawings (<span translate="no">O<sub>1</sub></span>), tabular BOQs/schedules (<span translate="no">O<sub>2</sub></span>), and written specifications (<span translate="no">O<sub>3</sub></span>) to prevent cross-channel confirmation bias.
2. **Deterministic Python Cross-Verification (Zero LLM Math):** Language models never calculate quantities, convert units, or resolve discrepancies. Structured extractions are reconciled exclusively via deterministic Python logic.
3. **Engineering Source Hierarchy (<span translate="no">w<sub>i</sub></span>) — No Arithmetic Averaging:** While the underlying control-theoretic update equation <span translate="no">R<sub>t+1</sub> = (1 − α)R<sub>t</sub> + α ∑<sub>i</sub> w<sub>i</sub> O<sub>i</sub>(R<sub>t</sub>)</span> ensures damped fixed-point stability under <span translate="no">(1 − α) + α ∑<sub>i</sub> w<sub>i</sub> L<sub>i</sub> &lt; 1</span>, in discrete engineering states <span translate="no">w<sub>i</sub></span> encodes **strict contractual and technical dominance rules** rather than arithmetic smoothing (for example, conflicting R60 and R90 fire ratings trigger a hard RFI flag rather than an R75 average).

*Note on Repository Scope: This repository publishes the open methodological framework, system architecture, and synthetic RFI output schema. Production Python rule-engines and project-specific hierarchy calibrations are maintained privately, as dominance rules require domain-specific field engineering calibration and licensed engineer sign-off.*

---

## Magyar nyelvű összefoglaló (HU)

![Observer Loop Dynamics Architektúra](old_architecture_hu.jpg)

Ez a repozitórium az **Observer Loop Dynamics (OLD)** munkáltatótól független, saját kutatásként kidolgozott mérnöki tervaudit-architektúrájának nyílt specifikációs bázisa:

* **Izolált megfigyelési csatornák (O<sub>1</sub>, O<sub>2</sub>, O<sub>3</sub>):** A 2D-s tervlapok, az árazatlan költségvetési kiírások (KVT) és a szakági/tűzvédelmi leírások egymástól elzárt adatkinyerő csatornákon futnak át, kizárva a keresztszennyeződést és a megerősítési torzítást.
* **Determinisztikus Python-ütköztetés:** A nyelvi modell nem számol, nem átlagol és nem hoz szakmai döntést; minden mennyiségi, anyagminőségi és paraméter-összevetést determinisztikus Python-kód végez el.
* **Szigorú mérnöki forráshierarchia és RFI-kimenet:** Ütközés esetén a rendszer tételes, tervlap- és pozícióhivatkozással ellátott tisztázandó hibalistát (**RFI-jegyzőkönyvet**) állít elő a kivitelezés megkezdése előtt. A módszertan nem helyettesíti a tervezői vagy felelős műszaki vezetői jogosultságot, hanem kivitelezés előtti döntéstámogató védőhálóként működik.

---

## Synthetic Conflict Output Schema (Sample)

See [`synthetic_rfi_sample.json`](synthetic_rfi_sample.json) for a sanitized, synthetic demonstration of how isolated channel extractions resolve into a deterministic RFI flag without probabilistic smoothing.

## Citation

Soltész, I. (2026). *Observer Loop Dynamics (v2.0)*. Zenodo. https://doi.org/10.5281/zenodo.24587681
# Observer-Loop-Dynamics-
Multi-Observer Engineering Verification Architecture &amp; Pre-Construction Audit Specification (Zenodo DOI: 10.5281/zenodo.24587681)
