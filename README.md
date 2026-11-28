 <div align="center">

<img src="assets/banner.png" width="100%" alt="RansomAi Cybersecurity Banner">

# 🛡️ RansomAi

### AI-Powered Ransomware Detection & Response System

**Monitor · Analyze · Detect · Respond**

<p>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/AI-Random_Forest-8B5CF6?style=for-the-badge">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows">
  <img src="https://img.shields.io/badge/GUI-PySide6-41CD52?style=for-the-badge">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge">
  <img src="https://img.shields.io/badge/Security-Defensive-00C853?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-In_Development-orange?style=for-the-badge">
</p>

</div>

---

## 🧭 Navigation

<table>
  <tr>
    <td align="center"><a href="#-overview">📖 Overview</a></td>
    <td align="center"><a href="#-problem-statement">⚠️ Problem</a></td>
    <td align="center"><a href="#-objectives">🎯 Objectives</a></td>
    <td align="center"><a href="#-key-features">⚡ Features</a></td>
    <td align="center"><a href="#-system-architecture">🏗️ Architecture</a></td>
  </tr>
  <tr>
    <td align="center"><a href="#-detection-workflow">🔄 Workflow</a></td>
    <td align="center"><a href="#-machine-learning-model">🧠 AI Model</a></td>
    <td align="center"><a href="#-risk-assessment">🚨 Risk Assessment</a></td>
    <td align="center"><a href="#-technology-stack">🛠️ Tech Stack</a></td>
    <td align="center"><a href="#-project-structure">📂 Structure</a></td>
  </tr>
  <tr>
    <td align="center"><a href="#-installation">⚙️ Installation</a></td>
    <td align="center"><a href="#-execution">▶️ Execution</a></td>
    <td align="center"><a href="#-testing">🧪 Testing</a></td>
    <td align="center"><a href="#-limitations">⚠️ Limitations</a></td>
    <td align="center"><a href="#-future-scope">🚀 Future Scope</a></td>
  </tr>
</table>

---

## 📖 Overview

**RansomAi** is a defensive endpoint security application designed to identify ransomware-like behavior through real-time system monitoring and machine learning-based behavioral analysis.

Rather than depending exclusively on known malware signatures, the system observes process activity and file-system behavior, extracts relevant features, and uses a trained Machine Learning model to identify potentially suspicious patterns.

The system combines monitoring, behavioral analysis, risk assessment, alerting, incident logging, and process-level response into a unified desktop security application.

The goal is to provide an understandable and practical demonstration of how behavioral analytics and machine learning can support ransomware detection.

<details>
<summary><b>🔍 What happens inside RansomAi?</b></summary>

1. Monitors running processes and file-system activity.
2. Collects behavioral telemetry.
3. Converts activity into numerical features.
4. Passes the extracted features to a trained Machine Learning model.
5. Predicts whether the observed behavior is benign or ransomware-like.
6. Calculates a risk score and determines the threat level.
7. Displays alerts and records relevant incidents.
8. Allows controlled process-level response when appropriate.

</details>

---

## ⚠️ Problem Statement

Traditional security approaches may struggle to identify new or modified ransomware variants that do not match previously known signatures.

Ransomware can perform large numbers of file operations within a short period, potentially causing extensive damage before a threat is identified.

RansomAi addresses this challenge by focusing on **behavioral patterns rather than relying solely on static signatures**. It monitors system activity, analyzes behavioral indicators, and uses machine learning to identify suspicious activity and support timely response.

---

## 🎯 Objectives

- Monitor process and file-system activity in real time.
- Collect meaningful behavioral telemetry from system activity.
- Extract numerical features suitable for Machine Learning.
- Classify activity as benign or ransomware-like.
- Calculate threat probability and risk levels.
- Generate alerts when suspicious activity is identified.
- Support controlled process termination with safety checks.
- Maintain incident history and audit records.
- Generate structured forensic reports.
- Provide an intuitive desktop dashboard for monitoring and investigation.

