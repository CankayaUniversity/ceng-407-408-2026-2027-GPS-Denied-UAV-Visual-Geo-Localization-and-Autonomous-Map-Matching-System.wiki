# Methodology / Experiment Design

## 1. Research Design
This study follows an experimental and comparative research design. The problem addressed is the estimation of the vehicle's horizontal position (x, y), ground-parallel orientation (heading), and altitude above ground (4-DoF output), along with position uncertainty, at the ground control station (GCS) from daytime UAV images captured by a downward-looking (nadir) RGB camera. No onboard image processing is performed on the UAV.

The data communication between the UAV and the Ground Control Station—modeled in a simulation environment—enables the periodic transmission of nadir RGB frames captured during flight and telemetry data to the GCS over an RF (Radio Frequency) communication channel. Through this data link, the connection is modeled to account for signal attenuation and packet loss under transmission distance, bandwidth constraints, and potential electronic warfare effects. In the event of a communication outage or a slowdown in data flow, the GCS continues to perform position and uncertainty estimation using a flexible buffer built upon the most recent reliably received frames and telemetry history.

The proposed system is based on the "coarse-to-fine" hierarchical approach [5] widely used in large-scale visual localization, combining global image retrieval with local feature matching. Recent studies have demonstrated the effectiveness of this approach in UAV–satellite matching [6, 7, 8]. The system will be built primarily upon pre-trained models, thereby avoiding intensive model training that requires high computational cost. Experiments will be conducted using pre-recorded flight data by simulating the data stream reaching the GCS in a simulation environment. Image transmission intervals, communication SNR levels, and communication outages will be applied in a controlled manner. Different system configurations will be compared on the exact same query images.

## 2. Data
Publicly available UAV–satellite datasets (e.g., UAV-VisLoc [15], SatLoc [8]) and open-access reference maps will be used during the development and evaluation stages. The following criteria will be observed in selecting data sources:
- Containing real UAV images captured with a nadir camera,
- Having position, altitude, and orientation metadata for each image,
- Having images ordered sequentially according to the flight path,
- Knowing the camera model or field of view used, or being able to determine it from manufacturer specifications,
- Providing georeferenced maps,
- Covering diverse terrain types (urban, rural, agricultural, forest, etc.).

The data will be divided into geographically disjoint regions for development, validation (determining threshold values and calibration), and testing. Thus, test regions will remain unseen during development. To measure generalizability, evaluation will also be performed on at least one additional data source independent of the development data.

## 3. Proposed Method
**Stage 1 – Preparation of the reference map:** The reference map will be divided into tiles with 50% overlap at dimensions matching the ground footprint of the UAV image within the expected altitude range. Multi-scale tiling will be used for wide altitude ranges. The geographic transformation information of each tile will be stored, and computations will be performed in a projected coordinate system (UTM) that allows error measurement in meters.

For each tile, DINOv2 features [9] trained via self-supervised learning will be extracted. VLAD-based aggregation [10, 16], GeM pooling [17], and class token (CLS) will be compared as feature aggregation methods. The dimensionality of VLAD descriptors will be reduced via PCA [10]. The resulting descriptors will be indexed using the FAISS library [18] for fast similarity search.

**Stage 2 – Pre-processing and candidate tile retrieval:** The query image reaching the GCS will be aligned to the north using the heading information from telemetry [12]. It will be scaled to the tile resolution using barometric altitude. The search will be bounded by a region of radius R around the last reliable position. R will be expanded based on the time elapsed since the last reliable position and the maximum speed of the vehicle. The elapsed time will be calculated from the number of frames received since the last reliable position and the simulated image transmission interval. Thus, the transmission interval and rejected frames will be directly reflected in the search area. If no prior position is available, the search will be conducted across the entire map. Tiles falling within the search radius (R) will be ranked according to descriptor similarity and passed to the next stage.

**Stage 3 – Re-ranking:** Candidate tiles will be matched to the query image using a fast local matcher (SuperPoint [19] + LightGlue [20]). They will then be re-ranked based on the number of geometrically consistent matches (inliers) found via RANSAC [21]. Alternatively, the detector-free LoFTR [22] will also be evaluated.

**Stage 4 – Precise pose estimation (4-DoF):** While dense matchers provide the highest accuracy, their computational costs are high [11]. Therefore, the dense matcher RoMa [23] will be executed only on the top one to three candidate tiles. From the resulting matches, a similarity transformation (translation, rotation, scale) will be estimated using RANSAC [21, 24].

The four-degrees-of-freedom (4-DoF) outputs will be computed as follows:
- Horizontal position (x, y): Obtained from the map projection of the image center. Since the image center corresponds to the nadir point of the vehicle in a downward-looking camera [7, 12], deviations caused by small roll and pitch angles of the vehicle will be reported as part of the localization error.
- Orientation: Computed from the horizontal rotation component of the transformation.
- Altitude above ground: Computed using the scale component, map resolution, and the field of view derived from the camera model and image dimensions [24].

