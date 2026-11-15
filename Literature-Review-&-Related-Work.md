# GNSS-Denied UAV Visual Localization – Research Proposal
## ABSTRACT
Satellite-based navigation is the most common source of positioning for Unmanned Aerial Vehicles (UAVs). However, this source cannot be relied upon during jamming or spoofing attacks, or when infrastructure is damaged by natural disasters. Inertial sensors can only bridge this gap for a short duration because measurement errors accumulate over time. Coupled with the possibility of communication link loss, the ability of the ground station to infer the vehicle's location from available imagery becomes an operational necessity.

In this study, the vehicle's horizontal position on the map, heading angle, and altitude above ground will be estimated along with the reliability of the estimation from daytime frames captured by a downward-looking (nadir) RGB camera. Image analysis will be conducted at the ground control station (GCS) rather than onboard the vehicle. The vehicle will only transmit image frames and telemetry, while the GCS will operate using the data received up to that point. The system will be built with pre-trained models without requiring intensive model training. In the experiments, GCS communication will be simulated, and the field implementation details of this communication link are outside the scope of the project.

The method relies on a coarse-to-fine workflow that starts from a broad area and progressively narrows down. Visual features are extracted from map tiles, summarized into compact vectors, and indexed for fast retrieval. Candidate tiles resembling the query frame are selected from a region bounded around the vehicle's last reliable position. These candidates are ranked using algorithms that are relatively faster than the final stage. A dense matcher is invoked only for the top one to three candidates, yielding the final position, heading, and altitude at this stage. A confidence score based on the number and ratio of matches filters out ambiguous estimations. Each accepted result is accompanied by an error radius calibrated on validation data that contains the true position with 90% probability. When communication is interrupted, the search region is expanded according to the elapsed time.

The study follows an experimental and comparative design. Models used at different stages of the process will be connected to form a localization pipeline. Publicly available UAV–satellite datasets and open-access reference maps will be used in developing and evaluating this pipeline. The data will be split into geographically disjoint development, validation, and test regions; threshold and calibration values will be determined solely on the validation regions, while the test regions will remain untouched throughout development. The extent to which the system generalizes to new regions will be separately tested using an additional data source not used during development. Initial position uncertainty, heading error, terrain type, altitude, frame transmission interval, SNR levels, and outage duration will each be tested at a minimum of three levels to measure their effects on performance. Comparisons will be performed using paired statistical tests, and the results will be benchmarked against an open-source baseline method. The outputs will be displayed on a web-based GCS interface.

Keywords: UAV, GNSS-denied localization, visual localization, coarse-to-fine matching, ground control station
## 1. Research Scope and Planning
### 1.1. Importance of the Topic and Scientific Quality of the Research Proposal
Unmanned aerial vehicles (UAVs) rely heavily on GNSS (Global Navigation Satellite Systems) to determine their position. However, these systems can become unreliable when GNSS signals are jammed or spoofed in electronic warfare environments [1], or when infrastructure is damaged during natural disasters. Although inertial navigation systems offer a short-term solution [2], their errors accumulate over time. Visual localization based on matching nadir camera images with georeferenced satellite/orthophoto maps offers an alternative that is unaffected by radio frequency jamming and does not accumulate error over time [2]. Because communication between the UAV and the ground control station may also be interrupted in the field, it is an operationally critical requirement for the ground control station to estimate the vehicle's position and potential position uncertainty at the time of signal loss using only the image frames received up to that moment.

The project covers estimating the UAV's horizontal position (x, y), ground-parallel orientation (heading), and altitude above ground (4-DoF output) along with position uncertainty at the ground control station from nadir camera images captured under daytime conditions using an RGB camera. No onboard image processing will be performed on the UAV; the vehicle will periodically transmit its images and telemetry data to the ground control station, and the ground control station will operate solely with the frames received up to that point. Oblique-angle cameras, nighttime and thermal imagery, and vehicle flight control are outside the scope of the project.

