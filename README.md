# AuthStream

**Secure and Adaptive Authentication Monitoring**

Cybersecurity · Machine Learning · Data Streams

**[Explore the research overview →](https://nikytresca-pixel.github.io/authstream-overview/)**

---

## When the way we log in changes, what looks suspicious?

As authentication methods evolve, legitimate login behavior
can become increasingly unfamiliar to existing anomaly
detection models.

The transition from traditional passwords to multi-factor
authentication, single sign-on and passkeys raises an
important question.

**How can security monitoring systems distinguish legitimate
behavioral changes from potentially suspicious activity?**

AuthStream is an experimental research prototype developed
to investigate this question through controlled machine
learning experiments on synthetic authentication event streams.

## Research objectives

The project investigates three complementary research areas.

| Research area | Objective |
|---|---|
| Authentication policy changes | Understand how evolving authentication methods affect static anomaly detection. |
| Behavioral feature engineering | Investigate how historical user information influences detection performance. |
| Adaptive detection | Explore strategies to reduce false alarms while preserving anomaly detection effectiveness. |

## Experimental approach

The current prototype combines synthetic event generation,
behavioral feature engineering and chronological machine
learning evaluation.

### 01 — Authentication policy changes

I developed a synthetic authentication event generator
to compare matched login streams under different
authentication policies.

One scenario maintains a stable authentication policy.
The other progressively changes the distribution of
authentication methods.

The experiment evaluates how a static Isolation Forest
detector responds to these changes.

### 02 — Behavioral feature ablation

The second experiment investigates the contribution
of cumulative behavioral features.

| Behavioral signal | Information represented |
|---|---|
| Historical login count | Previous authentication attempts |
| Historical failure count | Previous unsuccessful login attempts |
| Distinct IP count | Previously observed IP addresses |

These features are removed individually and collectively
to investigate their contribution to detection performance.

The evaluation considers both false alarms and missed
anomalies.

A reduction in the number of alerts alone may conceal
a deterioration in anomaly detection effectiveness.

## Next research question

> Could counting recent failed logins within a moving time
> window reduce false alarms while preserving the ability
> to detect unusual activity?

Future research directions include temporal feature
representations, personalized behavioral profiles and
adaptive anomaly detection strategies.

## Technologies and methods

| Area | Technologies and methods |
|---|---|
| Programming | Python |
| Data processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, Isolation Forest |
| Visualization | Matplotlib |
| Software validation | Pytest |
| Experimental design | Paired experiments, feature ablation, chronological evaluation |
| Version control | Git, GitHub |

## Research status

| Research activity | Status |
|---|---|
| Synthetic authentication event generation | Completed |
| Static anomaly detection baseline | Completed |
| Authentication policy experiments | Exploratory evaluation completed |
| Cumulative feature ablation | Exploratory evaluation completed |
| Window-based behavioral features | Planned |
| Personalized temporal features | Planned |
| Adaptive anomaly detection | Planned |
| Continuous stream processing | Potential extension |

## Scope and limitations

The current prototype uses synthetic authentication
events and offline chronological evaluation.

The preliminary experiments investigate controlled
distribution shifts.

Further validation is required to assess generalization
to real-world authentication events.

## Project availability

This repository provides a public overview of an ongoing
academic research project.

The implementation, detailed experimental results and
research documentation remain private during the current
research phase.

**[View the interactive research overview →](https://nikytresca-pixel.github.io/authstream-overview/)**

---

## Author

**Nicole Tresca**

MSc student in Digital Transformation Management
at the University of Bologna.

Currently studying at the University of Bamberg
through the Erasmus+ programme.

[GitHub](https://github.com/nikytresca-pixel) ·
[LinkedIn](https://www.linkedin.com/in/nicole-tresca-7a22b329a)
