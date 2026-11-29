# Research Objectives & Hypotheses

## Aim and Objectives
The primary aim of our project is to develop a visual localization system that does not require intensive model training and reliably determines the last position of Unmanned Aerial Vehicles (UAVs) from the final image frame obtained or from the sequence of image frames transmitted prior to a communication loss when GNSS (Global Navigation Satellite Systems) signals or communications are interrupted.

The objectives we plan to achieve toward this aim are:
1. To develop a region prediction system operating with pre-trained features and to test and report system performance across at least three different search radii,
2. To develop a cascaded pose estimation method combining a fast re-ranking algorithm with dense matching; to measure its position, orientation, and altitude estimation errors as well as processing time per frame, and to benchmark it against an open-source baseline method,
3. To develop a confidence assessment method that distinguishes unreliable estimations and to report the relationship between accuracy on accepted estimations and the coverage rate,
4. To measure the effects of search area size, heading error, terrain type, altitude, transmission interval of captured frames, and communication SNR levels on performance through controlled experiments and stratified analyses at a minimum of three levels for each variable,
5. To compute the vehicle's true position with an uncertainty region achieving at least a 90% coverage rate in GNSS-denied environments or during communication outages,
6. To validate the system using at least one data source independent of the development data and to develop a web-based ground control station interface displaying the obtained results.

## Research Question
This project will (i) examine the accuracy–cost trade-off of a cascaded architecture combining fast re-ranking with dense matching; (ii) reveal the effects of prior position uncertainty, heading error, terrain type, altitude, and communication constraints (image transmission interval and SNR levels) on localization performance through controlled experiments and stratified analyses; (iii) report the coverage–accuracy trade-off using a confidence-based rejection mechanism; and (iv) produce a calibrated error radius for each reliable estimation, and when communication is lost, provide the vehicle's position at the moment of outage together with a calibrated uncertainty region based on the frames received up to that point. This study will answer whether a cascaded system based on image retrieval and matching—without requiring the intensive training typical of deep learning models such as CNNs—can achieve accuracy close to a dense matcher at a lower computational cost, and how the reliability of this system changes under realistic position, orientation, and communication uncertainties.

## Hypotheses
The hypotheses established within the scope of this project are as follows:

- **H1:** The cascaded architecture significantly reduces processing time per frame without a statistically significant loss in accuracy compared to applying the dense matcher to all candidates.
- **H2:** Localization performance decreases as prior position uncertainty, heading error, and communication constraints increase, and the rate of this decrease varies according to terrain type and altitude range.
- **H3:** The confidence-based rejection mechanism significantly increases localization accuracy on accepted frames, and the error radius calibrated on validation data covers the true position at the target confidence level (90%).