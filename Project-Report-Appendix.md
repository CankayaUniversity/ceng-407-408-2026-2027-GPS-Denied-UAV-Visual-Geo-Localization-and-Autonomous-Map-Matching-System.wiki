# APPENDIX A: Mandatory Project Report Supplement Form

> **CENG 407 / 408 Project Report Appendix**  
> [Download CENG 407 Project Report Appendix (PDF)](https://raw.githubusercontent.com/wiki/CankayaUniversity/ceng-407-408-2026-2027-GPS-Denied-UAV-Visual-Geo-Localization-and-Autonomous-Map-Matching-System/files/CENG407_408_Project_Report_Appendix_filled.pdf)

---

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

> *Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).*

We used topics from the following courses.

| Course | Topic used | Purpose in the project |
| --- | --- | --- |
| Linear Algebra | Vectors, inner products, matrix transformations, singular value decomposition (SVD) | Comparing image descriptors by cosine similarity, reducing VLAD descriptors with PCA, and fitting the transformation between a UAV frame and a map tile |
| Calculus and Analytic Geometry | Trigonometry, rotations, coordinate systems | Computing the ground area seen by the camera (2 × altitude × tan(FOV/2)), aligning frames to north, and deriving heading and altitude |
| Probability and Statistics | Distributions, confidence intervals, hypothesis tests, regression | Wilson and bootstrap intervals, McNemar and Wilcoxon tests, and the 90% error radius |
| Physics | Motion, waves and signals | Growing the search area by speed × elapsed time, estimating motion blur from speed and exposure time, and modelling signal-to-noise ratio |
| Programming and Data Structures / Algorithms | Modular design, arrays, hashing, dynamic programming, search and complexity | The Python package, nearest-neighbour search, hash-based feature cache keys, and the exact Wilcoxon p-value |
| Computer Networks | Client–server model, HTTP, packet loss, delay | The interface’s HTTP API, and simulating the UAV-to-ground link with packet loss, transmission intervals and outages |
| Artificial Intelligence / Image Processing | Feature extraction, clustering (k-means), matching, image filtering | DINOv2 features, the VLAD vocabulary, keypoint matching, and the noise and blur tests |

---

## 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

> *Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.*

These topics were learned during the project from research papers, official documentation and open-source repositories.

- **Pre-trained vision models:** DINOv2 for image features, SuperPoint + LightGlue and LoFTR for fast matching, and RoMa for dense matching.
- **Image retrieval:** CLS, GeM and VLAD descriptors, and the FAISS library for similarity search.
- **Geographic data:** GeoTIFF files, UTM projection and the rasterio library, so that errors can be measured in metres.
- **Robust geometry:** RANSAC and similarity transformations, used to find position, heading and altitude from matched points.
- **Uncertainty estimation:** split conformal prediction, used to turn a confidence score into a 90% error radius, and rejection of unreliable results.
- **Advanced statistics:** Holm correction, equivalence testing (TOST), flight-level bootstrap and mixed-effects logistic regression.
- **Development tools:** uv, ruff, mypy, pytest, pre-commit, GitHub Actions and Dependabot.
- **GPU and deployment tools:** Google Colab with mixed-precision inference, and Vercel for the static demo page.

---

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

> *Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.*

Yes. The goal stayed the same, but the literature review and the limits of our hardware changed how we reach it.

| In the proposal | Now | Reason |
| --- | --- | --- |
| Train a deep metric-learning model, with data augmentation and fine-tuning | Pre-trained models only (DINOv2, SuperPoint + LightGlue, LoFTR, RoMa) | Training needs GPU time and labelled data that we do not have. The literature shows that pre-trained features work for aerial place recognition. |
| PyTorch Lightning, ONNX Runtime and TensorRT | PyTorch only | These tools are for training and for fast deployment on a device. We do not train, and processing runs at the ground control station (GCS). |
| Matching mainly at retrieval level (Recall@K) | Coarse-to-fine pipeline: retrieval, re-ranking, dense matching and pose | Retrieval alone only finds the right tile. Dense matching gives position in metres, but is too slow to run on every candidate. |
| Oblique and low-altitude views included | Daytime, downward-looking RGB camera only | This makes the image centre the UAV position and keeps the scope realistic. |
| Flask or FastAPI backend | Python’s built-in HTTP server with a single-page JavaScript interface | The interface needs only a few API routes, so an extra framework was not necessary. |
| OpenCV, SciPy and Pillow | Mainly NumPy and rasterio; OpenCV only for the comparison methods | Rasterio reads georeferenced maps directly. The statistical tests are written in NumPy and checked against known values. |
| Colab, Kaggle or other cloud GPUs | Google Colab and team members’ own GPUs | One documented Colab setup is easier to repeat. Runs can continue after a disconnection. |
| Not included | Calibrated error radius, communication-link simulation, and comparison with WildNav (Gurgu et al., 2022) | The literature review showed that reliability and communication limits are rarely studied together. |
| Public datasets, not named | UAV-VisLoc (main), SatLoc (final test) and SWISSIMAGE (development) | They provide georeferenced imagery. SWISSIMAGE can be downloaded by area and by year. |