The proposed cascaded architecture aims to achieve accuracy close to a dense matcher at a lower cost by combining inexpensive re-ranking with expensive dense matching.

**Stage 5 – Confidence and uncertainty estimation:** A confidence score will be calculated using the number of matches, the inlier ratio, and the margin between the top two candidates. For frames falling below the threshold value, instead of outputting an erroneous position, the system will produce a "no reliable position found" output [25] and continue with subsequent frames by expanding the search radius. For each estimation accepted as reliable, the confidence score will be calibrated on validation data and converted into an error radius in meters (the radius within which the true position falls with 90% probability) [26]. Evaluating estimation integrity is consistent with the approach in [27].

When communication is lost, the GCS will report the vehicle's position at the moment of outage based on the last reliable estimation. The radius of the uncertainty region at the time of outage will be calculated by adding the distance the vehicle could have traveled during the time elapsed between the last reliable estimation and the final frame received before the outage to the error radius of the last reliable estimation. The speed coefficient used in this distance will be calibrated by adapting the split conformal prediction principle [26] so that the uncertainty region covers the true position at a 90% rate. Since the coverage guarantee of conformal prediction requires exchangeability of samples [26], calibration will be performed on outage samples drawn from separate flights rather than consecutive frames.

The performance of the system will be benchmarked on the same test data against an open-source baseline method [12] that does not include global retrieval or confidence-based rejection.

## 4. Variables
Experiments will be conducted in two groups.

### A. Component and Environmental Impact Experiments (without RF communication constraints):
- Feature aggregation method: VLAD-based aggregation, GeM pooling, and class token (CLS)
- Matcher configuration: SuperPoint + LightGlue, LoFTR, RoMa, and the cascaded architecture
- Heading error (°): 0, 10, 30
- Altitude range and terrain type: Since altitude and terrain type cannot be altered via simulation, these two variables will be examined by grouping the test frames according to the relevant levels (stratified analysis).
- Prior position uncertainty (search radius R): At least three different initial uncertainty levels centered on the vehicle's last reliable position (or a dynamically expanding search radius based on elapsed time and maximum speed) and the prior-free (full map) scenario
- Comparison: Proposed system vs. open-source baseline method [12]

### B. Communication Constraint Experiments (with the best-performing configuration from Group A):
- Image transmission interval: (e.g., 1, 5, 10 s)
- Varying signal-to-noise ratio (SNR) levels: (e.g., 20 dB, 10 dB, 0 dB; signal quality decreases as the value drops)
- SNR simulation: Recorded flight frames will be degraded in a simulation environment using additive white Gaussian noise (AWGN) and bit/packet error probabilities in the RF channel corresponding to the selected SNR levels before being transmitted to the GCS; under low SNR conditions, both the effect of image noise on matching success and the effect of reduced effective frame delivery rate due to packet loss on position uncertainty will be measured.
- Communication outage simulation: At randomly selected moments during each test flight, the data stream will be cut off; the position and uncertainty region at the time of outage will be estimated.

### Dependent variables:
- Successful localization rates (%) within specific error radii (e.g., 5, 10, 25, and 50 meters) centered on the true UAV position
- Median and mean localization error (m)
- Orientation error (°)
- Relative altitude error (%)
- Processing time per frame (s)
- Coverage rate (proportion of frames for which a reliable position is provided)
- Calibration of the error radius (proportion of true errors falling within the 90% confidence radius)
- Candidate retrieval success rate across different search radii (R) for the retrieval stage
- Additionally in Group B: coverage rate of the true position by the uncertainty region during simulated outages

## 5. Statistical Methods
Success rates will be reported with 95% confidence intervals (Wilson method [28]). Because consecutive frames from the same flight are not independent, frames will be subsampled without overlap, and confidence intervals will also be computed via flight-level bootstrap [29].

Since methods will be compared on the exact same query images, paired tests will be used. McNemar's test [30] will be applied for success/failure differences, and the Wilcoxon signed-rank test [31] will be applied for localization error distributions (α = 0.05). The Holm correction [32] will be applied for multiple comparisons.

Because the absence of a significant difference in Hypothesis 1 does not prove the absence of accuracy loss, an equivalence test (TOST) [33] will be applied using an equivalence margin determined prior to inspecting test results (e.g., 5 percentage points in the success rate within 25 m). In Hypothesis 2, the effects of variables and how these effects vary across terrain types and altitude ranges will be examined using a mixed-effects logistic regression model [34] with the flight included as a random effect. Since a small number of flights may weaken the estimation of random-effect variance, this will be reported as a limitation.

Frames producing a "no reliable position found" output will be kept separate from error statistics and reported alongside the coverage rate. Results will be reported separately by terrain type and altitude range, and the effect of the confidence threshold will be illustrated via a coverage–accuracy curve [25]. Performance metrics and threshold values will be fixed before inspecting the test results.