---

## ⚡ Key Features

<table>
<tr>
<td width="50%">

### 📡 Process Monitoring
Collect information about active processes, including PID, name, CPU usage, memory consumption, and process status.

</td>
<td width="50%">

### 📁 File-System Monitoring
Track file events such as creation, modification, deletion, and rename operations.

</td>
</tr>
<tr>
<td width="50%">

### 🧠 AI-Based Detection
Use a trained Random Forest classifier to analyze behavioral patterns and identify ransomware-like activity.

</td>
<td width="50%">

### 📊 Behavioral Feature Extraction
Convert system activity into numerical features using rolling observation windows.

</td>
</tr>
<tr>
<td width="50%">

### 🚨 Threat Assessment
Calculate threat scores and categorize activity into different risk levels.

</td>
<td width="50%">

### 🛑 Process-Level Response
Support controlled process termination with safeguards against terminating protected system processes.

</td>
</tr>
<tr>
<td width="50%">

### 🗄️ Incident Logging
Store detections, relevant telemetry, actions, and incident history using SQLite.

</td>
<td width="50%">

### 📄 Forensic Reports
Generate PDF reports containing incident details and investigation summaries.

</td>
</tr>
<tr>
<td width="50%">

### 🖥️ Desktop Dashboard
Provide a centralized interface for monitoring processes, activity, alerts, incidents, and settings.

</td>
<td width="50%">

### 🧪 Safe Simulation
Generate harmless ransomware-like behavioral patterns in a controlled test environment.

</td>
</tr>
</table>

---

## 🏗️ System Architecture

The system follows a modular architecture in which monitoring components collect activity, the feature extraction engine processes behavioral data, and the ML detector evaluates the resulting features.

```mermaid
flowchart TD
    A["System Activity"] --> B["Monitoring Layer"]

    B --> C["Process Monitor"]
    B --> D["File-System Monitor"]

    C --> E["Telemetry Collection"]
    D --> E

    E --> F["Behavioral Feature Extraction"]
    F --> G["Machine Learning Detection Engine"]

    G --> H["Threat Probability"]
    H --> I["Risk Scoring Engine"]

    I --> J{"Threat Level"}

    J -->|Safe| K["Continue Monitoring"]
    J -->|Suspicious| L["Warning / Alert"]
    J -->|High Risk| M["Incident Response"]

    M --> N["Controlled Process Termination"]
    L --> O["Incident Logging"]
    M --> O
    K --> O

    O --> P["SQLite Database"]
    P --> Q["Dashboard"]
    P --> R["PDF Reports"]
```

<details>
<summary><b>🧩 Architecture components</b></summary>

| Component | Responsibility |
|---|---|
| Process Monitor | Collect process-level telemetry |
| File Monitor | Observe file-system events |
| Feature Extractor | Convert raw events into numerical features |
| ML Detector | Classify behavioral patterns |
| Risk Engine | Assign risk score and severity |
| Response Engine | Support controlled process-level mitigation |
| Database Manager | Store incidents and audit records |
| GUI | Display monitoring and detection information |
| Report Generator | Generate PDF incident reports |

</details>

---

## 🔄 Detection Workflow

RansomAi follows a continuous monitoring and analysis pipeline.

```mermaid
flowchart TD
    A([Start Application]) --> B["Initialize Monitoring"]

    B --> C["Collect Process Activity"]
    B --> D["Collect File Activity"]

    C --> E["Build Behavioral Window"]
    D --> E

    E --> F["Extract Numerical Features"]
    F --> G["ML Model Prediction"]

    G --> H["Calculate Risk Score"]
    H --> I{"Risk Assessment"}

    I -->|Safe| J["Normal Monitoring"]
    I -->|Suspicious| K["Generate Warning"]
    I -->|High / Critical| L["Generate Threat Alert"]

    K --> M["Log Event"]
    L --> N["User Review"]

    N --> O{"Response Approved?"}
    O -->|Yes| P["Attempt Safe Process Termination"]
    O -->|No| Q["Continue Monitoring"]

    P --> M
    Q --> M
    J --> E
    M --> R["Update Incident History"]
    R --> E
```

