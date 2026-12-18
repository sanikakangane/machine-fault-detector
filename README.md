# 🏭 Machine Fault Detector
### Anomaly Detection for a Factory

**A Conceptual Machine Learning Case Study | Case Study No. 45**

Understand unusual machine behaviour, identify potential anomalies and support smarter industrial maintenance decisions.

---

## 📌 Project Overview

**Machine Fault Detector** is a conceptual Machine Learning solution designed to explore how anomaly detection can help identify unusual behaviour in industrial machines.

Factories rely on machines such as motors, pumps, fans and conveyors. Unexpected machine behaviour can interrupt production and lead to maintenance challenges.

This case study proposes an anomaly detection approach that examines three important sensor signals:

- **Vibration** – Helps identify unusual mechanical behaviour.
- **Temperature** – Helps monitor abnormal heating patterns.
- **Electrical Current** – Helps understand changes in motor load and electrical behaviour.

The proposed solution focuses on understanding normal machine behaviour and identifying readings that differ significantly from expected patterns.

Instead of relying entirely on historical failure records, anomaly detection provides a way to investigate unusual behaviour even when labelled fault examples are limited.

> **Project Scope:** This is a conceptual solution-design case study. No dataset was collected, no programming was performed, and no Machine Learning model was trained or implemented.

---

## 🎯 Problem Statement

Industrial machines may develop unusual operating conditions before a problem is identified.

However, detecting these conditions can be challenging because:

- Machine failures are relatively rare.
- Historical fault records may be incomplete.
- Reliable labelled fault examples may not be available.
- Different machines have different normal operating behaviours.
- Changes in operating conditions can affect sensor readings.

Traditional supervised classification approaches may struggle when there are insufficient labelled examples of machine failures.

### Proposed Solution

Explore anomaly detection techniques that establish normal operating behaviour and identify unusual sensor readings for further investigation by maintenance engineers.

---

## 🎯 Project Objectives

1. **Understand Sensor Data:** Identify important machine signals such as vibration, temperature and electrical current.

2. **Establish Normal Behaviour:** Understand why machine-specific and operating-state-aware baselines are important.

3. **Explore Detection Techniques:** Study and compare statistical thresholding, K-Nearest Neighbours (KNN) and Local Outlier Factor (LOF).

4. **Plan Evaluation:** Identify ways to evaluate the proposed approach when fault labels are limited.

5. **Support Maintenance Decisions:** Develop a conceptual alert and engineer-investigation workflow.

6. **Consider Reliability:** Understand false alarms, missed anomalies, sensor faults and changing operating conditions.

---

## 📡 Sensor Parameters

The proposed approach considers three primary sensor signals.

| Sensor Parameter | Purpose |
|---|---|
| Vibration | Identifies unusual mechanical behaviour such as imbalance, misalignment and bearing wear. |
| Temperature | Monitors abnormal heating related to friction, lubrication, cooling or load. |
| Electrical Current | Helps identify changes in motor load and electrical behaviour. |

### Why Combine These Signals?

A single sensor reading may not provide enough information to understand a machine's condition.

For example:
- Increased vibration and increased current together may indicate a heavier machine load.
- Increased vibration under a steady load may deserve further investigation.
- Temperature changes can provide additional context.

Considering multiple signals together can provide a more meaningful understanding of machine behaviour.

---

## 🧠 Machine Learning Approaches

The case study explores three anomaly detection approaches.

### 1. Statistical Thresholding

Statistical thresholding identifies readings that deviate significantly from expected statistical behaviour.

It can use the Z-score:

\[
z = \frac{x-\mu}{\sigma}
\]

Where:

- `x` = Observed reading
- `μ` = Mean of the reference readings
- `σ` = Standard deviation

**Advantages:**
- Simple to understand.
- Computationally inexpensive.
- Easy to interpret.

**Limitations:**
- Can be affected by unusual values in historical data.
- Depends on statistical assumptions.
- Individual thresholds may not capture complex relationships between sensors.