---

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

> *What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.*

Yes, we took these limitations into account during development. Some of them are not fully solved yet, and this is stated below.

| Limitation | How we took it into account |
| --- | --- |
| Dense matching (RoMa) is slow. | It runs only on the best one to three tiles. In a small trial of 8 rendered frames per condition, this took about 4 s per frame, compared with about 8 s when all candidates were matched. |
| GPU access is limited, and Colab sessions can disconnect. | Map features are cached, each finished frame is saved at once, and an interrupted run continues where it stopped. |
| Fields, forests and water have little texture, so matches can be wrong. | A confidence score rejects doubtful results with “no reliable position found”. LoFTR is included as an alternative matcher. |
| Matching depends on heading, altitude and a camera that points straight down. | Heading errors of 10° and 30°, camera tilt, blur and noise can be simulated and tested. |
| Datasets are incomplete. Some UAV-VisLoc images and maps are still missing from our copy, and SatLoc does not publish heading or altitude. | A script reports missing files before a run. Missing values cause an error and are never guessed. Completing the data is an open task (issue #101). |
| There are only two validation flights, which weakens flight-level statistics. | The analysis prints a warning, and we will report this as a limitation. The main validation experiments have not been run yet. |
| Synthetic frames, and frames cut from the reference map, are easier than real UAV photos. | They are used only to check that the software works. We also use maps and frames from different years. |
| Some models have restrictive licences. SuperPoint and SuperGlue weights are for non-commercial research only. | They are not included in our repository. LoFTR is available as an alternative. |
| The whole reference map is loaded into memory. | This is enough for the current test areas. Much larger maps would need to be read in parts. |

---

## 5. Addressing Future Requirements (PÇ3)

> *Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)*

**Maintenance**

- Each stage is a separate module with a small interface, so a model can be replaced without changing the rest of the system.
- Experiment settings are kept in configuration files, and results are saved with the code version and random seed.
- Every change goes through an issue, a branch and a pull request. GitHub Actions checks formatting, types and tests. The current version has more than 570 automated tests.
- Library versions are locked, and Dependabot suggests updates.

**Growth in usage and data**

- New datasets and comparison methods can be added through adapters and a registry.
- Map features are computed once and reused. FAISS also offers approximate indexes, which could replace the current exact search for much larger maps.
- The interface can send heavy work to a remote GPU server, so the user’s computer does not need a powerful GPU.
- The map loader accepts maps split into several files.

**Hardware capacity:** The project does not include hardware design, so no spare hardware capacity was planned. More capacity would come from a stronger GPU or a remote server. The interface currently runs locally for one operator. Serving many users at once would need further work.

---

## 6. Realistic Constraints and Conditions (PÇ3)

> *Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints.*
> *• a. Economic Constraints and Cost: Specify constraints regarding unit cost, total cost, life-cycle cost, payback period (amortization period), and similar aspects (e.g., using open-source tools due to cost constraints, or hardware budget limitations).*
> *• b. Environmental Issues and Sustainability: Describe requirements related to zero carbon emissions, energy efficiency, waste management and recycling, and the UN Sustainable Development Goals (e.g., low-energy hardware, recyclable casings, meeting one or more of the 17 UN goals).*
> *• c. Manufacturability: Applicable if hardware is manufactured or procured; list constraints related to mass production, production time, and procurement (e.g., domestic market availability, procurement lead times).*
> *• d. Health and Safety: Specify constraints ensuring the product does not harm the user, is easy to use, CE-certified, or compliant with ISO and similar health/safety standards (e.g., user-friendliness of a software interface).*
> *• e. Ethical and Legal Dimensions: List restrictions regarding compliance with national/international standards (TS, ISO, IEC, IEEE, etc.), intellectual property and copyrights, and engineering ethics (e.g., KVKK compliance, avoiding patent infringement, no pirated software, not building harmful products for profit).*
> *• f. Social and Political Dimensions: Specify how the system suits the cultural structure, habits, and socioeconomic status of users, as well as regulatory restrictions (e.g., public accessibility, domestic content rules, or hardware import restrictions).*