### 🔬 Behavioral Indicators

The system evaluates behavioral information such as:

- File creation activity
- File modification activity
- File deletion activity
- File renaming activity
- File-operation frequency
- Modification rate
- Rename-to-modification ratios
- Activity across multiple directories
- CPU utilization
- Memory utilization

The combined behavior helps the classifier distinguish normal system activity from suspicious activity patterns.

---

## 🧠 Machine Learning Model

RansomAi uses a **Supervised Machine Learning approach** with a Random Forest Classifier.

The model is trained using labeled behavioral data containing benign and ransomware-like activity patterns.

### Model Pipeline

```mermaid
flowchart LR
    A["Behavioral Dataset"] --> B["Data Preparation"]
    B --> C["Feature Selection"]
    C --> D["Training / Testing Split"]

    D --> E["Random Forest Training"]
    E --> F["Trained Model"]

    F --> G["Behavioral Input"]
    G --> H["Prediction"]

    H --> I["Benign"]
    H --> J["Ransomware-like"]
```

### Why Random Forest?

| Advantage | Description |
|---|---|
| Multiple decision trees | Combines predictions from multiple trees |
| Non-linear learning | Identifies complex relationships between features |
| Robustness | Reduces dependence on one individual decision tree |
| Feature analysis | Supports analysis of feature importance |
| Probability output | Can provide prediction probabilities for downstream risk scoring |
| Suitable for tabular data | Works well with numerical behavioral features |

### Behavioral Features

The model uses numerical features extracted from monitored activity.

<details>
<summary><b>📊 View behavioral feature categories</b></summary>

| Feature Category | Purpose |
|---|---|
| File operation counts | Measure the volume of file activity |
| Modification rate | Identify rapid modification behavior |
| Rename activity | Track changes in file names |
| Rename-modify ratio | Analyze relationships between operation types |
| Directory activity | Observe activity across multiple directories |
| CPU utilization | Measure process computational activity |
| Memory utilization | Monitor process memory consumption |
| Event frequency | Quantify activity within the observation window |

The final feature vector is supplied to the classifier for prediction.

</details>

### Dataset

The project uses a generated behavioral dataset containing benign and ransomware-like activity profiles.

| Dataset | Samples |
|---|---:|
| Training Dataset | 4,800 |
| Testing Dataset | 1,200 |
| **Total** | **6,000** |

The dataset generator creates labeled behavioral patterns for training and testing the detection model.

> **Dataset note:** These samples represent generated behavioral scenarios. Model performance on generated data should not be interpreted as proof of equivalent detection performance against real-world ransomware.

---

## 📈 Model Evaluation

The model is evaluated using standard classification metrics.

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall correct predictions |
| Precision | Measures how many positive predictions were correct |
| Recall | Measures how many actual positive samples were detected |
| F1-Score | Balances precision and recall |
| Confusion Matrix | Shows correct and incorrect classification counts |

### Reported test results

The current project README reports the following results from its evaluation:

<table>
<tr>
<th align="center">Metric</th>
<th align="center">Reported Result</th>
</tr>
<tr>
<td align="center">Accuracy</td>
<td align="center"><b>100%</b></td>
</tr>
<tr>
<td align="center">F1-Score</td>
<td align="center"><b>1.000</b></td>
</tr>
<tr>
<td align="center">False Positives</td>
<td align="center"><b>0 in reported test</b></td>
</tr>
</table>

These results are based on the project's generated test dataset and reported test conditions. They do not establish that the detector will achieve 100% accuracy on real-world endpoints or unseen ransomware.

---

## 🚨 Risk Assessment

