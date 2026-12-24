<h1 align="center">Hi, I'm Bharat 👋</h1>

<p align="center">
  I'm a computer science master's student at UIUC. I build AI agents, train models and dig through data.<br>
  I'm looking for a <b>Summer 2027 internship</b> in AI, machine learning or data.
</p>

<p align="center">
  <a href="https://kaushik018.github.io/BharatSharma.github.io/"><img src="https://img.shields.io/badge/Portfolio-24292F?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://kaushik018.github.io/BharatSharma.github.io/Bharat_Resume.pdf"><img src="https://img.shields.io/badge/Resume-1F883D?style=for-the-badge" alt="Resume"></a>
  <a href="https://www.linkedin.com/in/bharat-sharma1"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:bharat.sharma.cs05@gmail.com"><img src="https://img.shields.io/badge/Email-D1242F?style=for-the-badge" alt="Email"></a>
</p>

```console
$ git log --graph bharat

*   Dec 2027  UIUC: finish a master's in CS
|\
| * Jun 2027  internship: AI, machine learning or data   <- still open
|/
*   Aug 2026  UIUC: start a master's in CS
|\
| * Nov 2025  Modela: start the company, build chatbots for small businesses
|/
*   Aug 2025  Toledo: finish a BS in CS and engineering
|\
| * Jun 2025  ARK Infosolutions: build a talking AI interviewer
| * May 2024  Toledo: research health sensors and ESP32 boards
|/
*   Aug 2023  Toledo: transfer in to finish the degree
|\
| * Jun 2023  Park Place Technologies: connect Azure to security tools
|/
*   Sep 2021  Thapar: start college in India
```

## Code worth opening

My [portfolio](https://kaushik018.github.io/BharatSharma.github.io/) has the demos. This page is for people who'd rather read the code.

### 📞 [Intelligent Agent Escalation Platform](https://github.com/kaushik018/Intelligent-Agent-Escalation-Platform)

A voice agent that takes calls for a made-up salon and asks a person when it gets stuck. Start with [`knowledge.py`](https://github.com/kaushik018/Intelligent-Agent-Escalation-Platform/blob/main/backend/knowledge.py), which finds saved answers by meaning, then [`test_busy_line.py`](https://github.com/kaushik018/Intelligent-Agent-Escalation-Platform/blob/main/backend/tests/test_busy_line.py), which rings it 100 times at once. Built with LiveKit, the OpenAI API, FastAPI and React.

[![Right answer in the top 5: 90%](https://img.shields.io/badge/right_answer_in_top_5-90%25-1F883D)](https://github.com/kaushik018/Intelligent-Agent-Escalation-Platform#results) [![With keyword search: 58%](https://img.shields.io/badge/with_keyword_search-58%25-6E7781)](https://github.com/kaushik018/Intelligent-Agent-Escalation-Platform#results) [![100 test calls at once: 100 answered](https://img.shields.io/badge/100_test_calls_at_once-100_answered-1F883D)](https://github.com/kaushik018/Intelligent-Agent-Escalation-Platform#results)

### 💳 [CrePI](https://github.com/kaushik018/CrePI)

A credit model that gives its reasons. [`train_model.py`](https://github.com/kaushik018/CrePI/blob/main/credit-score-backend/ml_model/train_model.py) trains and tests it on 30,000 real credit card records. [`scorer.py`](https://github.com/kaushik018/CrePI/blob/main/credit-score-backend/ml_model/scorer.py) turns its output into a score, the reasons behind it and a plan to raise it. Built with scikit-learn, FastAPI and React.

[![Accuracy: 82%](https://img.shields.io/badge/accuracy-82%25-1F883D)](https://github.com/kaushik018/CrePI#results) [![Guessing everyone pays: 78%](https://img.shields.io/badge/guessing_everyone_pays-78%25-6E7781)](https://github.com/kaushik018/CrePI#results) [![ROC-AUC: 0.73](https://img.shields.io/badge/ROC--AUC-0.73-0969DA)](https://github.com/kaushik018/CrePI#results)

### ⚖️ [Asymmetric Fallacy Detection](https://github.com/jainatharva21/Asymmetric-Fallacy-Detection)

Five of us tested whether language models are harsher on arguments they disagree with. They are. I wrote the rules for the test: the [codebook](https://github.com/jainatharva21/Asymmetric-Fallacy-Detection/blob/main/R2%20Documents/Fallacy%20Codebook%20v1.md) of six fallacies and the [protocol](https://github.com/jainatharva21/Asymmetric-Fallacy-Detection/blob/main/R2%20Documents/Stance%20Measurement%20Protocol%20v1.md) for measuring what each model believes. Built with PyTorch and Hugging Face.

[![Biased: 8 of 8 models](https://img.shields.io/badge/biased-8_of_8_models-D1242F)](https://github.com/jainatharva21/Asymmetric-Fallacy-Detection#results) [![Opposing arguments flagged: 44 to 48 percentage points more often](https://img.shields.io/badge/opposing_arguments_flagged-44_to_48_points_more_often-D1242F)](https://github.com/jainatharva21/Asymmetric-Fallacy-Detection#results)

### 🚌 [MTD Route Reliability](https://mtd-reliability-tl22hufhdq-uc.a.run.app)

A live app by four of us that shows how weather affects the buses in Champaign-Urbana. The [reliability page](https://mtd-reliability-tl22hufhdq-uc.a.run.app/reliability) runs on SQL I wrote. Built with MySQL on Google Cloud.

[![Departures: more than 670,000](https://img.shields.io/badge/departures-670,000%2B-0969DA)](https://mtd-reliability-tl22hufhdq-uc.a.run.app/reliability) [![Rain adds 13 seconds](https://img.shields.io/badge/rain_adds-13_seconds-0969DA)](https://mtd-reliability-tl22hufhdq-uc.a.run.app/reliability)

Also on here: [BiteBot](https://github.com/kaushik018/BiteBot), an iPhone app that helps you pick a restaurant over chat, and [Snaplate](https://github.com/kaushik018/Snaplate), which finds license plates on a webcam.

## Tools

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square" alt="SQL">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Java-437291?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"><br>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"><br>
  <img src="https://img.shields.io/badge/LLMs-8250DF?style=flat-square" alt="LLMs">
  <img src="https://img.shields.io/badge/RAG-8250DF?style=flat-square" alt="RAG">
  <img src="https://img.shields.io/badge/AI_agents-8250DF?style=flat-square" alt="AI agents">
  <img src="https://img.shields.io/badge/LLM_evaluation-8250DF?style=flat-square" alt="LLM evaluation">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/OpenAI_API-10A37F?style=flat-square" alt="OpenAI API"><br>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square" alt="AWS">
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud">
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square" alt="Azure">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square" alt="MySQL">
</p>
