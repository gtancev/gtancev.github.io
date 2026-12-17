---
title: Hello, I'm Georgi.
subtitle: Nice to meet you!
description: >-
  Georgi Tancev, PhD, is a chemical engineer and machine learning researcher designing
  decision-ready operating models for AI-enabled life sciences organizations.
featured_image: /images/me/1.jpg
seo:
  type: ProfilePage
redirect_from:
  - /research/
  - /research
---

## Who am I?

I received my PhD in engineering and have since worked across machine learning, reinforcement learning, lab automation, and **digital transformation in life sciences**, with a unifying interest in the conditions under which intelligent systems can operate reliably with appropriately calibrated human oversight in **regulated and high-stakes environments**. My work spans **pharmaceutical development**, **clinical research**, and **pharmaceutical manufacturing** alongside the practical application of **AI and machine learning**.

I studied chemical and bioengineering at **ETH Zurich** (BSc 2015, MSc 2017), completed an advanced degree in computer science with a major in machine intelligence at ETH Zurich (2023), and received my PhD in engineering from the **University of Portsmouth**. I have worked on process modeling and optimization and on data analytics in pharmaceutical manufacturing at **Novartis**, on medical device development and clinical data science at the **University Children's Hospital Basel**, and on measurement science and machine-learning calibration of sensor systems at the **Swiss Federal Institute of Metrology (METAS)**.

What differentiates me is a **concept-builder mentality**: I enjoy synthesizing insights across disciplines, exposing constraints early, and architecting systems that scale rather than merely optimizing what already exists. I am deeply analytical, yet equally reflective—constantly examining whether data-driven approaches truly generate insight or simply add noise, and how technology choices shape long-term capability rather than short-term output.

Colleagues describe me as curious, creative, and intellectually rigorous. I thrive in environments that value depth of thought, cross-functional collaboration, and the courage to rethink established workflows. My energy comes from turning ambiguity into clarity, and transforming promising ideas into practical, well-structured solutions.

Outside of work, I pursue travel, photography, writing, and sports—activities that mirror my inclination to explore, observe, and understand the world from multiple angles.

## Research

My work asks one question at five levels: under what conditions can intelligent systems operate reliably, with appropriately calibrated human oversight, in regulated and high-stakes environments? It started with machine-learning calibrated sensors in metrology and now spans the pharmaceutical value chain, from drug discovery and chemistry, manufacturing and controls (CMC) to manufacturing, supply and quality. Together, the five levels are the building blocks of a decision-ready operating model: trustworthy data, monitoring that notices failure, decisions that can be checked, an organization redesigned around them, and evidence that they work.

### 1. Measurement: when can a machine-made number be trusted?

Sensors calibrated with machine learning drift, are biased by the data they were calibrated on, and rarely report how uncertain they are. The same problems face soft sensors in process analytical technology (PAT) and real-time release testing.