The detection output is passed to a risk-scoring engine that categorizes activity into severity levels.

```mermaid
flowchart TD
    A["ML Detection Output"] --> B["Risk Score: 0–100"]

    B --> C{"Risk Level"}

    C -->|0–49| D["SAFE"]
    C -->|50–74| E["SUSPICIOUS"]
    C -->|75–89| F["HIGH RISK"]
    C -->|90–100| G["CRITICAL"]

    D --> H["Continue Monitoring"]
    E --> I["Warning"]
    F --> J["Threat Alert"]
    G --> K["Priority Response"]
```

### Risk levels

<table>
<tr>
<th>Risk Score</th>
<th>Level</th>
<th>Suggested Action</th>
</tr>
<tr>
<td>0–49</td>
<td>🟢 SAFE</td>
<td>Continue monitoring</td>
</tr>
<tr>
<td>50–74</td>
<td>🟡 SUSPICIOUS</td>
<td>Display warning and investigate</td>
</tr>
<tr>
<td>75–89</td>
<td>🟠 HIGH RISK</td>
<td>Generate prominent security alert</td>
</tr>
<tr>
<td>90–100</td>
<td>🔴 CRITICAL</td>
<td>Prioritize investigation and response</td>
</tr>
</table>

Risk thresholds are configurable and should be evaluated against suitable test scenarios.

---

## 🛑 Response Mechanism

When suspicious behavior is detected, the application can initiate a response workflow.

```mermaid
flowchart TD
    A["Threat Alert"] --> B["Identify Target Process"]
    B --> C["Validate Process"]
    C --> D["Check Protected Process Rules"]

    D --> E{"Safe to Attempt?"}

    E -->|No| F["Block Termination"]
    E -->|Yes| G["Request User Confirmation"]

    G --> H{"Approved?"}

    H -->|Yes| I["Attempt Graceful Termination"]
    I --> J{"Process Exited?"}

    J -->|Yes| K["Record Success"]
    J -->|No| L["Controlled Force Termination"]

    H -->|No| M["Record User Decision"]
    F --> N["Log Response"]
    K --> N
    L --> N
    M --> N
```

### Safety mechanisms

- Protected system-process checks
- Process identity validation
- User confirmation for response actions
- Graceful termination attempt
- Controlled fallback handling
- Logging of response attempts and outcomes

Process termination is a mitigation action. It cannot reverse damage already caused by ransomware or guarantee that a system is safe.

---

## 🖥️ Desktop Command Center

RansomAi provides a PySide6-based graphical interface for monitoring system activity and managing detections.

| Dashboard | Description |
|---|---|
| 📊 Dashboard | System overview, monitoring status, metrics and risk visualization |
| ⚙️ Processes | Active process information and controlled process actions |
| 📡 Activity | Live file-system activity stream |
| 🚨 Incidents | Detection records and incident history |
| 📄 Reports | PDF report generation and access |
| 🔧 Settings | Monitoring configuration, thresholds and whitelist controls |

The interface is designed to provide a centralized view of endpoint activity without requiring users to interact directly with multiple monitoring tools.

---

## 🗄️ Database & Incident Logging

RansomAi uses SQLite for local incident storage and auditing.

The database can maintain information such as:

- Incident timestamps
- Process details
- Detection results
- Threat probability and risk score
- Behavioral feature information
- Incident status
- Response actions
- Termination outcomes

SQLite provides a lightweight local database solution without requiring a separate database server.

---

## 📄 Forensic Reporting

The reporting module uses ReportLab to generate PDF reports.

Reports are intended to provide structured incident information for investigation and review, including:

- Incident summary
- Detection timestamp
- Process information
- Risk level
- Detection details
- Response history
- Relevant behavioral information

The reports provide a documented record of the system's detection and response activity.

---

## 🧪 Safe Simulation Environment

RansomAi includes a harmless simulator designed to generate ransomware-like behavioral patterns for testing and demonstration purposes.

