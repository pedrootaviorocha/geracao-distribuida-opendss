<div align="center">

# ⚡ Optimal Distributed Generation Allocation

### Whale Optimization Algorithm Applied to Medium-Voltage Distribution Networks Under Load Uncertainty

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenDSS](https://img.shields.io/badge/OpenDSS-00599C?style=for-the-badge)
![Optimization](https://img.shields.io/badge/Optimization-WOA-00897B?style=for-the-badge)
![Power Systems](https://img.shields.io/badge/Power_Systems-IEEE_123_Bus-F59E0B?style=for-the-badge)
![Research](https://img.shields.io/badge/Research-Published-2EA44F?style=for-the-badge)

**Electrical Engineering • Computational Intelligence • Power Systems • Scientific Computing**

[Overview](#overview) •
[Publications](#scientific-publications) •
[Methodology](#methodology) •
[Results](#research-results) •
[Installation](#installation) •
[Citation](#citation)

</div>

---

## Overview

Where should a distributed generation unit be connected to minimize electrical losses when consumer demand is uncertain?

This project investigates the optimal placement of distributed generation (DG) in medium-voltage electrical distribution networks using the Whale Optimization Algorithm (WOA), Python and OpenDSS.

The research evaluates the IEEE 123-bus distribution system under multiple load scenarios to identify suitable connection points for distributed generation while considering electrical losses and voltage constraints.

The project combines electrical engineering, mathematical optimization, probabilistic modeling and computational simulation to support decision-making in power distribution planning.

### Research Highlights

| Metric | Published Result |
|:---|:---:|
| Distribution network | IEEE 123-Bus |
| Load scenarios | 243 |
| Distributed generation capacity | 200 kW |
| Most frequently selected bus | **77** |
| Reported selection probability | **99.98%** |
| Power loss reduction in scenario #1 | **29.36%** |
| Power loss reduction in scenario #234 | **26.93%** |
| Scientific publications | **2** |

> The numerical results presented above originate from the published research. See the reproducibility section for differences between the publications and the current implementation.

---

## Scientific Publications

This repository is associated with two scientific publications addressing distributed generation allocation under uncertain load conditions.

### 🇬🇧 International Publication

#### Optimal Allocation of Medium-Voltage Distributed Generation under Uncertain Load Conditions

**Author:** Pedro Otávio Santana da Rocha

**Journal:** London Journal of Computer Science and Technology

**Publication:** Online First, 2026

**Research Area:** Big Data, Cloud and Database Engineering

**DOI:** `10.34257/LJRCST233175UK`

[![DOI](https://img.shields.io/badge/DOI-10.34257%2FLJRCST233175UK-0056B3?style=flat-square)](https://doi.org/10.34257/LJRCST233175UK)
[![Read Article](https://img.shields.io/badge/Read_Article-English-2EA44F?style=flat-square)](https://journalspress.com/optimal-dg-allocation-under-uncertain-loads/)

---

### 🇧🇷 Brazilian Publication

#### Alocação ótima de unidades de geração distribuída em redes de distribuição de energia elétrica de média tensão com cargas sob incerteza

**Authors:** Pedro Otávio Santana da Rocha and Clainer Bravin Donadel

**Journal:** Revista Produção Online

**Volume:** 25, Issue 4

**Publication Year:** 2026

**Institution:** Federal Institute of Espírito Santo (IFES)

**DOI:** `10.14488/1676-1901.v25i4.5394`

[![DOI](https://img.shields.io/badge/DOI-10.14488%2F1676--1901.v25i4.5394-0056B3?style=flat-square)](https://doi.org/10.14488/1676-1901.v25i4.5394)
[![Read Article](https://img.shields.io/badge/Read_Article-Portuguese-2EA44F?style=flat-square)](https://www.producaoonline.org.br/rpo/article/view/5394)
[![PDF](https://img.shields.io/badge/Download-PDF-DC2626?style=flat-square)](https://www.producaoonline.org.br/rpo/article/download/5394/2576/18694)

---

## Problem Statement

The increasing integration of distributed energy resources introduces new challenges into electrical distribution networks.

Consumer demand variability, voltage fluctuations and network operating constraints make the selection of an appropriate connection point a complex optimization problem.

An unsuitable allocation of distributed generation may increase electrical losses, create voltage violations or reduce network efficiency.

This research investigates how a nature-inspired optimization algorithm can support the allocation of distributed generation across different operating conditions.

### Main Objectives

- Minimize active power losses.
- Evaluate voltage profiles throughout the distribution network.
- Model uncertainty in consumer demand.
- Identify suitable connection points for distributed generation.
- Assess the consistency of the selected bus across operating scenarios.
- Evaluate the computational performance of the optimization algorithm.

---

## Technologies and Tools

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenDSS](https://img.shields.io/badge/OpenDSS-004B87?style=for-the-badge)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

| Technology | Application |
|:---|:---|
| Python | Optimization algorithm and simulation control |
| OpenDSS | Electrical distribution system modeling and power flow |
| py-dss-interface | Communication between Python and OpenDSS |
| Matplotlib | Graphical visualization of simulation results |
| Whale Optimization Algorithm | Metaheuristic optimization |
| Lognormal distribution | Load uncertainty modeling in the published research |
| IEEE 123-Bus | Benchmark distribution network |

---

## Methodology

The research methodology combines probabilistic load modeling, electrical power flow calculations and metaheuristic optimization.

### 1. Electrical Network Modeling

The IEEE 123-bus distribution feeder is modeled in OpenDSS.

The benchmark includes multiple electrical components and operating characteristics.

- Three-phase and single-phase loads.
- Distribution lines.
- Voltage regulators.
- Transformers.
- Unbalanced operating conditions.
- Reactive power compensation.

### 2. Load Uncertainty Modeling

The published research uses a lognormal probability distribution to represent variations in electrical demand.

Five loads are selected for uncertainty modeling, each with three possible active power values.

| Load | Level 1 (kW) | Level 2 (kW) | Level 3 (kW) |
|:---:|---:|---:|---:|
| S47 | 102.83 | 144.71 | 164.46 |
| S48 | 111.96 | 216.83 | 287.73 |
| S64B | 42.28 | 47.77 | 71.51 |
| S66C | 72.39 | 89.65 | 39.06 |
| S76A | 92.14 | 120.35 | 146.91 |

The total number of operating scenarios is calculated through the Cartesian product of the available load levels.

$$
N_{\mathrm{scenarios}} = 3^5 = 243
$$

The current implementation uses predefined load values and preserves the original reactive-to-active power ratio of each selected load.

### 3. Distributed Generation Modeling

A three-phase distributed generation unit is introduced into the distribution network.

| Parameter | Value |
|:---|:---:|
| Active power | 200 kW |
| Number of phases | 3 |
| Generator voltage setting | 2.4 kV |
| Power factor | 1.0 |
| Optimization variable | Connection bus |

### 4. Optimization Process

For each operating scenario, the algorithm evaluates candidate buses through successive OpenDSS power flow simulations.

The search identifies a feasible connection point with the lowest active power loss found during the optimization process.

---

## System Workflow

```mermaid
flowchart TD
    A["Load IEEE 123-Bus Model"] --> B["Identify Eligible Buses"]
    B --> C["Generate 243 Load Scenarios"]
    C --> D["Select Load Scenario"]
    D --> E["Calculate Base Case Without DG"]
    E --> F["Initialize WOA Population"]
    F --> G["Allocate DG to Candidate Bus"]
    G --> H["Run OpenDSS Power Flow"]
    H --> I{"Voltage Constraints Satisfied?"}
    I -->|Yes| J["Evaluate Active Power Losses"]
    I -->|No| K["Reject Candidate"]
    J --> L["Update Best Solution"]
    K --> M["Update Search Positions"]
    L --> M
    M --> N{"Maximum Iterations Reached?"}
    N -->|No| G
    N -->|Yes| O["Record Scenario Result"]
    O --> P{"More Load Scenarios?"}
    P -->|Yes| D
    P -->|No| Q["Aggregate and Visualize Results"]
```

---

## Mathematical Formulation

### Active Power Loss Minimization

The primary optimization objective implemented in this repository is the minimization of active power losses in the electrical distribution network.

$$
\min_{b \in \mathcal{B}} P_{\mathrm{loss}}(b)
$$

Where:

- $b$ represents the candidate connection bus.
- $\mathcal{B}$ represents the set of eligible buses.
- $P_{\mathrm{loss}}(b)$ represents the total active power loss calculated by OpenDSS with DG connected to bus $b$.

For a given operating scenario, the selected solution must satisfy the applicable voltage constraints.

### Voltage Constraints

$$
V_{\min} \leq V_i \leq V_{\max}
$$

Where:

- $V_i$ is the voltage magnitude at node $i$.
- $V_{\min}$ is the minimum acceptable voltage.
- $V_{\max}$ is the maximum acceptable voltage.

The published research also evaluates the Voltage Deviation Index (VDI) to assess voltage profile performance.

### Power Loss Reduction

The percentage reduction in active power losses is calculated by comparing the network before and after distributed generation allocation.

$$
R_{\mathrm{loss}} =
\frac{P_{\mathrm{base}}-P_{\mathrm{DG}}}
{P_{\mathrm{base}}}
\times 100
$$

Where:

- $P_{\mathrm{base}}$ is the active power loss without distributed generation.
- $P_{\mathrm{DG}}$ is the active power loss after distributed generation allocation.
- $R_{\mathrm{loss}}$ is the percentage reduction in active power losses.

---

## Whale Optimization Algorithm

The Whale Optimization Algorithm (WOA) is a population-based metaheuristic inspired by the bubble-net hunting behavior of humpback whales.

The algorithm balances exploration and exploitation through three main mechanisms.

### Encircling Prey

The search agents update their positions relative to the best solution identified so far.

$$
\vec{D} = |\vec{C}\cdot\vec{X}^{*}(t)-\vec{X}(t)|
$$

$$
\vec{X}(t+1)=\vec{X}^{*}(t)-\vec{A}\cdot\vec{D}
$$

### Exploration

Search agents move relative to randomly selected candidates to explore different regions of the search space.

$$
\vec{D}=|\vec{C}\cdot\vec{X}_{rand}-\vec{X}|
$$

$$
\vec{X}(t+1)=\vec{X}_{rand}-\vec{A}\cdot\vec{D}
$$

### Spiral Position Update

The algorithm simulates a spiral movement around the current best solution.

$$
\vec{X}(t+1)=
\vec{D}'e^{bl}\cos(2\pi l)+\vec{X}^{*}(t)
$$

### Discrete Implementation

Electrical buses represent discrete connection points. The continuous positions generated by WOA are therefore mapped to the nearest eligible bus identifier.

The implementation also caches previously evaluated candidate buses within each load scenario to reduce redundant power flow calculations.

### Default Optimization Parameters

| Parameter | Value |
|:---|:---:|
| Population size | 10 |
| Maximum iterations | 100 |
| Decision variables | 1 |
| Load scenarios | 243 |
| Random seed | 0 |
| Search space | Eligible distribution buses |
| Objective | Active power loss minimization |

---

## Research Results

The following results are reported in the scientific publications associated with this project.

### Optimal Bus Selection

The optimization process identified bus 77 as the preferred connection point across the evaluated operating conditions.

| Bus | Selected Scenarios | Reported Probability |
|:---:|---:|---:|
| **77** | **239** | **99.98%** |
| 78 | 4 | 0.02% |
| **Total** | **243** | **100.00%** |

The selection count and the reported probability represent different quantities.

Bus 77 was selected in 239 out of 243 scenarios, corresponding to an unweighted frequency of approximately 98.35%.

The publications report a selection probability of 99.98% under the probabilistic load model.

### Active Power Loss Reduction

Two operating scenarios illustrate the impact of distributed generation allocation on electrical losses.

| Scenario | Without DG | With DG | Reduction |
|:---:|---:|---:|---:|
| #1 | 88.12 kW | 62.24 kW | **29.36%** |
| #234 | 102.26 kW | 74.72 kW | **26.93%** |

### Voltage Profile Improvement

| Scenario | Minimum Voltage Without DG | Minimum Voltage With DG |
|:---:|---:|---:|
| #1 | 0.980 pu | **0.990 pu** |
| #234 | 0.975 pu | **0.983 pu** |

### Reference System Performance

| Indicator | Original System |
|:---|---:|
| Active power losses | 95.76 kW |
| Voltage Deviation Index | 1.94% |

### Main Findings

- Bus 77 remained the preferred allocation point under most evaluated load conditions.
- Distributed generation reduced active power losses in the highlighted scenarios.
- Minimum voltage levels improved after DG allocation.
- The optimization algorithm demonstrated convergence before the maximum iteration limit in the reported tests.
- Probabilistic load modeling provided additional information for distribution network planning.

---

## Repository Structure

| File | Description |
|:---|:---|
| [`otimizacao_geracao_distribuida.py`](./otimizacao_geracao_distribuida.py) | Python implementation of the optimization algorithm |
| [`123Bus_teste.zip`](./123Bus_teste.zip) | IEEE 123-bus OpenDSS model and supporting files |
| [`README.md`](./README.md) | Project documentation and scientific references |

The OpenDSS archive includes the main circuit definition and supporting electrical model files.

| Model File | Purpose |
|:---|:---|
| `IEEE123Master.dss` | Main circuit definition |
| `IEEE123Loads.DSS` | Electrical load definitions |
| `IEEE123Regulators.DSS` | Voltage regulator models |
| `BusCoords.dat` | Bus coordinates |

---

## Installation

### Prerequisites

- Windows environment for the legacy OpenDSS DLL interface.
- Python 3.
- Git.
- py-dss-interface with legacy `DSSDLL` support.
- Matplotlib for optional graphical visualization.

### 1. Download the Repository

Click **Code → Download ZIP** on the repository's main page.

Extract the downloaded archive and open a terminal inside the project directory.

Alternatively, clone the repository using the HTTPS URL available under the Code menu.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment in Windows PowerShell.

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
python -m pip install "py-dss-interface<2" matplotlib
```

> The current implementation uses the legacy `py_dss_interface.DSSDLL()` API. Newer major versions of the package may require changes to the Python implementation.

### 4. Extract the Electrical Network Model

Using Windows PowerShell:

```powershell
Expand-Archive -Path .\123Bus_teste.zip -DestinationPath .
```

Confirm that the following file is available after extraction.

```text
123Bus_teste/IEEE123Master.dss
```

---

## Usage

### Run the Optimization

```bash
python otimizacao_geracao_distribuida.py "123Bus_teste/IEEE123Master.dss"
```

### Run with Graphical Visualization

```bash
python otimizacao_geracao_distribuida.py "123Bus_teste/IEEE123Master.dss" --grafico
```

### Customize Optimization Parameters

```bash
python otimizacao_geracao_distribuida.py "123Bus_teste/IEEE123Master.dss" --iteracoes 100 --populacao 10 --semente 42 --grafico
```

### Command-Line Arguments

| Argument | Description | Default |
|:---|:---|:---:|
| `arquivo_dss` | Path to the main OpenDSS model | Required |
| `--iteracoes` | Maximum number of iterations | 100 |
| `--populacao` | Number of search agents | 10 |
| `--semente` | Random seed | 0 |
| `--grafico` | Display the bus selection chart | Disabled |

### Expected Outputs

The program reports:

- Selected bus for each successful scenario.
- Active power losses before DG allocation.
- Active power losses after DG allocation.
- Scenarios without a feasible evaluated candidate.
- Total number of selections for each bus.
- Optional bar chart showing bus selection counts.

The command-line arguments and console messages are currently written in Portuguese.

---

## Reproducibility

The current repository contains an implementation associated with the published research.

Several methodological differences should be considered when comparing simulation outputs with the scientific publications.

| Feature | Published Research | Current Implementation |
|:---|:---|:---|
| Distribution network | IEEE 123-Bus | IEEE 123-Bus |
| Optimization method | WOA | Discrete WOA |
| DG capacity | 200 kW | 200 kW |
| Load scenarios | 243 | 243 |
| Minimum voltage | 0.93 pu | 0.90 pu |
| Maximum voltage | 1.05 pu | 1.10 pu |
| Load uncertainty | Lognormal probability model | Predefined load values |
| Bus selection analysis | Frequencies and probabilities | Selection counts |
| Voltage Deviation Index | Evaluated | Not calculated explicitly |
| Random seed | Experimental configuration | Configurable |

The exact numerical reproduction of the published results requires alignment of the electrical constraints, probability calculations, model configuration and optimization parameters.

The current implementation has not yet been independently validated against every published result.

---

## Engineering Applications

The methodology explored in this project can support research and development in several areas.

- Distributed energy resource integration.
- Electrical distribution network planning.
- Renewable energy integration.
- Smart grids.
- Electrical loss minimization.
- Voltage profile analysis.
- Computational intelligence.
- Decision support under uncertainty.

---

## Future Improvements

- [ ] Implement probability-weighted scenario aggregation.
- [ ] Align voltage constraints with the published methodology.
- [ ] Implement explicit Voltage Deviation Index calculations.
- [ ] Migrate to the current py-dss-interface API.
- [ ] Export simulation results to CSV.
- [ ] Generate convergence curves automatically.
- [ ] Generate voltage profile comparison charts.
- [ ] Implement automated validation against published results.
- [ ] Compare WOA with Particle Swarm Optimization and Genetic Algorithms.
- [ ] Extend the model to multiple distributed generation units.
- [ ] Incorporate renewable generation uncertainty.

---

## Citation

If you use the methodology or published results in academic research, please cite the relevant publication.

### International Publication

```bibtex
@article{rocha2026optimal,
  author  = {Rocha, Pedro Otávio Santana da},
  title   = {Optimal Allocation of Medium-Voltage Distributed
             Generation under Uncertain Load Conditions},
  journal = {London Journal of Computer Science and Technology},
  year    = {2026},
  note    = {Online First},
  doi     = {10.34257/LJRCST233175UK},
  url     = {https://doi.org/10.34257/LJRCST233175UK}
}
```

### Brazilian Publication

```bibtex
@article{rochaDonadel2026alocacao,
  author  = {Rocha, Pedro Otávio Santana da and
             Donadel, Clainer Bravin},
  title   = {Alocação ótima de unidades de geração distribuída
             em redes de distribuição de energia elétrica
             de média tensão com cargas sob incerteza},
  journal = {Revista Produção Online},
  volume  = {25},
  number  = {4},
  year    = {2026},
  doi     = {10.14488/1676-1901.v25i4.5394},
  url     = {https://doi.org/10.14488/1676-1901.v25i4.5394}
}
```

---

## Research Authors

### Pedro Otávio Santana da Rocha

Electrical Engineer and Software Developer

Federal Institute of Espírito Santo — IFES  
Vitória, Espírito Santo, Brazil

[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--2270--3404-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0002-2270-3404)

### Clainer Bravin Donadel

Co-author of the Brazilian publication

Federal Institute of Espírito Santo — IFES  
Vitória, Espírito Santo, Brazil

[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--3310--2762-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0000-0002-3310-2762)

---

## Acknowledgments

This research was developed at the Federal Institute of Espírito Santo (IFES).

The project uses the IEEE 123-bus distribution test feeder, OpenDSS and Python-based scientific computing tools.

---

<div align="center">

**Electrical Engineering | Scientific Computing | Optimization | Power Systems**

[Back to top](#-optimal-distributed-generation-allocation)

</div>