Classical methods rely on hand-crafted feature descriptors [3], and their performance drops significantly under viewpoint, seasonal, and illumination variations [2]. Deep learning-based cross-view retrieval methods [4] find the map tile most similar to the query image, but because this approach remains at the tile level, it does not provide meter-level positioning. Therefore, recent studies have shifted toward hierarchical architectures that combine global retrieval with local feature matching [5, 6, 7, 8]. Foundation models trained via self-supervised learning [9] have enabled aerial place recognition without requiring additional training [10]. Recent studies have shown that dense matchers provide the highest accuracy, but their computational costs are extremely high [11].

Nevertheless, existing studies mostly evaluate their methods under a single experimental configuration and report results using a single success threshold or mean localization error [6, 7, 12]. Although [11] examined the effect of noise in heading and pitch priors, prior position uncertainty, confidence-based rejection, and calibrated uncertainty have not been addressed together; systematic comparisons of methods in terms of computational cost, uncertainty conditions, and reliability have remained limited.

This project will (i) examine the accuracy–cost trade-off of a cascaded architecture combining fast re-ranking with dense matching; (ii) reveal the effects of prior position uncertainty, heading error, terrain type, altitude, and communication constraints (image transmission interval and SNR levels) on localization performance through controlled experiments and stratified analyses; (iii) report the coverage–accuracy trade-off using a confidence-based rejection mechanism; and (iv) produce a calibrated error radius for each reliable estimation, and when communication is lost, provide the vehicle's position at the moment of outage together with a calibrated uncertainty region based on the frames received up to that point.
This study will answer whether a cascaded system based on image retrieval and matching—without requiring the intensive training typical of deep learning models such as CNNs—can achieve accuracy close to a dense matcher at a lower computational cost, and how the reliability of this system changes under realistic position, orientation, and communication uncertainties.

The hypotheses established within the scope of this project are as follows:
* The cascaded architecture significantly reduces processing time per frame without a statistically significant loss in accuracy compared to applying the dense matcher to all candidates.
* Localization performance decreases as prior position uncertainty, heading error, and communication constraints increase, and the rate of this decrease varies according to terrain type and altitude range.
* The confidence-based rejection mechanism significantly increases localization accuracy on accepted frames, and the error radius calibrated on validation data covers the true position at the target confidence level (90%).

The project topic is directly related to the defense industry, artificial intelligence, and space economy headings under the high-technology objective of the 2030 Industry and Technology Strategy [13]. Furthermore, it contributes to the fields of artificial intelligence and autonomous systems, which are among the strategic priority areas in the 12th Development Plan [14]. The project will contribute to the value-added utilization of satellite and orthophoto data, the enhancement of the resilience of domestic autonomous systems against electronic warfare threats, and the development of national competency in reliably localizing UAVs operating for search-and-rescue and damage assessment in disaster zones where infrastructure has collapsed.

### 1.2. Aim and Objectives
The primary aim of our project is to develop a visual localization system that does not require intensive model training and reliably determines the last position of Unmanned Aerial Vehicles (UAVs) from the final image frame obtained or from the sequence of image frames transmitted prior to a communication loss when GNSS (Global Navigation Satellite Systems) signals or communications are interrupted.

The objectives we plan to achieve toward this aim are:
1. To develop a region prediction system operating with pre-trained features and to test and report system performance across at least three different search radii,
1. To develop a cascaded pose estimation method combining a fast re-ranking algorithm with dense matching; to measure its position, orientation, and altitude estimation errors as well as processing time per frame, and to benchmark it against an open-source baseline method,
1. To develop a confidence assessment method that distinguishes unreliable estimations and to report the relationship between accuracy on accepted estimations and the coverage rate,
1. To measure the effects of search area size, heading error, terrain type, altitude, transmission interval of captured frames, and communication SNR levels on performance through controlled experiments and stratified analyses at a minimum of three levels for each variable,
1. To compute the vehicle's true position with an uncertainty region achieving at least a 90% coverage rate in GNSS-denied environments or during communication outages,
1. To validate the system using at least one data source independent of the development data and to develop a web-based ground control station interface displaying the obtained results.

## 2. Methodology
### 2.1. Research Design
This study follows an experimental and comparative research design. The problem addressed is the estimation of the vehicle's horizontal position (x, y), ground-parallel orientation (heading), and altitude above ground (4-DoF output), along with position uncertainty, at the ground control station (GCS) from daytime UAV images captured by a downward-looking (nadir) RGB camera. No onboard image processing is performed on the UAV.