The simulator operates inside the dedicated test environment:

```text
test_environment/
```

The purpose is to evaluate monitoring and detection behavior without deploying actual ransomware.

<details>
<summary><b>🧪 What the simulator is intended to test</b></summary>

- Burst file activity
- Rapid file-operation events
- Monitoring event capture
- Behavioral feature extraction
- ML prediction pipeline
- Risk scoring
- Alert generation
- Incident logging

</details>

> ⚠️ The simulator is intended for controlled testing with dummy files. It does not encrypt files or perform destructive actions against personal data.

---

## 🛠️ Technology Stack

<table>
<tr>
<th>Technology</th>
<th>Usage</th>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white"> Python</td>
<td>Core application development</td>
</tr>
<tr>
<td>psutil</td>
<td>Process and system monitoring</td>
</tr>
<tr>
<td>watchdog</td>
<td>File-system event monitoring</td>
</tr>
<tr>
<td>NumPy</td>
<td>Numerical operations</td>
</tr>
<tr>
<td>pandas</td>
<td>Dataset handling and analysis</td>
</tr>
<tr>
<td>scikit-learn</td>
<td>Machine Learning model training and evaluation</td>
</tr>
<tr>
<td>Joblib</td>
<td>Model serialization and loading</td>
</tr>
<tr>
<td>PySide6</td>
<td>Desktop graphical user interface</td>
</tr>
<tr>
<td>Matplotlib</td>
<td>Charts and data visualization</td>
</tr>
<tr>
<td>SQLite</td>
<td>Local incident storage</td>
</tr>
<tr>
<td>ReportLab</td>
<td>PDF report generation</td>
</tr>
</table>

---

## 📂 Project Structure

<details>
<summary><b>📁 Expand project directory</b></summary>

```text
RansomAi/
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
│
├── assets/
│   └── banner.png
│
├── gui/
│   ├── main_window.py
│   ├── alert_dialog.py
│   ├── tray_app.py
│   └── pages/
│       ├── dashboard_page.py
│       ├── processes_page.py
│       ├── activity_page.py
│       ├── incidents_page.py
│       ├── reports_page.py
│       └── settings_page.py
│
├── monitoring/
│   ├── process_monitor.py
│   └── file_monitor.py
│
├── features/
│   └── feature_extractor.py
│
├── ml/
│   ├── detector.py
│   ├── model_manager.py
│   ├── train_model.py
│   └── saved_models/
│       └── ransomware_detector_rf.pkl
│
├── response/
│   └── process_terminator.py
│
├── database/
│   ├── db_manager.py
│   └── incidents.db
│
├── reporting/
│   ├── report_generator.py
│   └── reports/
│
├── simulator/
│   ├── safe_ransomware_simulator.py
│   ├── mock_ransomware_actor.py
│   └── demo_threat_test.py
│
├── datasets/
│   ├── dataset_generator.py
│   ├── training_dataset.csv
│   └── test_dataset.csv
│
├── utils/
│   └── logger.py
│
├── tests/
│   ├── test_unit_core.py
│   ├── test_unit_ml.py
│   ├── test_unit_response.py
│   ├── test_unit_reporting.py
│   ├── benchmark_pipeline.py
│   └── test_integration_phase1_5.py
│
├── logs/
└── test_environment/
```

</details>

---

## ⚙️ Installation

<details>
<summary><b>📋 Step 1 — Clone the repository</b></summary>

```bash
git clone https://github.com/YOUR_USERNAME/RansomAi.git
cd RansomAi
```

Replace `YOUR_USERNAME` with your GitHub username.

</details>

<details>
<summary><b>🐍 Step 2 — Create a virtual environment</b></summary>

**Windows:**

