# CENG 407 Final Project Report

**GPS-Denied UAV Visual Geo-Localization and Autonomous Map Matching System**  
Çankaya University · Faculty of Engineering · Department of Computer Engineering  
**Advisor:** Asst. Prof. Dr. Faris Serdar Taşel · **Date:** December 2026

> [Download CENG 407 Report (PDF, 74 pages)](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-GPS-Denied-UAV-Visual-Geo-Localization-and-Autonomous-Map-Matching-System/files/CENG407_Final_Report.pdf)  
> [View CENG 407 Project Report Appendix](Project-Report-Appendix) · [Download Appendix (PDF)](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-GPS-Denied-UAV-Visual-Geo-Localization-and-Autonomous-Map-Matching-System/files/CENG407_408_Project_Report_Appendix_filled.pdf)

---

## Project Team

| Name | Student ID |
| --- | --- |
| Ali Burak Karalı | 202211037 |
| Ediz Taha Aslan | 202311014 |
| Emir Kaan Ertuğrul | 202211024 |
| Gönenç Narin | 202311056 |
| Yasin Vardar | 202311082 |

---

## Abstract

Unmanned aerial vehicles lose their position when satellite navigation is jammed, spoofed or unavailable. This project estimates that position from images alone. Frames from a downward-looking camera are matched to a georeferenced map at the ground control station, which returns position, heading, altitude and a confidence score, and withholds the position when the match is not convincing.

The system works from coarse to fine and uses only pre-trained models. DINOv2 features select map tiles near the last reliable position, SuperPoint and LightGlue re-rank them, and RoMa matches the best three densely. A similarity transform then gives the four pose values. Split conformal prediction is implemented to turn the confidence score into a 90% error radius. A simulator adds noise, packet loss and outages, and a web interface shows the results and compares methods on identical frames.

This report covers the first of two semesters. It presents the literature comparison, the requirements, the design, the implementation and first comparative trials on aerial images of one city, with a map from 2021 and frames from 2024. On these frames the cascade located **30 of 30 frames within 5 m** at a search radius of 250 m, with a median error below 0.1 m, compared with 29 of 30 for a re-implementation of the published baseline WildNav and 3 of 30 for SIFT.

These trials show that the complete chain works on real imagery. They are not the final evaluation: the main UAV dataset is still incomplete at the time of writing, and the error radius is not yet calibrated. CENG 408 will build on this platform with better algorithms, a calibrated pipeline and full benchmarks on real UAV flights.

**Keywords:** visual geo-localization, GNSS-denied navigation, unmanned aerial vehicles, image matching, foundation models, conformal prediction, ground control station.

---

## Report Contents

| Section | Title | Page |
| --- | --- | ---: |
| — | Abstract | ii |
| — | Abbreviations | v |
| **1** | **Introduction** (Problem, Aim & Objectives, Hypotheses, Scope, Contributions) | 1 |
| **2** | **Work Plan and Progress** (Work Packages, Planned vs. Achieved, Process, Milestones, Risks) | 5 |
| **3** | **Literature Review and Comparison** (Foundation Models, Localization Systems, Matchers, Datasets) | 10 |
| **4** | **Software Requirements Specification** (Use Cases, Functional & Non-Functional Requirements) | 16 |
| **5** | **Software Design Description** (Architecture, Stages 1–5, RF Link Simulation, UML & Interface Design) | 23 |
| **6** | **Comparative Experiments** (Bern 2021 vs. 2024 Trials, Descriptor & Complete-Method Benchmarks, Noise & Runtime) | 48 |
| **7** | **Verification and Quality** (580 Automated Test Cases, 90% Branch Coverage, Baseline Verification, CI) | 54 |
| **8** | **Limitations and the Plan for CENG 408** (Known Limitations, Ordered CENG 408 Roadmap) | 57 |
| **9** | **Conclusion** | 61 |
| — | **References** (36 Citations) | 62 |
| **A** | **Appendix A: Project Report Supplement Form** | 65 |
