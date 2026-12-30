
<h1 align="center">KETHAN SAI VUPPALAPATI</h1>
<h3 align="center">Medical AI Researcher | Medical Imaging | Surgical Robotics</h3>

<p align="center">
  <a href="https://kethansaiv.vercel.app/">Portfolio</a> •
  <a href="https://github.com/KethanSaiV">GitHub</a> •
  <a href="mailto:kethansai.official@gmail.com">Email</a>
</p>

<p align="center">
  <img src="https://i.pinimg.com/originals/42/b4/22/42b4229a9ec3145edaa895b2415dd720.gif" alt="Banner" width="100%" />
</p>

## About Me

I am a final-year undergraduate researcher in **AI and Medical Engineering** at Sri Ramachandra Institute of Higher Education and Research, working at the intersection of **medical imaging, clinically trustworthy AI, and surgical robotics**.

My work spans multimodal CT–MRI registration, medical image reconstruction, explainable deep learning, ultrasound video analysis, and collision-aware needle trajectory planning. I am interested in understanding not only whether a model works, but also when it fails, why it fails, and whether its outputs can be trusted in a clinical workflow.

I have experience across clinical imaging, medical image processing, research, and healthcare operations. I am currently a **MedImg Lab Research Intern at IIT Delhi**, contributing to collaborative research with AIIMS.

- **Research focus:** Medical image computing, surgical planning, explainable AI, and image-guided intervention.
- **Education:** B.Tech in AI & Medical Engineering / Data Analytics, SRIHER.
- **CGPA:** 7.96/10.
- **Research:** First-author work published in IEEE, with additional conference submissions and ongoing journal research.

## Research Interests

- Multimodal image registration and fusion, particularly CT–MRI alignment.
- Collision-aware trajectory planning for minimally invasive interventions.
- Reconstruction of incomplete or corrupted intraoperative medical images.
- Explainable and clinically trustworthy AI for diagnosis and procedural planning.
- Human–machine interaction for sterile surgical environments.
- Integrating imaging, perception, and planning into surgical robotic systems.

## Selected Projects

### 1. Mímir — Touchless Imaging for the Sterile Field

A gesture-controlled medical imaging workstation designed for sterile clinical environments. It enables contactless DICOM navigation, image processing, and multiplanar 3D visualization. The system is structured to support registration and surgical-planning modules as integrated components.

**Technologies:** Python, PyQt5, MediaPipe, DICOM, MOOSEz