Median and Median Absolute Deviation (MAD) can provide more robust alternatives.

### 2. K-Nearest Neighbours (KNN)

KNN-based anomaly detection examines the distance between a new observation and its nearest normal reference observations.

A large distance to the kth nearest neighbour may indicate unusual behaviour.

**Advantages:**
- Can consider multiple sensor features.
- Intuitive distance-based approach.
- Useful for comparing observations with normal reference patterns.

**Limitations:**
- Requires feature scaling.
- Performance depends on the choice of neighbours.
- High-dimensional data can make distance comparisons less meaningful.
- Contaminated reference data can affect results.

### 3. Local Outlier Factor (LOF)

LOF identifies unusual observations by comparing their local density with the density of their neighbouring observations.

A score near 1 generally indicates similar local density, while a score clearly above 1 can indicate a point in a less dense region.

**Advantages:**
- Considers local data structure.
- Can identify observations in relatively sparse regions.
- Can handle clusters with different densities.

**Limitations:**
- Sensitive to the choice of neighbour count.
- Requires appropriate feature scaling.
- Results depend on the quality of reference data.

> **Important:** These approaches are proposed candidates for evaluation. No model was trained, and no experimental performance comparison or winning model is claimed.

---

## ⚙️ Proposed System Workflow

The conceptual workflow consists of five stages:

**1. Sensor Readings**

Collect or receive vibration, temperature and electrical current measurements.

**2. Normal Baseline**

Compare readings with the relevant machine-specific and operating-state baseline.

**3. Anomaly Scoring**

Estimate how unusual the observed behaviour is using a selected detection approach.

**4. Engineer Investigation**

An engineer examines the machine, sensor health and operating conditions.

**5. Maintenance Decision**

Record the investigation outcome and decide whether maintenance action is required.

### Workflow Summary

`Sensor Readings → Normal Baseline → Anomaly Score → Engineer Investigation → Maintenance Decision`

The anomaly score is an indication for investigation, not a confirmed machine diagnosis.

---

## 📊 Illustrative Example

The following example demonstrates how vibration readings may be compared with operating-state baselines.

| Operating State | Baseline | Illustrative Upper Band |
|---|---:|---:|
| Idle | 1.9 mm/s | 2.7 mm/s |
| Part Load | 2.7 mm/s | 3.5 mm/s |
| Full Load | 3.3 mm/s | 4.1 mm/s |

**Example observation:**

- Operating state: Full Load
- Observed vibration: 4.4 mm/s
- Illustrative upper band: 4.1 mm/s
- Difference: 0.3 mm/s above the upper band

**Interpretation:** The observation is outside the illustrative upper band and should be flagged for engineer review.

It does not confirm that the machine has failed.

> ⚠️ All numerical values in this example are invented for explanation. They are not actual factory measurements or validated operating thresholds.

---

## ⚖️ Model Comparison Strategy

The proposed evaluation follows three stages.

| Stage | Approach | Purpose |
|---|---|---|
| Stage A | Statistical Thresholding | Establish a transparent starting benchmark. |
| Stage B | KNN and LOF | Compare multivariate anomaly detection approaches using scaled features and reviewed reference data. |
| Stage C | Shadow Trial | Record anomaly scores without automatic action while engineers review the alerts. |

The comparison considers:

- Interpretability
- Multivariate capability
- Sensitivity to feature scaling
- Computational cost
- Sensitivity to contaminated historical data
- Handling of different operating states
- Operational suitability

No numerical performance ranking is provided because no dataset or experimental results are available.

---

## 📈 Proposed Evaluation Plan

The proposed system can be evaluated using:

- **Known-Failure Review:** Check whether documented historical failures would have been flagged.
- **Expert Review:** Ask maintenance engineers to assess unusual observations.
- **Alert Burden:** Monitor the number of alerts generated per machine over time.
- **False-Alarm Analysis:** Identify alerts that engineers consider non-actionable.
- **Missed-Anomaly Check:** Review documented problems that did not generate alerts.
- **Lead-Time Assessment:** Examine the time between an alert and a confirmed event when reliable timestamps exist.
- **Precision and Recall:** Calculate these metrics only when reliable and consistently defined labels are available.

