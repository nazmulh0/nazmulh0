<p align="center">
  <img src="assets/profile.svg" width="100%" alt="Nazmul Hossain · Software Development and Machine Learning">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nazmulh0/"><img src="assets/linkedin.svg" alt="LinkedIn" height="25"></a>
  <a href="mailto:mail.nazmulh24@gmail.com"><img src="https://img.shields.io/badge/Email-243B53?style=flat&amp;logo=gmail&amp;logoColor=white" alt="Email" height="25"></a>
  <a href="https://github.com/nazmulh0/ai-ml-bootcamp-assignments"><img src="https://img.shields.io/badge/ML%20notebooks-136F68?style=flat&amp;logo=github&amp;logoColor=white" alt="ML notebooks" height="25"></a>
</p>

## About Me

I build web applications and APIs, and I’m working toward a career in **machine learning engineering**. At Ostad’s AI & ML Engineering Bootcamp (Batch 9), I’m learning how to evaluate models and deploy them as services.

On [Khata AI](https://github.com/Sushmoy-Nandi/Build-With-Gemma-Bangladesh), I worked on the [voice entry interface](https://github.com/Sushmoy-Nandi/Build-With-Gemma-Bangladesh/commit/c2e5542acf750c85b88e553ba792e65f0d953d39) that lets shopkeepers record transactions by speaking Bangla. I’d like to build more tools like this using natural language processing and computer vision.

## Tech Stack

| Area | Languages and tools |
| --- | --- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-17283C?style=flat&logo=python&logoColor=70BBFF) ![SQL](https://img.shields.io/badge/SQL-17283C?style=flat&logo=sqlite&logoColor=84CFFF) ![C](https://img.shields.io/badge/C-17283C?style=flat&logo=c&logoColor=9DB8FC) ![C++](https://img.shields.io/badge/C%2B%2B-17283C?style=flat&logo=cplusplus&logoColor=81B8FF) ![Java](https://img.shields.io/badge/Java-17283C?style=flat&logo=openjdk&logoColor=FFAB6F) ![Dart](https://img.shields.io/badge/Dart-17283C?style=flat&logo=dart&logoColor=5AC8FD) |
| **Data analysis** | ![pandas](https://img.shields.io/badge/pandas-17283C?style=flat&logo=pandas&logoColor=E8B1FF) ![NumPy](https://img.shields.io/badge/NumPy-17283C?style=flat&logo=numpy&logoColor=58CDFF) ![Matplotlib](assets/matplotlib.svg) ![Seaborn](assets/seaborn.svg) |
| **Machine learning** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-17283C?style=flat&logo=scikitlearn&logoColor=FFAD55) ![PyTorch](https://img.shields.io/badge/PyTorch-17283C?style=flat&logo=pytorch&logoColor=FF795F) ![TensorFlow](https://img.shields.io/badge/TensorFlow-17283C?style=flat&logo=tensorflow&logoColor=FFA046) ![Keras](https://img.shields.io/badge/Keras-17283C?style=flat&logo=keras&logoColor=FF6868) |
| **NLP and vision** | ![Hugging Face Transformers](https://img.shields.io/badge/Hugging%20Face%20Transformers-17283C?style=flat&logo=huggingface&logoColor=FFDA55) ![Gensim](assets/gensim.svg) ![OpenCV](https://img.shields.io/badge/OpenCV-17283C?style=flat&logo=opencv&logoColor=7BE69B) ![YOLOv8](https://img.shields.io/badge/YOLOv8-17283C?style=flat&logo=yolo&logoColor=70DDF4) ![ByteTrack](assets/bytetrack.svg) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-17283C?style=flat&logo=fastapi&logoColor=50E2C1) ![Pydantic](https://img.shields.io/badge/Pydantic-17283C?style=flat&logo=pydantic&logoColor=FF7FB6) ![Django](https://img.shields.io/badge/Django-17283C?style=flat&logo=django&logoColor=63DEAA) ![Django REST Framework](https://img.shields.io/badge/Django%20REST%20Framework-17283C?style=flat&logo=django&logoColor=5FE0A1) |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-17283C?style=flat&logo=html5&logoColor=FF845B) ![CSS3](https://img.shields.io/badge/CSS3-17283C?style=flat&logo=css&logoColor=A7A6FF) ![JavaScript](https://img.shields.io/badge/JavaScript-17283C?style=flat&logo=javascript&logoColor=F7DF1E) ![TypeScript](https://img.shields.io/badge/TypeScript-17283C?style=flat&logo=typescript&logoColor=60ACFF) ![React](https://img.shields.io/badge/React-17283C?style=flat&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-17283C?style=flat&logo=nextdotjs&logoColor=white) |
| **Databases and deployment** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17283C?style=flat&logo=postgresql&logoColor=78BBF4) ![MySQL](https://img.shields.io/badge/MySQL-17283C?style=flat&logo=mysql&logoColor=6AD2F7) ![Docker](https://img.shields.io/badge/Docker-17283C?style=flat&logo=docker&logoColor=57B6FF) |
| **Development and design** | ![Jupyter](https://img.shields.io/badge/Jupyter-17283C?style=flat&logo=jupyter&logoColor=FF9759) ![Google Colab](https://img.shields.io/badge/Google%20Colab-17283C?style=flat&logo=googlecolab&logoColor=FFC554) ![Git](https://img.shields.io/badge/Git-17283C?style=flat&logo=git&logoColor=FF825B) ![pytest](https://img.shields.io/badge/pytest-17283C?style=flat&logo=pytest&logoColor=67CFFF) ![Canva](assets/canva.svg) |

## Selected ML Projects

### [IMDB sentiment analysis](https://github.com/nazmulh0/ai-ml-bootcamp-assignments/tree/main/18-imdb-sentiment-analysis)

I trained logistic regression classifiers on TF-IDF features, Word2Vec embeddings from Gensim and DistilBERT embeddings from Hugging Face. On the same 2,000 held-out reviews, **TF-IDF earned the highest F1 score** and took the least time to compute.

| Text representation | Test F1 | Feature extraction |
| --- | ---: | ---: |
| TF-IDF unigrams and bigrams | **0.8703** | **7.62 s** |
| DistilBERT with mean pooling | 0.8414 | 52.33 s |
| Averaged Word2Vec embeddings | 0.8213 | 123.00 s |

I used Matplotlib and Seaborn to compare the classifiers and inspect classification errors.

### [Heart disease prediction API](https://github.com/nazmulh0/heart-disease-prediction-api)

A random forest scored highest in my five-fold cross-validation of four classifiers. I packaged it with FastAPI and Docker. At startup, the app checks that the API fields follow the same order as the features used for training. This is a course demo for synthetic data only.

[Training notebook](https://github.com/nazmulh0/heart-disease-prediction-api/blob/main/notebooks/train_model.ipynb) · [API tests](https://github.com/nazmulh0/heart-disease-prediction-api/blob/main/tests/test_api.py)

### [People counting and tracking](https://github.com/nazmulh0/ai-ml-bootcamp-assignments/tree/main/16-people-flow-detection)

I used YOLOv8 to detect pedestrians and ByteTrack to follow them across frames. Each time a pedestrian crosses a counting line, their direction determines whether the tracker records an entry or an exit. The heatmap below shows where pedestrians spent the most time in the [sample video](https://github.com/nazmulh0/ai-ml-bootcamp-assignments/blob/main/16-people-flow-detection/output_people_flow.mp4).

[![Pedestrian heatmap and video overlay showing 11 entries and 9 exits](https://raw.githubusercontent.com/nazmulh0/ai-ml-bootcamp-assignments/main/16-people-flow-detection/final_heatmap.png)](https://github.com/nazmulh0/ai-ml-bootcamp-assignments/blob/main/16-people-flow-detection/output_people_flow.mp4)

## Software Projects and Contributions

- [SnapVerse API](https://github.com/nazmulh0/SnapVerse_API) · I built a Django REST API for posts, threaded comments and private account follow requests.
- [Oneinfo](https://github.com/fksifat/oneinfo_system/pull/150) · I adapted the client profile editor so admins can reorder links using the same controls as clients.
- [ResearchTrack](https://github.com/sushmoynandi/ResearchTrack) · I worked on the landing page and dashboard navigation for a research lab management platform.

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=nazmulh0&amp;show_icons=true&amp;bg_color=0F2034&amp;title_color=69E5CD&amp;text_color=E4EDF8&amp;icon_color=8BBEFF&amp;border_color=29425C&amp;border_radius=10" alt="GitHub contributions and activity" height="165">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nazmulh0&amp;layout=compact&amp;card_width=320&amp;langs_count=6&amp;bg_color=0F2034&amp;title_color=69E5CD&amp;text_color=E4EDF8&amp;icon_color=8BBEFF&amp;border_color=29425C&amp;border_radius=10" alt="Most used languages in public repositories" height="165">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=nazmulh0&amp;background=0F2034&amp;border=29425C&amp;stroke=29425C&amp;ring=69E5CD&amp;fire=FFB566&amp;currStreakNum=E4EDF8&amp;sideNums=E4EDF8&amp;currStreakLabel=69E5CD&amp;sideLabels=E4EDF8&amp;dates=A9C3DA&amp;border_radius=10" alt="GitHub contribution streak" width="495">
</p>

<p align="center">
  <a href="https://github.com/nazmulh0?achievement=pull-shark&amp;tab=achievements"><img src="https://github.githubassets.com/assets/pull-shark-bronze-a37accb528d1.png" width="72" alt="Pull Shark achievement"></a>
  <a href="https://github.com/nazmulh0?achievement=yolo&amp;tab=achievements"><img src="https://github.githubassets.com/assets/yolo-default-be0bbff04951.png" width="72" alt="YOLO achievement"></a>
</p>
