## Navigation
- [[Project Plan|Project-Plan]]
- [[Literature Review|Literature-Review-&-Related-Work]]
- [[Research Objectives & Hypotheses|Research-Objectives-&-Hypotheses]]
- [[Methodology / Experiment Design|Methodology-&-Experiment-Design]]
- [[Project Report Appendix|Project-Report-Appendix]]
- [[Project Team Members|Project-Team-Members]]

## CENG 407 Final Report

- [View CENG 407 Report](CENG-407-Final-Report)
- [Download CENG 407 Report (PDF)](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-GPS-Denied-UAV-Visual-Geo-Localization-and-Autonomous-Map-Matching-System/files/CENG407_Final_Report.pdf)
- [View CENG 407 Project Report Appendix](Project-Report-Appendix)
- [Download CENG 407 Project Report Appendix (PDF)](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-GPS-Denied-UAV-Visual-Geo-Localization-and-Autonomous-Map-Matching-System/files/CENG407_408_Project_Report_Appendix_filled.pdf)

# ABSTRACT

Satellite-based navigation is the most common source of positioning for Unmanned Aerial Vehicles (UAVs). However, this source cannot be relied upon during jamming or spoofing attacks, or when infrastructure is damaged by natural disasters. Inertial sensors can only bridge this gap for a short duration because measurement errors accumulate over time. Coupled with the possibility of communication link loss, the ability of the ground station to infer the vehicle's location from available imagery becomes an operational necessity.

In this study, the vehicle's horizontal position on the map, heading angle, and altitude above ground will be estimated along with the reliability of the estimation from daytime frames captured by a downward-looking (nadir) RGB camera. Image analysis will be conducted at the ground control station (GCS) rather than onboard the vehicle. The vehicle will only transmit image frames and telemetry, while the GCS will operate using the data received up to that point. The system will be built with pre-trained models without requiring intensive model training. In the experiments, GCS communication will be simulated, and the field implementation details of this communication link are outside the scope of the project.

The method relies on a coarse-to-fine workflow that starts from a broad area and progressively narrows down. Visual features are extracted from map tiles, summarized into compact vectors, and indexed for fast retrieval. Candidate tiles resembling the query frame are selected from a region bounded around the vehicle's last reliable position. These candidates are ranked using algorithms that are relatively faster than the final stage. A dense matcher is invoked only for the top one to three candidates, yielding the final position, heading, and altitude at this stage. A confidence score based on the number and ratio of matches filters out ambiguous estimations. Each accepted result is accompanied by an error radius calibrated on validation data that contains the true position with 90% probability. When communication is interrupted, the search region is expanded according to the elapsed time.

The study follows an experimental and comparative design. Models used at different stages of the process will be connected to form a localization pipeline. Publicly available UAV–satellite datasets and open-access reference maps will be used in developing and evaluating this pipeline. The data will be split into geographically disjoint development, validation, and test regions; threshold and calibration values will be determined solely on the validation regions, while the test regions will remain untouched throughout development. The extent to which the system generalizes to new regions will be separately tested using an additional data source not used during development. Initial position uncertainty, heading error, terrain type, altitude, frame transmission interval, SNR levels, and outage duration will each be tested at a minimum of three levels to measure their effects on performance. Comparisons will be performed using paired statistical tests, and the results will be benchmarked against an open-source baseline method. The outputs will be displayed on a web-based GCS interface.

## Background
Unmanned aerial vehicles (UAVs) rely heavily on GNSS (Global Navigation Satellite Systems) to determine their position. However, these systems can become unreliable when GNSS signals are jammed or spoofed in electronic warfare environments [1], or when infrastructure is damaged during natural disasters. Although inertial navigation systems offer a short-term solution [2], their errors accumulate over time. Visual localization based on matching nadir camera images with georeferenced satellite/orthophoto maps offers an alternative that is unaffected by radio frequency jamming and does not accumulate error over time [2]. Because communication between the UAV and the ground control station may also be interrupted in the field, it is an operationally critical requirement for the ground control station to estimate the vehicle's position and potential position uncertainty at the time of signal loss using only the image frames received up to that moment.

## Scope
The project covers estimating the UAV's horizontal position (x, y), ground-parallel orientation (heading), and altitude above ground (4-DoF output) along with position uncertainty at the ground control station from nadir camera images captured under daytime conditions using an RGB camera. No onboard image processing will be performed on the UAV; the vehicle will periodically transmit its images and telemetry data to the ground control station, and the ground control station will operate solely with the frames received up to that point. Oblique-angle cameras, nighttime and thermal imagery, and vehicle flight control are outside the scope of the project.

## References
- [1] Couturier, A., & Akhloufi, M. A. (2021). A review on absolute visual localization for UAV. Robotics and Autonomous Systems, 135, 103666. https://doi.org/10.1016/j.robot.2020.103666
- [2] Couturier, A., & Akhloufi, M. A. (2024). A review on deep learning for UAV absolute visual localization. Drones, 8(11), 622. https://doi.org/10.3390/drones8110622
- [13] Republic of Türkiye Ministry of Industry and Technology. (2023). 2030 Industry and Technology Strategy. Ankara.
- [14] Presidency of the Republic of Türkiye Presidency of Strategy and Budget. (2023). Twelfth Development Plan (2024–2028). Official Gazette, Issue: 32356 (Repeated), Ankara.