The data communication between the UAV and the Ground Control Station—modeled in a simulation environment—enables the periodic transmission of nadir RGB frames captured during flight and telemetry data to the GCS over an RF (Radio Frequency) communication channel. Through this data link, the connection is modeled to account for signal attenuation and packet loss under transmission distance, bandwidth constraints, and potential electronic warfare effects. In the event of a communication outage or a slowdown in data flow, the GCS continues to perform position and uncertainty estimation using a flexible buffer built upon the most recent reliably received frames and telemetry history.

The proposed system is based on the "coarse-to-fine" hierarchical approach [5] widely used in large-scale visual localization, combining global image retrieval with local feature matching. Recent studies have demonstrated the effectiveness of this approach in UAV–satellite matching [6, 7, 8]. The system will be built primarily upon pre-trained models, thereby avoiding intensive model training that requires high computational cost.
Experiments will be conducted using pre-recorded flight data by simulating the data stream reaching the GCS in a simulation environment. Image transmission intervals, communication SNR levels, and communication outages will be applied in a controlled manner. Different system configurations will be compared on the exact same query images.
### 2.2. Data
Publicly available UAV–satellite datasets (e.g., UAV-VisLoc [15], SatLoc [8]) and open-access reference maps will be used during the development and evaluation stages. The following criteria will be observed in selecting data sources:
* Containing real UAV images captured with a nadir camera,
* Having position, altitude, and orientation metadata for each image,
* Having images ordered sequentially according to the flight path,
* Knowing the camera model or field of view used, or being able to determine it from manufacturer specifications,
* Providing georeferenced maps,
* Covering diverse terrain types (urban, rural, agricultural, forest, etc.).

The data will be divided into geographically disjoint regions for development, validation (determining threshold values and calibration), and testing. Thus, test regions will remain unseen during development. To measure generalizability, evaluation will also be performed on at least one additional data source independent of the development data.
### 2.3. Proposed Method

Stage 1 – Preparation of the reference map: The reference map will be divided into tiles with 50% overlap at dimensions matching the ground footprint of the UAV image within the expected altitude range. Multi-scale tiling will be used for wide altitude ranges. The geographic transformation information of each tile will be stored, and computations will be performed in a projected coordinate system (UTM) that allows error measurement in meters.

For each tile, DINOv2 features [9] trained via self-supervised learning will be extracted. VLAD-based aggregation [10, 16], GeM pooling [17], and class token (CLS) will be compared as feature aggregation methods. The dimensionality of VLAD descriptors will be reduced via PCA [10]. The resulting descriptors will be indexed using the FAISS library [18] for fast similarity search.

Stage 2 – Pre-processing and candidate tile retrieval: The query image reaching the GCS will be aligned to the north using the heading information from telemetry [12]. It will be scaled to the tile resolution using barometric altitude. The search will be bounded by a region of radius R around the last reliable position. R will be expanded based on the time elapsed since the last reliable position and the maximum speed of the vehicle. The elapsed time will be calculated from the number of frames received since the last reliable position and the simulated image transmission interval. Thus, the transmission interval and rejected frames will be directly reflected in the search area. If no prior position is available, the search will be conducted across the entire map. Tiles falling within the search radius (R) will be ranked according to descriptor similarity and passed to the next stage.

Stage 3 – Re-ranking: Candidate tiles will be matched to the query image using a fast local matcher (SuperPoint [19] + LightGlue [20]). They will then be re-ranked based on the number of geometrically consistent matches (inliers) found via RANSAC [21]. Alternatively, the detector-free LoFTR [22] will also be evaluated.

Stage 4 – Precise pose estimation (4-DoF): While dense matchers provide the highest accuracy, their computational costs are high [11]. Therefore, the dense matcher RoMa [23] will be executed only on the top one to three candidate tiles. From the resulting matches, a similarity transformation (translation, rotation, scale) will be estimated using RANSAC [21, 24].
***

