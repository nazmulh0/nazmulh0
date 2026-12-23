# Nazmul Hossain

[LinkedIn](https://linkedin.com/in/nazmulh24) · [Email](mailto:snazmulhossains24@gmail.com) · [AI & ML notebooks](https://github.com/nazmulh0/ai-ml-bootcamp-assignments)

## About me

I build web applications and APIs. I’m working toward becoming a **machine learning engineer** and learning how to evaluate and deploy models through Ostad’s AI & ML Engineering Bootcamp (Batch 9).

On [Khata AI](https://github.com/Sushmoy-Nandi/Build-With-Gemma-Bangladesh), I worked on the [voice entry interface](https://github.com/Sushmoy-Nandi/Build-With-Gemma-Bangladesh/commit/c2e5542acf750c85b88e553ba792e65f0d953d39) that lets shopkeepers record transactions by speaking Bangla. I’d like to build more applications that put the language and computer vision models I study to practical use.

## Selected ML projects

### [IMDB sentiment analysis](https://github.com/nazmulh0/ai-ml-bootcamp-assignments/tree/main/18-imdb-sentiment-analysis)

I compared three ways to represent movie reviews, using logistic regression for each one. On the same 2,000 held-out reviews, **TF-IDF earned the highest F1 score** and took the least time to compute.

| Text representation | Test F1 | Feature extraction |
| --- | ---: | ---: |
| TF-IDF unigrams and bigrams | **0.8703** | **7.62 s** |
| DistilBERT with mean pooling | 0.8414 | 52.33 s |
| Averaged Word2Vec embeddings | 0.8213 | 123.00 s |

### [Heart disease prediction API](https://github.com/nazmulh0/heart-disease-prediction-api)

A random forest scored highest in my five-fold cross-validation of four classifiers. I packaged it with FastAPI and Docker. At startup, the app checks that the API fields follow the same order as the features used for training. This is a course demo for synthetic data only.

[Training notebook](https://github.com/nazmulh0/heart-disease-prediction-api/blob/main/notebooks/train_model.ipynb) · [API tests](https://github.com/nazmulh0/heart-disease-prediction-api/blob/main/tests/test_api.py)

### [People counting and tracking](https://github.com/nazmulh0/ai-ml-bootcamp-assignments/tree/main/16-people-flow-detection)

I used YOLOv8 to detect pedestrians and ByteTrack to follow them across frames. My code uses the direction of each line crossing to count entries and exits. The heatmap below shows where pedestrians spent the most time in the [sample video](https://github.com/nazmulh0/ai-ml-bootcamp-assignments/blob/main/16-people-flow-detection/output_people_flow.mp4).

[![Pedestrian heatmap and video overlay showing 11 entries and 9 exits](https://raw.githubusercontent.com/nazmulh0/ai-ml-bootcamp-assignments/main/16-people-flow-detection/final_heatmap.png)](https://github.com/nazmulh0/ai-ml-bootcamp-assignments/blob/main/16-people-flow-detection/output_people_flow.mp4)

## Tech stack

| Area | Tools I’ve used |
| --- | --- |
| Languages | Python, SQL, C++, JavaScript, TypeScript |
| Data analysis | pandas, NumPy, Matplotlib, Seaborn, Jupyter, Google Colab |
| Machine learning | scikit-learn, TensorFlow, Keras, PyTorch |
| NLP and computer vision | Hugging Face Transformers, Gensim, OpenCV, YOLOv8, ByteTrack |
| APIs and deployment | FastAPI, Pydantic, Django REST Framework, pytest, Docker, Git |
| Web and databases | React, Next.js, PostgreSQL, MySQL |

## Software projects and contributions

- [SnapVerse API](https://github.com/nazmulh0/SnapVerse_API) · I built a Django REST API for posts, threaded comments and private account follow requests.
- [Oneinfo](https://github.com/fksifat/oneinfo_system/pull/150) · I adapted the client profile editor so admins can reorder links using the same controls as clients.
- [ResearchTrack](https://github.com/sushmoynandi/ResearchTrack) · I worked on the landing page and dashboard navigation for a research lab management platform.

<details>
<summary>GitHub activity and achievements</summary>

![Nazmul Hossain's GitHub stats](https://github-readme-stats.vercel.app/api?username=nazmulh0&theme=cobalt2&hide_border=false&include_all_commits=false&count_private=false)<br/>
![GitHub contribution streak](https://streak-stats.demolab.com/?user=nazmulh0&theme=cobalt2&hide_border=false)<br/>
![Most used languages](https://github-readme-stats.vercel.app/api/top-langs/?username=nazmulh0&theme=cobalt2&hide_border=false&include_all_commits=false&count_private=false&layout=compact)

[Pull Shark](https://github.com/nazmulh0?achievement=pull-shark&tab=achievements) · [YOLO](https://github.com/nazmulh0?achievement=yolo&tab=achievements)

</details>