## References
- [5] Sarlin, P.-E., Cadena, C., Siegwart, R., & Dymczyk, M. (2019). From coarse to fine: Robust hierarchical localization at large scale. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 12716–12725.
- [6] Li, H., Wang, J., Wei, Z., & Xu, W. (2023). Jointly optimized global-local visual localization of UAVs. arXiv preprint arXiv:2310.08082.
- [7] Zhang, X., Zhou, X., Chen, M., Lu, Y., Yang, X., & Liu, Z. (2025). Hierarchical image matching for UAV absolute visual localization via semantic and structural constraints. arXiv preprint arXiv:2506.09748.
- [8] Zhou, Y. et al. (2025). Towards UAV localization in GNSS-denied environments: The SatLoc dataset and a hierarchical adaptive fusion framework. Remote Sensing, 17(17), 3048.
- [9] Oquab, M. et al. (2024). DINOv2: Learning robust visual features without supervision. Transactions on Machine Learning Research (TMLR).
- [10] Keetha, N. et al. (2024). AnyLoc: Towards universal visual place recognition. IEEE Robotics and Automation Letters (RA-L), 9(2), 1286–1293.
- [11] Ye, Y., Teng, X., Chen, S., Li, Z., Liu, L., Yu, Q., & Tan, T. (2025). Exploring the best way for UAV visual localization under low-altitude multi-view observation condition: A benchmark. arXiv preprint arXiv:2503.10692.
- [12] Gurgu, M.-M., Peña Queralta, J., & Westerlund, T. (2022). Vision-based GNSS-free localization for UAVs in the wild. arXiv preprint arXiv:2210.09727.
- [15] Xu, W., Yao, Y., Cao, J., Wei, Z., Liu, C., Wang, J., & Peng, M. (2024). UAV-VisLoc: A large-scale dataset for UAV visual localization. arXiv preprint arXiv:2405.11936.
- [16] Jégou, H., Douze, M., Schmid, C., & Pérez, P. (2010). Aggregating local descriptors into a compact image representation. IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 3304–3311.
- [17] Radenović, F., Tolias, G., & Chum, O. (2019). Fine-tuning CNN image retrieval with no human annotation. IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI), 41(7), 1655–1668.
- [18] Johnson, J., Douze, M., & Jégou, H. (2021). Billion-scale similarity search with GPUs. IEEE Transactions on Big Data, 7(3), 535–547.
- [19] DeTone, D., Malisiewicz, T., & Rabinovich, A. (2018). SuperPoint: Self-supervised interest point detection and description. IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW), 224–236.
- [20] Lindenberger, P., Sarlin, P.-E., & Pollefeys, M. (2023). LightGlue: Local feature matching at light speed. IEEE/CVF International Conference on Computer Vision (ICCV), 17627–17638.
- [21] Fischler, M. A., & Bolles, R. C. (1981). Random sample consensus: A paradigm for model fitting with applications to image analysis and automated cartography. Communications of the ACM, 24(6), 381–395.
- [22] Sun, J., Shen, Z., Wang, Y., Bao, H., & Zhou, X. (2021). LoFTR: Detector-free local feature matching with transformers. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 8922–8931.
- [23] Edstedt, J., Sun, Q., Bökman, G., Wadenbäck, M., & Felsberg, M. (2024). RoMa: Robust dense feature matching. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 19790–19800.
- [24] Hartley, R., & Zisserman, A. (2004). Multiple view geometry in computer vision (2nd ed.). Cambridge University Press.
- [25] Geifman, Y., & El-Yaniv, R. (2017). Selective classification for deep neural networks. Advances in Neural Information Processing Systems (NeurIPS), 30.
- [26] Angelopoulos, A. N., & Bates, S. (2023). Conformal prediction: A gentle introduction. Foundations and Trends in Machine Learning, 16(4), 494–591.
- [27] Kinnari, J., Renzulli, R., Verdoja, F., & Kyrki, V. (2023). LSVL: Large-scale season-invariant visual localization for UAVs. Robotics and Autonomous Systems, 168, 104497.
- [28] Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference. Journal of the American Statistical Association, 22(158), 209–212.
- [29] Efron, B., & Tibshirani, R. J. (1993). An introduction to the bootstrap. Chapman & Hall/CRC.
- [30] McNemar, Q. (1947). Note on the sampling error of the difference between correlated proportions or percentages. Psychometrika, 12(2), 153–157.
- [31] Wilcoxon, F. (1945). Individual comparisons by ranking methods. Biometrics Bulletin, 1(6), 80–83.
- [32] Holm, S. (1979). A simple sequentially rejective multiple test procedure. Scandinavian Journal of Statistics, 6(2), 65–70.
- [33] Schuirmann, D. J. (1987). A comparison of the two one-sided tests procedure and the power approach for assessing the equivalence of average bioavailability. Journal of Pharmacokinetics and Biopharmaceutics, 15(6), 657–680.
- [34] Bates, D., Mächler, M., Bolker, B., & Walker, S. (2015). Fitting linear mixed-effects models using lme4. Journal of Statistical Software, 67(1), 1–48.