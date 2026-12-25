\# BIOCOUNT 🧫\
\### Trustworthy AI for Microbial Enumeration and Image-Based Quality Assessment\
\
\*\*Detect. Measure. Verify. Know When to Abstain.\*\*\
\
\<p align="center">\
&#x20; \<strong>AI-powered bacterial colony detection, counting, and reliability assessment.\</strong>\
\</p>\
\
\---\
\
\## Overview\
\
BIOCOUNT is an AI-powered computer vision project designed to automate bacterial colony detection and enumeration from Petri dish images.\
\
Traditional colony counting often requires manual inspection, which can be time-consuming and inconsistent, particularly when dealing with crowded colonies, overlapping growth, poor illumination, or low-quality images.\
\
BIOCOUNT aims to go beyond conventional automated counting by evaluating not only how many colonies a model detects, but also whether the resulting count can be trusted.\
\
The system combines deep learning, image processing, image-quality assessment, and reliability evaluation to provide interpretable results and identify cases that require human verification.\
\
\*\*Core principle: An AI system should know when its prediction may not be reliable.\*\*\
\
\## The Problem\
\
Accurate microbial colony enumeration is important in microbiology, pharmaceutical research, biotechnology, and laboratory workflows.\
\
However, manual and automated counting approaches face several challenges:\
\
\- Manual counting is repetitive and time-consuming.\
\- Closely spaced colonies can be difficult to distinguish.\
\- Overlapping colonies may be counted incorrectly.\
\- Uneven illumination can affect detection.\
\- Blurred or low-resolution images reduce detection quality.\
\- Dense or confluent growth can make individual colonies impossible to distinguish.\
\- Automated systems may produce a count even when the image is unsuitable for reliable analysis.\
\
A numerical prediction alone does not communicate these limitations.\
\
\## Our Approach\
\
BIOCOUNT is designed around three stages:\
\
1\. \*\*Detect:\*\* Identify visible bacterial colonies using computer vision and deep learning.\
2\. \*\*Measure:\*\* Calculate colony counts, density indicators, and image-quality measurements.\
3\. \*\*Verify:\*\* Evaluate prediction reliability and determine whether human review is required.\
\
\### Reliability-Based Results\
\
BIOCOUNT will classify analysis outcomes into three categories:\
\
\| Result | Interpretation |\
\|---|---|\
\| Countable | The image satisfies the validated criteria for automated counting. |\
\| Review Required | The result requires human verification because of uncertainty or image conditions. |\
\| Uncountable | The image does not support a reliable automated count. |\
\
These decisions will be developed and calibrated using experimental validation rather than arbitrary confidence thresholds.\
\
\---\
\
\## Key Features\
\
\### 1. Automated Colony Detection\
\
\- Deep-learning-based bacterial colony detection.\
\- Individual colony localization using bounding boxes.\
\- Detection confidence scores.\
\- Automated colony enumeration.\
\- Annotated image generation.\
\
\### 2. Image Quality Assessment\
\
Evaluate whether an uploaded image is suitable for analysis.\
\
Planned measurements include:\
\
\- Image resolution and validity.\
\- Blur estimation using Laplacian variance.\
\- Brightness and illumination variation.\
\- Contrast assessment.\
\- Potential glare and reflection indicators.\
\
\### 3. Colony Density and Overlap Analysis\
\
\- Colony density estimation.\
\- Identification of crowded regions.\
\- Potential overlap assessment.\
\- Detection of challenging image regions.\
\- Comparison against traditional image-processing approaches.\
\
\### 4. Reliability and Abstention Engine\
\
A central component of BIOCOUNT.\
\
The reliability engine will evaluate multiple signals, including:\
\
\- Object-detection performance.\
\- Detection confidence distribution.\
\- Image-quality measurements.\
\- Colony density.\
\- Potential overlap.\
\- Disagreement between detection and traditional computer-vision estimates.\
\
It will use a validation-based decision policy to determine whether an automated count should be accepted, reviewed, or rejected.\
\
The project will distinguish between individual detection confidence and the reliability of the final colony count.\
\
\### 5. Human-in-the-Loop Verification\
\
Users will be able to:\
\
\- Add missed colony detections.\
\- Remove incorrect detections.\
\- Correct the predicted count.\
\- Review uncertain regions.\
\- Compare original predictions with corrected results.\
\
Human corrections will be preserved separately from original model predictions.\
\
\### 6. Scientific Reporting\
\
Each analysis will aim to provide:\
\
\- Original Petri dish image.\
\- Annotated image.\
\- Predicted colony count.\
\- Detection-level information.\
\- Image-quality measurements.\
\- Reliability classification.\
\- Explanation of potential limitations.\
\- Model version and analysis parameters.\
\- Human-corrected result, where applicable.\
\
Planned export formats include PDF and CSV.\
\
\### 7. CFU/mL Calculator\
\
An optional calculation module will support colony-forming unit estimation when the necessary experimental parameters are available.\
\
\\[\
CFU/mL = \frac{N}{D \times V}\
\\]\
\
Where:\
\
\- \\(N\\) = colony count.\
\- \\(D\\) = dilution fraction.\
\- \\(V\\) = plated volume in millilitres.\
\
This calculation will only be presented when the count and experimental inputs are suitable.\
\
\---\
\
\## System Architecture\
\
\`\`\`text\
&#x20;                 USER\
&#x20;                   |\
&#x20;                   v\
&#x20;            REACT FRONTEND\
&#x20;                   |\
&#x20;                   v\
&#x20;             FASTAPI BACKEND\
&#x20;                   |\
&#x20;                   v\
&#x20;            IMAGE VALIDATION\
&#x20;                   |\
&#x20;                   v\
&#x20;          IMAGE PREPROCESSING\
&#x20;                   |\
&#x20;            +------+------+\
&#x20;            \|             |\
&#x20;            v             v\
&#x20;      COLONY DETECTION  IMAGE QUALITY\
&#x20;         MODEL          ASSESSMENT\
&#x20;            \|             |\
&#x20;            +------+------+\
&#x20;                   |\
&#x20;                   v\
&#x20;         DENSITY AND OVERLAP\
&#x20;              ANALYSIS\
&#x20;                   |\
&#x20;                   v\
&#x20;           RELIABILITY ENGINE\
&#x20;                   |\
&#x20;         +---------+---------+\
&#x20;         \|         |         |\
&#x20;         v         v         v\
&#x20;      COUNTABLE  REVIEW   UNCOUNTABLE\
&#x20;         \|         |         |\
&#x20;         +---------+---------+\
&#x20;                   |\
&#x20;                   v\
&#x20;          HUMAN VERIFICATION\
&#x20;                   |\
&#x20;                   v\
&#x20;          RESULT GENERATION\
&#x20;                   |\
&#x20;                   v\
&#x20;         SCIENTIFIC REPORTING\
\`\`\`\
\
\## Technology Stack\
\
\| Layer | Technology |\
\|---|---|\
\| Programming Language | Python |\
\| Deep Learning | PyTorch |\
\| Object Detection | YOLO-based architecture (to be evaluated) |\
\| Image Processing | OpenCV |\
\| Numerical Computing | NumPy, SciPy |\
\| Data Analysis | Pandas, Matplotlib |\
\| Model Evaluation | scikit-learn |\
\| Backend | FastAPI |\
\| API Validation | Pydantic |\
\| Frontend | React, TypeScript, Vite |\
\| Styling | Tailwind CSS, shadcn/ui |\
\| Data Visualization | Recharts |\
\| Database | PostgreSQL / Supabase |\
\| Model Training | Google Colab |\
\| Testing | pytest |\
\| API Testing | Postman |\
\| Version Control | Git and GitHub |\
\
The final model architecture will be selected after evaluating accuracy, inference performance, reliability, and licensing requirements.\
\
\---\
\
\## Dataset\
\
\### Primary Dataset: ADBC\
\
\*\*Annotated Dataset for Deep-Learning-Based Bacterial Colony Detection\*\*\
\
Dataset source: [Figshare – ADBC]\(https\://doi.org/10.6084/m9.figshare.22022540.v3)\
\
Reported dataset characteristics:\
\
\- 369 images.\
\- Approximately 56,865 manually annotated colonies.\
\- 24 bacterial species.\
\- Bounding-box annotations.\
\- Multiple annotation formats.\
\
ADBC will be used as the initial dataset for exploratory analysis, annotation validation, and model development.\
\
\### Dataset Preparation\
\
Before training, the dataset will undergo:\
\
1\. Image integrity validation.\
2\. Annotation format inspection.\
3\. Bounding-box validation.\
4\. Image dimension analysis.\
5\. Colony distribution analysis.\
6\. Visual inspection of annotations.\
7\. Train, validation, and test splitting.\
\
Data splitting will be performed at the original image or plate level to prevent data leakage.\
\
Additional datasets may be incorporated for independent evaluation and generalization testing.\
\
\*\*Dataset licensing:\*\* The original dataset's license and attribution requirements must be followed. Dataset redistribution is not assumed to be permitted.\
\
\---\
\
\## Machine Learning Methodology\
\
The machine-learning pipeline will follow these stages:\
\
\`\`\`text\
Raw Dataset\
&#x20;    |\
&#x20;    v\
Exploratory Data Analysis\
&#x20;    |\
&#x20;    v\
Annotation Validation\
&#x20;    |\
&#x20;    v\
Image Preprocessing\
&#x20;    |\
&#x20;    v\
Dataset Splitting\
&#x20;    |\
&#x20;    v\
Model Training\
&#x20;    |\
&#x20;    v\
Model Validation\
&#x20;    |\
&#x20;    v\
Independent Testing\
&#x20;    |\
&#x20;    v\
Reliability Calibration\
&#x20;    |\
&#x20;    v\
Error Analysis\
\`\`\`\
\
\### Evaluation Metrics\
\
Model performance will be assessed using appropriate metrics:\
\
\| Metric | Purpose |\
\|---|---|\
\| Precision | Measures the proportion of correct detections among predicted detections. |\
\| Recall | Measures the proportion of actual colonies detected. |\
\| F1-score | Balances precision and recall. |\
\| mAP | Evaluates object-detection performance. |\
\| MAE | Measures average absolute colony-count error. |\
\| Count error distribution | Examines how counting errors vary across images. |\
\| Calibration | Evaluates whether confidence estimates correspond to observed correctness. |\
\| Coverage and risk | Evaluates reliability when the system abstains on uncertain images. |\
\
The project will also investigate performance across different image-quality and colony-density conditions.\
\
\---\
\
\## Repository Structure\
\
The planned repository structure is:\
\
\`\`\`text\
BIOCOUNT/\
│\
├── dataset/\
│   ├── raw/\
│   │   └── adbc_dataset/\
│   ├── processed/\
│   └── splits/\
│\
├── notebooks/\
│   ├── 01_dataset_eda.ipynb\
│   ├── 02_data_preprocessing.ipynb\
│   ├── 03_model_training.ipynb\
│   └── 04_model_evaluation.ipynb\
│\
├── ml/\
│   ├── data/\
│   ├── preprocessing/\
│   ├── detection/\
│   ├── evaluation/\
│   └── reliability/\
│\
├── backend/\
│   └── app/\
│       ├── api/\
│       ├── services/\
│       └── schemas/\
│\
├── frontend/\
│\
├── tests/\
│\
├── docs/\
│   └── results/\
│\
├── .gitignore\
└── README.md\
\`\`\`\
\
This structure represents the intended organization and will evolve as components are implemented.\
\
\---\
\
\## Getting Started\
\
\### Prerequisites\
\
\- Python 3.11 or later.\
\- Git.\
\- Node.js and npm (for frontend development).\
\- Google Colab or another supported GPU environment for model training.\
\
\### 1. Clone the Repository\
\
\`\`\`bash\
git clone https\://github.com/YOUR_USERNAME/BIOCOUNT.git\
cd BIOCOUNT\
\`\`\`\
\
\### 2. Create a Python Environment\
\
Windows PowerShell:\
\
\`\`\`powershell\
py -3.11 -m venv .venv\
.venv\Scripts\activate\
\`\`\`\
\
\### 3. Install Initial Data Analysis Dependencies\
\
\`\`\`bash\
python -m pip install --upgrade pip\
\
pip install numpy pandas matplotlib pillow opencv-python scipy scikit-learn jupyter\
\`\`\`\
\
Additional dependencies for model training and backend development will be introduced when those components are implemented.\
\
\### 4. Prepare the Dataset\
\
Download ADBC from:\
\
https\://doi.org/10.6084/m9.figshare.22022540.v3\
\
Extract the dataset into:\
\
\`\`\`text\
dataset/raw/adbc_dataset/\
\`\`\`\
\
Keep the original dataset filenames and annotation references unchanged.\
\
\### 5. Start Dataset Exploration\
\
The first development notebook will be:\
\
\`\`\`text\
notebooks/01_dataset_eda.ipynb\
\`\`\`\
\
It will inspect image properties, annotation integrity, colony distributions, and bounding-box visualizations.\
\
\---\
\
\## Development Roadmap\
\
\| Phase | Work | Status |\
\|---|---|---|\
\| 1 | Project definition and dataset acquisition | Completed |\
\| 2 | Exploratory data analysis | In progress |\
\| 3 | Annotation validation and preprocessing | Planned |\
\| 4 | Dataset splitting | Planned |\
\| 5 | Colony detection model | Planned |\
\| 6 | Model evaluation and error analysis | Planned |\
\| 7 | Image-quality assessment | Planned |\
\| 8 | Reliability and abstention engine | Planned |\
\| 9 | FastAPI backend | Planned |\
\| 10 | React frontend | Planned |\
\| 11 | Human verification workflow | Planned |\
\| 12 | Scientific reporting and integration | Planned |\
\
\---\
\
\## Scientific Considerations and Limitations\
\
BIOCOUNT is an experimental prototype under development.\
\
Some important limitations will need to be investigated:\
\
\- Model performance may vary across bacterial species.\
\- Image acquisition conditions can affect detection quality.\
\- Closely overlapping or confluent colonies may not be individually distinguishable.\
\- Training dataset performance does not guarantee generalization to unseen laboratory conditions.\
\- Automated counts and derived CFU/mL estimates require appropriate experimental validation.\
\
BIOCOUNT is intended as a research and decision-support prototype, not as a replacement for validated laboratory procedures or expert interpretation.\
\
\---\
\
\## Future Scope\
\
Potential extensions include:\
\
\- Additional bacterial colony datasets.\
\- More robust detection and segmentation architectures.\
\- Improved detection of touching colonies.\
\- External laboratory image validation.\
\- More advanced uncertainty calibration.\
\- Additional image-acquisition quality checks.\
\- Reproducible analysis histories.\
\- Expanded laboratory reporting workflows.\
\
\---\
\
\## Contribution\
\
Contributions, feedback, and suggestions are welcome.\
\
Potential areas for contribution include:\
\
\- Computer vision and object detection.\
\- Dataset analysis and validation.\
\- Model evaluation.\
\- Reliability engineering.\
\- Frontend and backend development.\
\- Scientific testing and documentation.\
\
For substantial changes, open an issue or discuss the proposed improvement before submitting a pull request.\
\
\---\
\
\## Acknowledgements\
\
We acknowledge the researchers and dataset creators behind ADBC and the open-source communities maintaining the tools used in this project.\
\
All third-party datasets, libraries, and pretrained models remain subject to their respective licensing and attribution requirements.\
\
\---\
\
\## Project Information\
\
\*\*Project:\*\* BIOCOUNT  \
\*\*Domain:\*\* Artificial Intelligence, Computer Vision, Biotechnology  \
\*\*Focus:\*\* Microbial Colony Detection and Trustworthy AI  \
\*\*Development:\*\* In Progress\
\
\---\
\
\<p align="center">\
&#x20; \<strong>BIOCOUNT\</strong>\<br/>\
&#x20; Detect. Measure. Verify. Know When to Abstain.\
\</p>\

**One correction before publishing:** Replace `YOUR_USERNAME` with your GitHub username. Also, keep the status as *In Progress* until the corresponding components actually work.

Our next file will be `01_dataset_eda.ipynb`, built against the real ADBC annotation structure.