This is a proposed evaluation plan, not a report of actual experimental results.

---

## 🚨 Proposed Alert Levels

The conceptual solution defines three alert categories.

| Alert Level | Description | Proposed Action |
|---|---|---|
| 🟢 Normal | Readings remain within the relevant operating-state range. | Log and monitor. |
| 🟡 Warning | An unusual reading or short-duration deviation is detected. | Engineer reviews the observation and checks sensor health and operating conditions. |
| 🔴 Critical | Sustained or multiple unusual signals are observed. | Prompt inspection and notification of the maintenance planner. |

Alert limits must be established using commissioning data and expert review.

Any decision to stop a machine remains with the responsible engineer.

---

## 🔍 Risks and Considerations

A reliable anomaly detection approach must consider several challenges.

| Risk | Consideration |
|---|---|
| Sensor Faults | Loose mounting, sensor drift and faulty measurements may appear as anomalies. |
| Changing Operating Conditions | Changes in load, speed or production conditions can affect normal behaviour. |
| False Alarms | Excessive unnecessary alerts may reduce engineer trust. |
| Missed Anomalies | Genuine problems may not generate an alert. |

### Engineer Feedback Loop

`Engineer Verdict → Label Store → Re-baseline and Re-evaluate → Updated Alert Tiers`

Engineer feedback can help create a more reliable record of machine behaviour and support future evaluation.

---

## ⚠️ Project Limitations

This project is limited to conceptual analysis and solution design.

- No dataset was supplied or collected.
- No real factory measurements were used.
- No programming or software implementation was performed.
- No Machine Learning model was trained.
- No actual predictions were generated.
- No accuracy, precision, recall or F1-score results are available.
- Proposed alert levels and illustrative thresholds have not been validated in a factory environment.

The proposed approaches would require suitable operational data, engineering review and testing before real-world deployment.

---

## 🏁 Conclusion

Machine Fault Detector demonstrates how anomaly detection can be explored as an approach to identifying unusual industrial machine behaviour when reliable fault labels are limited.

By considering vibration, temperature and electrical current together, the proposed solution establishes a conceptual framework for understanding machine behaviour.

Statistical thresholding, KNN and LOF provide three different approaches worth evaluating. Machine-specific baselines, operating conditions, engineer investigation and feedback are important considerations throughout the proposed workflow.

The central idea is simple:

**An anomaly is a prompt to investigate — not a confirmed failure.**

---

## 📚 References

1. Breunig, M. M., Kriegel, H. P., Ng, R. T., & Sander, J. (2000). *LOF: Identifying Density-Based Local Outliers.* ACM SIGMOD, 93–104.
2. Chandola, V., Banerjee, A., & Kumar, V. (2009). *Anomaly Detection: A Survey.* ACM Computing Surveys, 41(3), Article 15.
3. Ramaswamy, S., Rastogi, R., & Shim, K. (2000). *Efficient Algorithms for Mining Outliers from Large Data Sets.* ACM SIGMOD.
4. Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). *Isolation Forest.* IEEE International Conference on Data Mining, 413–422.
5. ISO 20816-1:2016. *Mechanical Vibration — Measurement and Evaluation of Machine Vibration — Part 1: General Guidelines.*

---

## 👩‍🎓 Project Details

| Field | Details |
|---|---|
| Project Name | Machine Fault Detector |
| Project Type | Conceptual Machine Learning Case Study |
| Case Study Number | 45 |
| Student Name | Sanika Kangane |
| Roll Number | 150096725211 |
| Subject | Machine Learning Fundamentals |
| Class | Larry Page |
| Semester | III |
| Institution | ITM Skills University |
| Academic Year | 2025–29 |
| Submission Date | 18 December 2026 |

---

**Developed as an academic case study for Machine Learning Fundamentals.**

*ITM Skills University · Semester III*