The four-degrees-of-freedom (4-DoF) outputs will be computed as follows:
* Horizontal position (x, y): Obtained from the map projection of the image center. Since the image center corresponds to the nadir point of the vehicle in a downward-looking camera [7, 12], deviations caused by small roll and pitch angles of the vehicle will be reported as part of the localization error.
* Orientation: Computed from the horizontal rotation component of the transformation.
* Altitude above ground: Computed using the scale component, map resolution, and the field of view derived from the camera model and image dimensions [24].

The proposed cascaded architecture aims to achieve accuracy close to a dense matcher at a lower cost by combining inexpensive re-ranking with expensive dense matching.

Stage 5 – Confidence and uncertainty estimation: A confidence score will be calculated using the number of matches, the inlier ratio, and the margin between the top two candidates. For frames falling below the threshold value, instead of outputting an erroneous position, the system will produce a "no reliable position found" output [25] and continue with subsequent frames by expanding the search radius. For each estimation accepted as reliable, the confidence score will be calibrated on validation data and converted into an error radius in meters (the radius within which the true position falls with 90% probability) [26]. Evaluating estimation integrity is consistent with the approach in [27].

When communication is lost, the GCS will report the vehicle's position at the moment of outage based on the last reliable estimation. The radius of the uncertainty region at the time of outage will be calculated by adding the distance the vehicle could have traveled during the time elapsed between the last reliable estimation and the final frame received before the outage to the error radius of the last reliable estimation. The speed coefficient used in this distance will be calibrated by adapting the split conformal prediction principle [26] so that the uncertainty region covers the true position at a 90% rate. Since the coverage guarantee of conformal prediction requires exchangeability of samples [26], calibration will be performed on outage samples drawn from separate flights rather than consecutive frames.

The performance of the system will be benchmarked on the same test data against an open-source baseline method [12] that does not include global retrieval or confidence-based rejection.
### 2.4. Variables
Experiments will be conducted in two groups.

A. Component and Environmental Impact Experiments (without RF communication constraints):
* Feature aggregation method: VLAD-based aggregation, GeM pooling, and class token (CLS)
* Matcher configuration: SuperPoint + LightGlue, LoFTR, RoMa, and the cascaded architecture
* Heading error (°): 0, 10, 30
* Altitude range and terrain type: Since altitude and terrain type cannot be altered via simulation, these two variables will be examined by grouping the test frames according to the relevant levels (stratified analysis).
* Prior position uncertainty (search radius R): At least three different initial uncertainty levels centered on the vehicle's last reliable position (or a dynamically expanding search radius based on elapsed time and maximum speed) and the prior-free (full map) scenario
* Comparison: Proposed system vs. open-source baseline method [12]

B. Communication Constraint Experiments (with the best-performing configuration from Group A):
* Image transmission interval: (e.g., 1, 5, 10 s)
* Varying signal-to-noise ratio (SNR) levels: (e.g., 20 dB, 10 dB, 0 dB; signal quality decreases as the value drops)
* SNR simulation: Recorded flight frames will be degraded in a simulation environment using additive white Gaussian noise (AWGN) and bit/packet error probabilities in the RF channel corresponding to the selected SNR levels before being transmitted to the GCS; under low SNR conditions, both the effect of image noise on matching success and the effect of reduced effective frame delivery rate due to packet loss on position uncertainty will be measured.
* Communication outage simulation: At randomly selected moments during each test flight, the data stream will be cut off; the position and uncertainty region at the time of outage will be estimated.

Dependent variables:
* Successful localization rates (%) within specific error radii (e.g., 5, 10, 25, and 50 meters) centered on the true UAV position
* Median and mean localization error (m)
* Orientation error (°)
* Relative altitude error (%)
* Processing time per frame (s)
* Coverage rate (proportion of frames for which a reliable position is provided)
* Calibration of the error radius (proportion of true errors falling within the 90% confidence radius)
* Candidate retrieval success rate across different search radii (R) for the retrieval stage
* Additionally in Group B: coverage rate of the true position by the uncertainty region during simulated outages

### 2.5. Statistical Methods
Success rates will be reported with 95% confidence intervals (Wilson method [28]). Because consecutive frames from the same flight are not independent, frames will be subsampled without overlap, and confidence intervals will also be computed via flight-level bootstrap [29].