- **[Reliable Air Quality Monitoring with Low-Cost Gas Sensor Systems in Smart Cities](https://researchportal.port.ac.uk/en/studentTheses/reliable-air-quality-monitoring-with-low-cost-gas-sensor-systems-).** PhD thesis, University of Portsmouth, 2023.
- **[Efficient and Automated Generation of Orthogonal Atmospheres for the Characterization of Low-Cost Gas Sensor Systems](https://doi.org/10.1109/TIM.2022.3198747).** *IEEE Transactions on Instrumentation and Measurement*, 2022. An automated, SI-traceable test rig that uses fractional factorial designs to calibrate sensor arrays efficiently.
- **[The Relocation Problem of Field Calibrated Low-Cost Sensor Systems in Air Quality Monitoring: A Sampling Bias](https://doi.org/10.3390/s20216198).** *Sensors*, 2020. Traces the loss of accuracy after relocation to non-representative calibration data.
- **[Standardization Procedures for Real-Time Breath Analysis by Secondary Electrospray Ionization High-Resolution Mass Spectrometry](https://doi.org/10.1007/s00216-019-01764-8).** *Analytical and Bioanalytical Chemistry*, 2019.

### 2. Monitoring: when does a system notice that it no longer works?

Autonomous operation requires systems that detect drift and out-of-distribution inputs themselves. These papers ask how a model can flag inputs it was never calibrated for, and when unsupervised anomaly detection can detect degradation, and when it provably cannot.

- **[When Is Unsupervised Anomaly Detection Reliable Under Degradation? A Region-Based Theory of Detectability for Industrial Monitoring](https://www.researchgate.net/publication/418833208_When_Is_Unsupervised_Anomaly_Detection_Reliable_Under_Degradation_A_Region-Based_Theory_of_Detectability_for_Industrial_Monitoring).** Preprint, 2026. An algorithm-independent theory of when anomaly detectors can tell degradation of a measurement chain apart from admissible changes in operating conditions, and when no method can.
- **[Variational Bayesian Calibration of Low-Cost Gas Sensor Systems in Air Quality Monitoring](https://doi.org/10.1016/j.measen.2021.100365).** *Measurement: Sensors*, 2022. Bayesian calibration that flags inputs outside the calibrated range through rising predictive uncertainty.
- **[Relevance of Drift Components and Unit-to-Unit Variability in the Predictive Maintenance of Low-Cost Electrochemical Sensor Systems](https://doi.org/10.3390/s21093298).** *Sensors*, 2021. Predictive maintenance from calibration data alone, and the drift patterns under which it fails.

### 3. Decision: when can a machine decide?

Where a decision problem can be stated precisely, an explicit model whose output can be checked should decide. Where it cannot, the failure modes of the model define how far it can be trusted.

- **[KairOS: Constraint-Based Decision Automation with Independent Plan Checking for Aseptic Fill-Finish Scheduling](https://www.researchgate.net/publication/418728186_KairOS_Constraint-Based_Decision_Automation_with_Independent_Plan_Checking_for_Aseptic_Fill-Finish_Scheduling).** Preprint, 2026. An open-source scheduler for aseptic fill-finish manufacturing: a constraint-programming model plans from thawing to packaging with validated hold times as hard constraints, an independent rule check tests every plan, and a planner approves and signs it. Code on [GitHub](https://github.com/gtancev/KairOS).
- **[Governing Large Language Models in Regulated Pharmaceutical Environments: A Risk Engineering Framework](https://www.researchgate.net/publication/404873511_Governing_Large_Language_Models_in_Regulated_Pharmaceutical_Environments_A_Risk_Engineering_Framework).** Preprint, 2026. A failure taxonomy for LLMs, retrieval-augmented generation and agents in GxP workflows, separating failure modes that engineering can reduce from those it cannot.
- **[Crystallization Process Design by Proximal Policy Optimization](https://doi.org/10.36227/techrxiv.170792884.44909118/v3).** Preprint, 2024. Deep reinforcement learning finds cooling strategies for batch crystallization that produce larger particles than linear cooling profiles. Code on [GitHub](https://github.com/gtancev/chemRL).
- **[Stochastic Online Calibration of Low-Cost Gas Sensor Networks with Mobile References](https://doi.org/10.1109/access.2022.3145945).** *IEEE Access*, 2022. Continuous recalibration of sensor networks from encounters with mobile reference instruments.
- **[Towards a Digital Twin for Air Quality Monitoring Networks in Smart Cities](https://doi.org/10.1109/ISC255366.2022.9921782).** IEEE International Smart Cities Conference, 2022. A theoretical proposal to merge low-cost sensor networks and atmospheric pollution models into a single measurement instrument, in which sensors and model inform each other to keep the network traceable.
- **[Identifying Key Predictors of Mortality in Young Patients on Chronic Haemodialysis: A Machine Learning Approach](https://doi.org/10.1093/ndt/gfaa128).** *Nephrology Dialysis Transplantation*, 2021.
- **[Sequential Recalibration of Wireless Sensor Networks with (Stochastic) Gradient Descent and Mobile References](https://doi.org/10.1016/j.measen.2021.100115).** *Measurement: Sensors*, 2021. Recalibration as an automated, repeated decision, made by gradient descent whenever a sensor meets a reference.

### 4. Organization: how does value arise when decisions are delegated?

AI is a general-purpose technology. As with electrification and computing, its value appears when operating models are redesigned around it, not when it is inserted into existing ones.

- **[Artificial Intelligence as a General Purpose Technology: The Case of the Pharmaceutical Industry](https://www.researchgate.net/publication/405192948_Artificial_Intelligence_as_a_General_Purpose_Technology_The_Case_of_the_Pharmaceutical_Industry).** Preprint, 2026. The synthesis of this research programme: why, as with electrification, the productivity gains of AI in pharma depend on redesigning the organization around it.
- **[Information-Proportional Attention: An Artificial Intelligence Strategy for the Pharmaceutical Value Chain](https://www.researchgate.net/publication/410878751_Information-Proportional_Attention_An_Artificial_Intelligence_Strategy_for_the_Pharmaceutical_Value_Chain).** Preprint, 2026. How AI changes the economics of information coordination across pharmacovigilance, manufacturing and quality control, supply chain planning, regulatory affairs, clinical operations and quality management, with 49 AI applications assessed for deployment readiness and a sequenced investment programme.
- **[From Adoption to Transformation: A Framework for AI-Driven Operating Model Redesign in the Pharmaceutical Industry](https://www.researchgate.net/publication/404051396_From_Adoption_to_Transformation_A_Framework_for_AI-Driven_Operating_Model_Redesign_in_the_Pharmaceutical_Industry).** Preprint, 2026. The Transformation Sequence (reduce, standardize, digitize, automate, augment, govern) and the move from validation to delegation.
- **[Cumulative Intelligence: Why Artificial Intelligence in Chemistry, Manufacturing, and Controls Must Be a Knowledge Architecture and Not a Tool](https://www.researchgate.net/publication/404371839_Cumulative_Intelligence_Why_Artificial_Intelligence_in_Chemistry_Manufacturing_and_Controls_Must_Be_a_Knowledge_Architecture_and_Not_a_Tool).** Preprint, 2026. A blueprint for making CMC development cumulative: capture, structure, connect, predict.
- **[Performance Measurement of AI-Enabled Knowledge Architectures in Regulated Industries](https://www.researchgate.net/publication/404414233_Performance_Measurement_of_AI-Enabled_Knowledge_Architectures_in_Regulated_Industries).** Preprint, 2026. Seventeen indicators derived from the audit trail that regulated organizations already keep.

### 5. Evidence: does the claimed performance hold up?

A performance claim is only as good as the reference it is checked against: a traceable laboratory standard for a sensor, an industry benchmark for a drug candidate.

- **[What "AI-Discovered" Means in the Clinic: An Audit of 107 AI-Derived Drug Candidates](https://www.researchgate.net/publication/417809139_What_AI-Discovered_Means_in_the_Clinic_An_Audit_of_107_AI-Derived_Drug_Candidates).** *AI Chemistry*, 2026 (accepted). A reconstruction and three-year follow-up of the first published cohort of AI-derived molecules, with proposed minimum reporting items for a clinical benchmark.
- **[Traceable PM2.5 and PM10 Calibration of Low-Cost Sensors with Ambient-Like Aerosols Generated in the Laboratory](https://doi.org/10.3390/app11199014).** *Applied Sciences*, 2021. Tests low-cost particulate-matter sensors against traceable references, using ambient-like aerosols generated in the laboratory.

## Writing

I write about AI in the pharmaceutical industry in my LinkedIn newsletter, [*Pharmaceuticals Rewired*](https://www.linkedin.com/newsletters/pharmaceuticals-rewired-7465475701672943616): how it changes development, manufacturing and quality, and what the evidence shows.