```powershell
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

</details>

<details>
<summary><b>📦 Step 3 — Install dependencies</b></summary>

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

</details>

<details>
<summary><b>🔧 Step 4 — Verify installation</b></summary>

```bash
python --version
pip list
```

Ensure the required packages are installed successfully before launching the application.

</details>

---

## ▶️ Execution

### 1. Launch the Desktop Dashboard

```bash
python app.py
```

### 2. Launch the GUI explicitly

```bash
python app.py --gui
```

### 3. Launch Background System Tray

```bash
python app.py --tray
```

### 4. Run the Interactive Threat Demonstration

```bash
python app.py --test-threat
```

### 5. Run Automated Tests

```bash
python -m unittest discover tests
```

### 6. Run Performance Benchmarks

```bash
python app.py --benchmark
```

<details>
<summary><b>💡 Troubleshooting</b></summary>

**Application does not start**

- Check that the virtual environment is activated.
- Install the required dependencies.
- Verify that the Python version is supported.
- Review application logs.

**Missing package error**

```bash
pip install -r requirements.txt
```

**GUI issues**

Ensure PySide6 is installed correctly and that your environment supports desktop GUI applications.

**Permission errors**

Some process information or termination actions may require elevated permissions. Do not run the application with elevated privileges unless necessary.

</details>

---

## 🧪 Testing

The project includes unit and integration tests covering its core components.

| Test Module | Purpose |
|---|---|
| `test_unit_core.py` | Monitoring and feature extraction |
| `test_unit_ml.py` | Machine Learning pipeline |
| `test_unit_response.py` | Response mechanism and database |
| `test_unit_reporting.py` | PDF reporting |
| `benchmark_pipeline.py` | Pipeline performance |
| `test_integration_phase1_5.py` | Monitoring integration scenarios |

### Run the test suite

```bash
python -m unittest discover tests
```

The current project reports **22 passing tests**. Test results may vary if code, dependencies, or the execution environment changes.

---

## 🔒 Security & Safety

RansomAi is developed as a defensive cybersecurity project.

- No real ransomware payloads are included.
- No file encryption behavior is implemented as part of the simulator.
- Behavioral simulations use a dedicated testing environment.
- Process termination includes protective checks.
- Detection results should be reviewed before taking action.
- Testing should only be conducted on systems you own or are authorized to assess.

The project is intended for educational, defensive, and research purposes.

---

## ⚠️ Limitations

- Machine Learning predictions depend on the quality and diversity of training data.
- Synthetic behavioral datasets may not accurately represent real-world ransomware.
- Legitimate applications can exhibit suspicious behavior and trigger false positives.
- Ransomware may evade detection by exhibiting low-volume or unfamiliar behavior.
- Process termination cannot reverse completed malicious actions.
- Monitoring capabilities may be limited by operating-system permissions.
- Basic file-system monitoring may not reliably identify which process caused every file event.

The system should not be considered a replacement for professional endpoint protection or a complete enterprise security solution.

---

## 🚀 Future Scope

Potential improvements include:

- Testing against more diverse and realistic behavioral datasets
- Improved process-to-file event attribution
- Explainable AI using SHAP
- More advanced anomaly detection
- Adaptive risk thresholds
- Enhanced false-positive reduction
- Additional behavioral indicators
- Improved forensic timeline visualization
- Exportable incident investigation packages
- Further GUI improvements
- Expanded compatibility testing

---

## 👨‍💻 Project Information

| Field | Details |
|---|---|
| Project | RansomAi |
| Domain | Cybersecurity |
| Category | Endpoint Threat Detection |
| Approach | Behavioral Monitoring + Machine Learning |
| ML Algorithm | Random Forest Classifier |
| Language | Python |
| Interface | PySide6 |
| Database | SQLite |
| Platform | Windows-focused desktop application |

---

## 📜 License

This project is licensed under the MIT License. See the [`LICENSE`](LICENSE) file for details.

---

<div align="center">

### 🛡️ RansomAi

**Building smarter defensive systems through behavioral analysis and machine learning.**

*Monitor. Analyze. Detect. Respond.*

</div>
