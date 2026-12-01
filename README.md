# Operating Physical AI

### Building scalable operations for frontier robotics

An independent proof of work developed by Jai Chawla for the Strategy & Operations Lead opportunity at Provision Labs.

**[Explore the live application](https://jai310.github.io/Physical_AI_Strategy-/)**

## 01. The thesis

Scaling general-purpose robotics is not exclusively an engineering challenge. It is also a data, operations and unit economics challenge.

## 02. What I've built

An interactive operations prototype combining four capabilities:

| Component | Functionality |
|---|---|
| Data Quality Engine | Automated episode-level quality checks and exception identification |
| Operations Command Centre | Monitoring data quality, acceptance rates and rejection drivers |
| Unit Economics Simulator | Modelling workforce capacity, utilisation, throughput and collection costs |
| Execution Roadmap | A proposed 90-day approach to building and scaling operations |

The objective is to move beyond reporting and connect operational data to actionable business decisions.

## 03. Robotics dataset

The project includes an initial Python-based quality analysis of the publicly available LeRobot PushT benchmark.

**Source:** https://huggingface.co/datasets/lerobot/pusht

The dataset contains simulated robotic manipulation demonstrations, including observations, actions, timestamps and frame-level information.

## 04. Operational economics

The interactive simulator explores the relationship between:

- Workforce capacity
- Operator utilisation
- Data acceptance rates
- Labour costs
- Operational overhead
- Cost per usable hour of training data

The underlying principle is to maximise usable training data output without a proportional increase in operating costs.

**Usable data = Operators × Paid hours × Utilisation × Acceptance rate**

**Cost per usable hour = Total operating cost / Usable data hours**

All financial and workforce assumptions are illustrative and subject to adjustment. They do not represent Provision Labs' internal operating metrics.

## 05. Technical architecture

Public robotics dataset → Python ingestion → Automated quality validation → CSV/JSON outputs → Interactive operations interface → Business recommendations

### Technology stack

- Python
- Pandas
- NumPy
- PyArrow
- Hugging Face
- HTML, CSS and JavaScript
- GitHub Pages

The application uses a lightweight static architecture to minimise infrastructure requirements and deployment complexity.

## 06. Repository structure

| File | Description |
|---|---|
| index.html | Interactive application and operations prototype |
| robotics_qc_results.csv | Episode-level quality results |
| robotics_qc_results.json | Structured quality results for application integration |
| README.md | Project documentation |

## 08. About me

I'm a Senior Consultant with experience across data strategy, operational transformation, AI innovation and technology-enabled product execution.

Selected accomplishments:

- Reduced quality control execution time by 50% through automation.
- Led a four-member team and coordinated with 20+ technology professionals to deliver a complex data product.
- Translated business requirements into 100+ actionable user stories.
- Developed AI-powered intelligent search and automated insights solutions that secured client acceptance.
- Received two individual excellence awards for automation and innovation.

My strength lies in taking ambiguous business problems, understanding their technical complexities and building practical, scalable solutions.