**Repository:** [Gesture-Controlled Medical Imaging Workstation](https://github.com/KethanSaiV/Gesture-Controlled-Medical-Imaging-Workstation)

### 2. When Does MRI Actually Help? A Falsification Study in Cross-Modal CT Inpainting

Investigates whether co-registered MRI provides meaningful improvements when reconstructing corrupted CT images. The study compares an MRI-fused model against a capacity-matched CT-only baseline, uses negative controls and seed replication, and examines reliability-gated multimodal learning.

**Repository:** [Registration-Aware MRI-Guided CT Inpainting](https://github.com/KethanSaiV/Registration-Aware-MRI-Guided-Inpainting-for-Computed-Tomography)

### 3. Charting Safe Passage — Collision-Aware Trajectory Planning for Liver Ablation

A surgical-planning pipeline for identifying candidate needle trajectories toward liver tumors while avoiding major vessels. Anatomical segmentation is used to support collision-aware path search and ranking based on entry angle, vessel avoidance, and target coverage.

**Methods:** MOOSEz, A*, RRT*, cost-function optimization, 3D visualization.

**Repository:** [Anatomy-Aware Needle Path Planner](https://github.com/KethanSaiV/Anatomy-aware-needle-path-planner)

### 4. Accurate but Untrustworthy? Quantifying What Your Cancer Classifier Actually Sees

Evaluates the reliability of explanations produced by breast cancer histopathology classifiers. Four CNN architectures and four explainability methods are compared, with quantitative faithfulness evaluation using the Quantus toolkit.

**Methods:** CNNs, Grad-CAM, Grad-CAM++, LIME, SHAP, Quantus.

**Repository:** [XAI-Driven Breast Cancer Histopathology Classification](https://github.com/KethanSaiV/XAI-Driven-Breast-Cancer-Histopathology-Classification)

### 5. Can AI Read the Bowel Wall? Quantifying Thickness and Blood Flow in Intestinal Ultrasound

An IIT Delhi–AIIMS collaborative research project exploring video-based analysis of intestinal ultrasound. The pipeline aims to track the bowel wall across frames, quantify wall thickness, and identify blood-flow signals relevant to disease activity, with outputs designed for radiologist review.

## Publications & Research Submissions

- **Subject-Specific Dried Blood Droplet Morphology Analysis Using a Hybrid DenseNet201 and Random Forest Approach with XAI Interpretation** — Published in IEEE.  
  [IEEE Xplore](https://ieeexplore.ieee.org/document/11489414)

- **On the Non-Exchangeability of Synthetic and Real Handwriting OCR Noise: A Matched-Error-Rate Study of Clinical Entity Extraction** — Selected at NIT Goa CARES 2026.  
  [CARES](https://cares2027.mind-society.org/)

- **Anatomy-Guided Training with Severity-Weighted Loss for Lumbar Foraminal Stenosis Grading on Sagittal MRI: A Multi-Seed Evaluation** — Selected at Medicaps IC4 2027.  
  [Conference Website](https://ic4.medicaps.ac.in/)

- **Empirical Falsification of Distance and Distinguishability Based Privacy Metrics for Synthetic Mental Health Tabular Data** — Submitted to ICMLDE 2026.

- **What Does MRI Guidance Depend On in Pelvic CT Inpainting?** — Submitted to GBU IEEE IC3ECSBHI 2027.  
  [Conference Website](https://www.ic3ecsbhi.com/)

- **Beyond Accuracy: Quantitative Explainability and Subtype-Level Diagnostic Analysis for Breast Cancer Histopathology Classification on BreakHis** — Manuscript in preparation for submission to CBM.

## Experience

| Organization | Role | Period |
|---|---|---|
| **IIT Delhi — MedImg Lab** | Research Intern | Dec 2026 – May 2027 |
| **Physio360 Chennai** | General Manager & Operations Lead (Part-time) | Aug 2024 – Aug 2026 |
| **Perfint Healthcare Pvt. Ltd.** | Medical Image Processing Engineer Intern | Nov 2025 – Jan 2026 |
| **Uniscans & Labs** | MRI Clinical Imaging Intern | May 2025 – Jul 2025 |
| **Jumpstartninja Technologies** | AI & Cloud Engineering Intern | Apr 2024 – Jun 2024 |

## Education

**B.Tech — AI & Medical Engineering / Data Analytics**

Sri Ramachandra Institute of Higher Education and Research, Chennai

July 2023 – Present

**CGPA:** 7.96/10

## Technical Skills

**Medical Image Computing**
- DICOM and NIfTI processing
- CT–MRI multimodal image registration
- Registration evaluation metrics and mutual-information-based optimization
- Medical image preprocessing, visualization, and reconstruction

**AI, Deep Learning & Explainability**
- Convolutional neural networks and transfer learning
- Medical image classification
- Explainable AI: Grad-CAM, Grad-CAM++, LIME, and SHAP
- Quantitative explanation evaluation with Quantus

**Surgical Planning & Optimization**
- Collision-aware needle path planning
- Geometric constraints and safety filtering
- A*, RRT*, and optimization-based trajectory planning
- 3D visualization for intervention planning

**Tools & Technologies**
- Python, PyTorch, TensorFlow
- SimpleITK, 3D Slicer, ITK-SNAP, MOOSEz
- NumPy, Pandas, SciPy, scikit-learn, OpenCV, Matplotlib
- MediaPipe, Git

## Experience & Recognition

- **Winner — BIOMUTANTZ'26**, Chennai Institute of Technology (20 February 2026).
- **Runner-up — "Sorcerer's Realm" Paper Presentation**, UPAGRAHA, Sri Venkateswara College of Engineering (26 February 2026).
- **Class Representative, SRIHER** — Four consecutive years.

## Languages

- Telugu — Native
- English — C1 writing; C2 listening, reading, and speaking
- Tamil — B2 reading and writing; C2 listening and speaking
- Hindi — B2 writing; C2 listening, reading, and speaking
- German — A1

## GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=KethanSaiV&show_icons=true&theme=github_dark&hide_border=true" height="165" alt="GitHub statistics" />
  <img src="https://streak-stats.demolab.com?user=KethanSaiV&theme=github-dark-blue&hide_border=true" height="165" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=KethanSaiV&layout=compact&theme=github_dark&hide_border=true" height="140" alt="Top languages" />
</p>

## Connect

<p align="center">
  <a href="https://kethansaiv.vercel.app/">Portfolio</a> •
  <a href="https://github.com/KethanSaiV">GitHub</a> •
  <a href="mailto:kethansai.official@gmail.com">kethansai.official@gmail.com</a>
</p>