Since methods will be compared on the exact same query images, paired tests will be used. McNemar's test [30] will be applied for success/failure differences, and the Wilcoxon signed-rank test [31] will be applied for localization error distributions (α = 0.05). The Holm correction [32] will be applied for multiple comparisons.

Because the absence of a significant difference in Hypothesis 1 does not prove the absence of accuracy loss, an equivalence test (TOST) [33] will be applied using an equivalence margin determined prior to inspecting test results (e.g., 5 percentage points in the success rate within 25 m). In Hypothesis 2, the effects of variables and how these effects vary across terrain types and altitude ranges will be examined using a mixed-effects logistic regression model [34] with the flight included as a random effect. Since a small number of flights may weaken the estimation of random-effect variance, this will be reported as a limitation.

Frames producing a "no reliable position found" output will be kept separate from error statistics and reported alongside the coverage rate. Results will be reported separately by terrain type and altitude range, and the effect of the confidence threshold will be illustrated via a coverage–accuracy curve [25]. Performance metrics and threshold values will be fixed before inspecting the test results.

### 2.6. Preliminary Work
During the project preparation phase, a comprehensive literature review was conducted in the field of UAV absolute visual localization, building upon recent survey papers [1, 2]. Based on this review, the task definition (camera geometry, 4-DoF output type, GCS-based operating mode), scope, and limitations were established, and the method components were selected.

### 2.7. Relationship with the Work Schedule
* WP1: Data and reference map preparation (Stage 1)
* WP2: Retrieval stage and comparison of feature aggregation methods (Stages 1 and 2)
* WP3: Matching, re-ranking, and 4-DoF pose estimation (Stages 3 and 4)
* WP4: Confidence and uncertainty estimation (Stage 5) and experimental groups A and B in Section 2.4
* WP5: Generalizability evaluation with an independent data source and, if feasible, field flights; comparison with the baseline method
* WP6: Integration of the system with the web-based GCS visualization interface