The version of the proposal form we submitted had no separate section for realistic constraints. It did identify limited local GPU power, differences between datasets and real aerial views, and unreliable matching over plain terrain. The other constraints below appeared during the project.

**a. Economic Constraints and Cost**

- The main constraint was the lack of a dedicated high-end GPU. We used pre-trained models, Google Colab and team members’ own computers instead of buying hardware. Some GPU work used the paid Colab Pro service.
- We used free, publicly available software libraries and public datasets.
- The project is a research prototype, so unit cost and payback period were not calculated. In regular use, the main costs would be a GPU computer and up-to-date maps.

**b. Environmental Issues and Sustainability**

- Avoiding model training, caching features and running the dense matcher on few tiles all reduce computation, and therefore energy use. We did not measure energy consumption.
- The project supports SDG 9 (innovation and infrastructure), SDG 11 (disaster response when navigation signals fail) and SDG 16 (protecting UAV operations against jamming and spoofing).

**c. Manufacturability**

- Not directly applicable, because the product is software and no hardware is manufactured. It is designed for ordinary computers with an optional GPU and needs only a standard downward-looking RGB camera on the UAV.

**d. Health and Safety**

- A wrong position could lead to an unsafe decision. The system therefore gives a confidence score, rejects unreliable results and is designed to report an error radius. The radius still has to be calibrated on real validation data.
- The system does not control the flight. Experiments use recorded data, so no test flights were needed.
- The web interface shows the estimated position and its confidence on a map, so that the operator can judge the result. No CE or ISO certification was sought.

**e. Ethical and Legal Dimensions**

- Licences: model weights and datasets are not shared in our repository, and models limited to non-commercial research are used only for academic work. UAV-VisLoc’s satellite maps come from Google Earth, so their terms of use also apply.
- Privacy (KVKK): we use public aerial datasets and do not aim to identify people. Access keys and private links are kept out of the public repository.
- Research ethics: test regions are locked during development, and success criteria are set before results are seen. Sources and comparison methods are cited.

**f. Social and Political Dimensions**

- The system can support search and rescue and damage assessment after disasters, and it relates to the national need for navigation that does not depend on satellite signals.
- The same technology can have military uses. We limited the scope to position estimation, with no flight control or targeting.
- Real flights in Türkiye would need the relevant permissions, so field flights are optional in our plan and public datasets are used instead.

---

## 7. Individual Team Member Contributions (PÇ8)

> *Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).*

This table is based on the project’s GitHub and wiki records up to 24 December 2026, and on information from team members.

| Member | Role | Completed tasks | Deliverables |
| --- | --- | --- | --- |
| Ali Burak Karalı 202211037 | Dataset research and bug fixing | Researched datasets for the project. Reported and fixed two bugs: the error radius not growing after rejected frames, and wrong reuse of cached features. | Dataset research; issues #79 and #80; pull requests #81 and #82 with regression tests |
| Ediz Taha Aslan 202311014 | Retrieval and matching | Developed VLAD descriptors with PCA and SuperPoint + LightGlue re-ranking with RANSAC. Prepared the comparison of descriptors across search radii. Wrote the project plan page. | Pull requests #30, #36 and #59; retrieval comparison report; project plan |
| Emir Kaan Ertuğrul 202211024 | Feature extraction, pose estimation and first interface | Project proposer. Developed the DINOv2 retrieval prototype, RoMa matching with position, heading and altitude estimation, the first web viewer and its static version, the Colab guide and the feature cache. | Project proposal form; pull requests #7, #21, #22, #24, #39 and #61 |
| Gönenç Narin 202311056 | Infrastructure, evaluation, simulation and interface | Set up the repository, automated checks and team workflow. Developed the FAISS search, LoFTR adapter, communication simulator, statistical tests, blur and tilt tests, SWISSIMAGE and SatLoc loaders, WildNav comparison, Colab tools, the multi-tab interface and the Group A experiment runner. | Pull requests including #2, #17, #35, #41–#44, #49–#51, #83–#85, #88–#93 and #97–#100; methodology wiki page |
| Yasin Vardar 202311082 | Data, confidence and pipeline integration | Developed the UAV-VisLoc loader with separate development, validation and test regions, the confidence score and 90% error radius method, and the full pipeline that connects all stages. Defined the Group A and Group B experiment tasks. | Pull requests #25, #34 and #57; issues #55 and #56 |

---
