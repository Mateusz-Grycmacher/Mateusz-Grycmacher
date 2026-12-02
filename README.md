<h1 align="center">Mateusz Grycmacher</h1>
<h3 align="center">Machine Learning Engineer · Computer Vision · LLM Systems · MLOps</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/mateusz-grycmacher/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Open_to-B2B_%26_freelance-2ea44f?style=for-the-badge" alt="Open to B2B and freelance">
</p>

---

I build production AI systems end to end, from data and model design through GPU-optimised inference to serving, monitoring, and the MLOps around them. I have **6 years of experience**, mostly in **computer vision** and increasingly in **LLM-based workflows**. On most projects I was the principal developer, working directly with clients to turn open-ended briefs into delivered products.

My background is in robotics, electrical engineering and mechatronics, so I'm comfortable where models meet physical hardware: industrial PCs, smart cameras, sensors and embedded accelerators.

## 🛠️ Tech stack

**ML & CV:** ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white) ![CUDA](https://img.shields.io/badge/CUDA-76B900?logo=nvidia&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)

**LLM systems:** RAG · embeddings · semantic and hybrid retrieval · AI agents · MCP · evaluation pipelines

**MLOps & serving:** ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?logo=gitlab&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white) ![ClearML](https://img.shields.io/badge/ClearML-1B1B1B) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Helm_/_K8s-326CE5?logo=kubernetes&logoColor=white) ![Ray Tune](https://img.shields.io/badge/Ray_Tune-028CF0?logo=ray&logoColor=white) ![Label Studio](https://img.shields.io/badge/Label_Studio-FF7557)

**Data & tools:** ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![DVC](https://img.shields.io/badge/DVC-13ADC7?logo=dvc&logoColor=white)

## 🏭 Selected production work

Most of my commercial work is under NDA, so here are the problems and results without the code.

| Project | What I did | Result |
|---|---|---|
| **Visual anomaly detection on a production line** | Took a one-class, few-shot anomaly model to production. Rebuilt its training and validation, wrote the data pipeline from scratch, and built the full lifecycle: on-machine data collection, labelling (SAM 2 in Label Studio), retraining and deployment to an industrial PC. | Met **tight real-time latency requirements** for detect-to-stop, with training and inference **optimised directly for the industrial PC**, which **halved training time** |
| **Multi-camera parking occupancy** | Designed an occupancy system for an airport car park with several hundred spaces and 7+ cameras. Fine-tuned YOLOv7 and solved occlusion from oblique camera angles. | Replaced the existing solution in production and **runs reliably across a large car park**, as a CUDA Docker image integrated with legacy infrastructure |
| **AI knowledge retrieval platform** | Built a RAG platform from scratch over **a large corpus of technical PDFs and support tickets**: document processing, embeddings, semantic retrieval, agent orchestration and MCP. Also designed the evaluation framework for ingestion, retrieval and the agent layer. | **Strong retrieval metrics**, even for small, detailed images inside complex technical manuals |
| **AI sales assistant** | Single-handedly built an LLM website chatbot that merges three workflows, connects to the retrieval platform, creates support tickets and filters spam. | **Shipped to production in 3 weeks**, serving as the first chatbot on a newly launched website |
| **Acoustic fault detection** | Sole developer, building the solution independently: measurement method, frequency-domain analysis, statistical model, calibration and inference. Also supported the selection of sensors and actuators for the system. | Model **performed reliably on test data**; designed **test procedures adopted by R&D teams** and **set the direction for the feature's development** |
| **Job acceptance forecasting** | Joined heterogeneous data sources and engineered the team's feature set. Built a gradient-boosting model served via FastAPI, with automated retraining. | Delivered the **best-performing model and feature set, adopted as the final solution** and **deployed to production within the client's architecture** |
| **Edge model optimisation** | Quantised and pruned a **custom** vision model with Vitis AI to fit a smart camera's embedded accelerator. | Ran within the device's memory and compute budget |
| **Esports video analytics** | Built a video pipeline for pro match recordings: detection, multi-object tracking, OCR, clustering and template matching, with parallel CUDA inference. | Reports used by pro teams and **shown on air by Polsat Games** |

## 🔬 Open source

| | Project | Stack |
|---|---|---|
| 🐻 | [**TarMass**](https://github.com/Mateusz-Grycmacher/Tardigrada): a desktop app that detects, classifies and measures tardigrades in microscope images and estimates their biomass. Built with Adam Mickiewicz University and used in glacial field research. | YOLO26-pose, HRNet, Keypoint R-CNN, ONNX, OpenCV, Docker |
| 🎧 | [**Audio Retrieval Desktop**](https://github.com/Mateusz-Grycmacher/Audio-Retrieval-Desktop): fully offline semantic search over recorded lectures, where each result plays from the moment it is spoken. *In progress.* | Whisper, hybrid BM25 + embeddings, RRF, cross-encoder reranking, SQLite FTS5 |
| 🗺️ | [**Neural path planning**](https://github.com/Mateusz-Grycmacher/mapr_project): a U-Net that imitates the RRT* planner on elevation maps. In a single forward pass it predicts paths about as cheap as RRT*'s, a few hundred times faster, benchmarked against the planner itself. | PyTorch, NumPy, ROS, OMPL |
| 🚐 | [**Tank Manager**](https://github.com/Mateusz-Grycmacher/Tank-Manager-Design): an ESP32 water-tank controller for an RV, covering the PCB, firmware, enclosure and a BLE phone app. | KiCad, MicroPython, ESP32 |
| 👁️ | [**Pupil center detection**](https://github.com/Mateusz-Grycmacher/Pupil_center_detection): a desktop app for pupil localisation. | OpenCV, Python |
| 🏆 | [**League Vision Challenge**](https://github.com/Mateusz-Grycmacher/League-Vision-Challenge): detects and counts champion health bars in gameplay footage. **1st place** in the challenge. | YOLOv4, Darknet |

## 🤝 Work with me

I'm available for **B2B contracts** and **freelance projects** in computer vision, LLM/RAG systems, MLOps, and Python backend or automation work. The best way to reach me is a message on [LinkedIn](https://www.linkedin.com/in/mateusz-grycmacher/).