## References
* [1] Couturier, A., & Akhloufi, M. A. (2021). A review on absolute visual localization for UAV. Robotics and Autonomous Systems, 135, 103666. https://doi.org/10.1016/j.robot.2020.103666
* [2] Couturier, A., & Akhloufi, M. A. (2024). A review on deep learning for UAV absolute visual localization. Drones, 8(11), 622. https://doi.org/10.3390/drones8110622
* [3] Lowe, D. G. (2004). Distinctive image features from scale-invariant keypoints. International Journal of Computer Vision, 60(2), 91–110.
* [4] Zheng, Z., Wei, Y., & Yang, Y. (2020). University-1652: A multi-view multi-source benchmark for drone-based geo-localization. Proceedings of the 28th ACM International Conference on Multimedia (ACM MM), 1395–1403.
* [5] Sarlin, P.-E., Cadena, C., Siegwart, R., & Dymczyk, M. (2019). From coarse to fine: Robust hierarchical localization at large scale. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 12716–12725.
* [6] Li, H., Wang, J., Wei, Z., & Xu, W. (2023). Jointly optimized global-local visual localization of UAVs. arXiv preprint arXiv:2310.08082.
* [7] Zhang, X., Zhou, X., Chen, M., Lu, Y., Yang, X., & Liu, Z. (2025). Hierarchical image matching for UAV absolute visual localization via semantic and structural constraints. arXiv preprint arXiv:2506.09748.
* [8] Zhou, Y. et al. (2025). Towards UAV localization in GNSS-denied environments: The SatLoc dataset and a hierarchical adaptive fusion framework. Remote Sensing, 17(17), 3048.
* [9] Oquab, M. et al. (2024). DINOv2: Learning robust visual features without supervision. Transactions on Machine Learning Research (TMLR).
* [10] Keetha, N. et al. (2024). AnyLoc: Towards universal visual place recognition. IEEE Robotics and Automation Letters (RA-L), 9(2), 1286–1293.
* [11] Ye, Y., Teng, X., Chen, S., Li, Z., Liu, L., Yu, Q., & Tan, T. (2025). Exploring the best way for UAV visual localization under low-altitude multi-view observation condition: A benchmark. arXiv preprint arXiv:2503.10692.
* [12] Gurgu, M.-M., Peña Queralta, J., & Westerlund, T. (2022). Vision-based GNSS-free localization for UAVs in the wild. arXiv preprint arXiv:2210.09727.
* [13] Republic of Türkiye Ministry of Industry and Technology. (2023). 2030 Industry and Technology Strategy. Ankara.
* [14] Presidency of the Republic of Türkiye Presidency of Strategy and Budget. (2023). Twelfth Development Plan (2024–2028). Official Gazette, Issue: 32356 (Repeated), Ankara.
* [15] Xu, W., Yao, Y., Cao, J., Wei, Z., Liu, C., Wang, J., & Peng, M. (2024). UAV-VisLoc: A large-scale dataset for UAV visual localization. arXiv preprint arXiv:2405.11936.
* [16] Jégou, H., Douze, M., Schmid, C., & Pérez, P. (2010). Aggregating local descriptors into a compact image representation. IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 3304–3311.
* [17] Radenović, F., Tolias, G., & Chum, O. (2019). Fine-tuning CNN image retrieval with no human annotation. IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI), 41(7), 1655–1668.
* [18] Johnson, J., Douze, M., & Jégou, H. (2021). Billion-scale similarity search with GPUs. IEEE Transactions on Big Data, 7(3), 535–547.
* [19] DeTone, D., Malisiewicz, T., & Rabinovich, A. (2018). SuperPoint: Self-supervised interest point detection and description. IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW), 224–236.
* [20] Lindenberger, P., Sarlin, P.-E., & Pollefeys, M. (2023). LightGlue: Local feature matching at light speed. IEEE/CVF International Conference on Computer Vision (ICCV), 17627–17638.
* [21] Fischler, M. A., & Bolles, R. C. (1981). Random sample consensus: A paradigm for model fitting with applications to image analysis and automated cartography. Communications of the ACM, 24(6), 381–395.
* [22] Sun, J., Shen, Z., Wang, Y., Bao, H., & Zhou, X. (2021). LoFTR: Detector-free local feature matching with transformers. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 8922–8931.
* [23] Edstedt, J., Sun, Q., Bökman, G., Wadenbäck, M., & Felsberg, M. (2024). RoMa: Robust dense feature matching. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 19790–19800.
* [24] Hartley, R., & Zisserman, A. (2004). Multiple view geometry in computer vision (2nd ed.). Cambridge University Press.
* [25] Geifman, Y., & El-Yaniv, R. (2017). Selective classification for deep neural networks. Advances in Neural Information Processing Systems (NeurIPS), 30.
* [26] Angelopoulos, A. N., & Bates, S. (2023). Conformal prediction: A gentle introduction. Foundations and Trends in Machine Learning, 16(4), 494–591.
* [27] Kinnari, J., Renzulli, R., Verdoja, F., & Kyrki, V. (2023). LSVL: Large-scale season-invariant visual localization for UAVs. Robotics and Autonomous Systems, 168, 104497.
* [28] Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference. Journal of the American Statistical Association, 22(158), 209–212.
* [29] Efron, B., & Tibshirani, R. J. (1993). An introduction to the bootstrap. Chapman & Hall/CRC.
* [30] McNemar, Q. (1947). Note on the sampling error of the difference between correlated proportions or percentages. Psychometrika, 12(2), 153–157.
* [31] Wilcoxon, F. (1945). Individual comparisons by ranking methods. Biometrics Bulletin, 1(6), 80–83.
* [32] Holm, S. (1979). A simple sequentially rejective multiple test procedure. Scandinavian Journal of Statistics, 6(2), 65–70.
* [33] Schuirmann, D. J. (1987). A comparison of the two one-sided tests procedure and the power approach for assessing the equivalence of average bioavailability. Journal of Pharmacokinetics and Biopharmaceutics, 15(6), 657–680.
* [34] Bates, D., Mächler, M., Bolker, B., & Walker, S. (2015). Fitting linear mixed-effects models using lme4. Journal of Statistical Software, 67(1), 1–48.

