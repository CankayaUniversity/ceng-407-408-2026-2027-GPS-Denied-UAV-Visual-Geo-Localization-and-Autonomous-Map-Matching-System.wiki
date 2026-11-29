# Research and Hypothesis
## Background
Unmanned aerial vehicles (UAVs) rely heavily on GNSS (Global Navigation Satellite Systems) to determine their position. However, these systems can become unreliable when GNSS signals are jammed or spoofed in electronic warfare environments [1], or when infrastructure is damaged during natural disasters. Although inertial navigation systems offer a short-term solution [2], their errors accumulate over time. Visual localization based on matching nadir camera images with georeferenced satellite/orthophoto maps offers an alternative that is unaffected by radio frequency jamming and does not accumulate error over time [2]. Because communication between the UAV and the ground control station may also be interrupted in the field, it is an operationally critical requirement for the ground control station to estimate the vehicle's position and potential position uncertainty at the time of signal loss using only the image frames received up to that moment.
## Related Work
Classical methods rely on hand-crafted feature descriptors [3], and their performance drops significantly under viewpoint, seasonal, and illumination variations [2]. Deep learning-based cross-view retrieval methods [4] find the map tile most similar to the query image, but because this approach remains at the tile level, it does not provide meter-level positioning. Therefore, recent studies have shifted toward hierarchical architectures that combine global retrieval with local feature matching [5, 6, 7, 8]. Foundation models trained via self-supervised learning [9] have enabled aerial place recognition without requiring additional training [10]. Recent studies have shown that dense matchers provide the highest accuracy, but their computational costs are extremely high [11].
## Research Gap
Nevertheless, existing studies mostly evaluate their methods under a single experimental configuration and report results using a single success threshold or mean localization error [6, 7, 12]. Although [11] examined the effect of noise in heading and pitch priors, prior position uncertainty, confidence-based rejection, and calibrated uncertainty have not been addressed together; systematic comparisons of methods in terms of computational cost, uncertainty conditions, and reliability have remained limited.
## Research Objectives and Question
This project will (i) examine the accuracy–cost trade-off of a cascaded architecture combining fast re-ranking with dense matching; (ii) reveal the effects of prior position uncertainty, heading error, terrain type, altitude, and communication constraints (image transmission interval and SNR levels) on localization performance through controlled experiments and stratified analyses; (iii) report the coverage–accuracy trade-off using a confidence-based rejection mechanism; and (iv) produce a calibrated error radius for each reliable estimation, and when communication is lost, provide the vehicle's position at the moment of outage together with a calibrated uncertainty region based on the frames received up to that point. This study will answer whether a cascaded system based on image retrieval and matching—without requiring the intensive training typical of deep learning models such as CNNs—can achieve accuracy close to a dense matcher at a lower computational cost, and how the reliability of this system changes under realistic position, orientation, and communication uncertainties.
## Hypotheses
The hypotheses established within the scope of this project are as follows:

H1: The cascaded architecture significantly reduces processing time per frame without a statistically significant loss in accuracy compared to applying the dense matcher to all candidates.

H2: Localization performance decreases as prior position uncertainty, heading error, and communication constraints increase, and the rate of this decrease varies according to terrain type and altitude range.

H3: The confidence-based rejection mechanism significantly increases localization accuracy on accepted frames, and the error radius calibrated on validation data covers the true position at the target confidence level (90%).

## References
[1] Couturier, A., & Akhloufi, M. A. (2021). A review on absolute visual localization for UAV. Robotics and Autonomous Systems, 135, 103666.[ https://doi.org/10.1016/j.robot.2020.103666](https://doi.org/10.1016/j.robot.2020.103666)

[2] Couturier, A., & Akhloufi, M. A. (2024). A review on deep learning for UAV absolute visual localization. Drones, 8(11), 622.[ https://doi.org/10.3390/drones8110622](https://doi.org/10.3390/drones8110622)

[3] Lowe, D. G. (2004). Distinctive image features from scale-invariant keypoints. International Journal of Computer Vision, 60(2), 91–110.

[4] Zheng, Z., Wei, Y., & Yang, Y. (2020). University-1652: A multi-view multi-source benchmark for drone-based geo-localization. Proceedings of the 28th ACM International Conference on Multimedia (ACM MM), 1395–1403.

[5] Sarlin, P.-E., Cadena, C., Siegwart, R., & Dymczyk, M. (2019). From coarse to fine: Robust hierarchical localization at large scale. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 12716–12725.

[6] Li, H., Wang, J., Wei, Z., & Xu, W. (2023). Jointly optimized global-local visual localization of UAVs. arXiv preprint arXiv:2310.08082.

[7] Zhang, X., Zhou, X., Chen, M., Lu, Y., Yang, X., & Liu, Z. (2025). Hierarchical image matching for UAV absolute visual localization via semantic and structural constraints. arXiv preprint arXiv:2506.09748.

[8] Zhou, Y. et al. (2025). Towards UAV localization in GNSS-denied environments: The SatLoc dataset and a hierarchical adaptive fusion framework. Remote Sensing, 17(17), 3048.

[9] Oquab, M. et al. (2024). DINOv2: Learning robust visual features without supervision. Transactions on Machine Learning Research (TMLR).

[10] Keetha, N. et al. (2024). AnyLoc: Towards universal visual place recognition. IEEE Robotics and Automation Letters (RA-L), 9(2), 1286–1293.

[11] Ye, Y., Teng, X., Chen, S., Li, Z., Liu, L., Yu, Q., & Tan, T. (2025). Exploring the best way for UAV visual localization under low-altitude multi-view observation condition: A benchmark. arXiv preprint arXiv:2503.10692.

[12] Gurgu, M.-M., Peña Queralta, J., & Westerlund, T. (2022). Vision-based GNSS-free localization for UAVs in the wild. arXiv preprint arXiv:2210.09727.