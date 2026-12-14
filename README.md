<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Prabhu Rajendran — Data Scientist · ML · NLP · Forecasting · Optimisation" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tagline-dark.svg">
    <img alt="Turning messy data into decisions / NLP, topic models, named entities / Forecasting and optimisation in Python / Honest baselines, tested pipelines" src="assets/tagline-light.svg">
  </picture>
</p>

<p>
  <a href="https://www.linkedin.com/in/prabhurajendran14"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-prabhurajendran14-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:prabhurajendran14.uk@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-get%20in%20touch-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
  <img alt="Location" src="https://img.shields.io/badge/Leeds-United%20Kingdom-555?style=flat-square&logo=googlemaps&logoColor=white">
  <img alt="Open to work" src="https://img.shields.io/badge/Open%20to-data%20%26%20analyst%20roles-2ea44f?style=flat-square">
</p>

### 👋 Hi, I'm Prabhu

I turn messy real-world data into models people can trust and decisions they can act on. My work spans **machine learning, NLP, time-series forecasting and mathematical optimisation**, and I care about the unglamorous parts too: reproducible pipelines, honest baselines, tests and clear write-ups.

- 🎓 **MSc Data Science** (Merit) — Lancaster University
- 🎓 **BSc Information Systems Management** (First Class with Distinction)
- 🔭 Currently building portfolio case studies in **energy optimisation** and **applied NLP**
- ☁️ Learning **Microsoft Azure** (AZ-900 Fundamentals)

---

### 🛠️ Toolkit

<p>
  <img alt="Tech stack" src="https://skillicons.dev/icons?i=python,r,postgres,azure,git,github,githubactions,vscode,linux&perline=9">
</p>

| Area | Tools |
| --- | --- |
| **Data & analysis** | Python · pandas · NumPy · SQL · R · Excel |
| **Machine learning** | scikit-learn · TensorFlow · NLP · SARIMAX / time-series |
| **Optimisation** | SciPy · HiGHS linear programming · sensitivity analysis |
| **Visualisation & BI** | Power BI · Matplotlib · dashboards and reporting |
| **Engineering practice** | Git · GitHub Actions CI · uv · Ruff · pytest · reproducible results |

---

### 🚀 Featured projects

<sub>Click <b>Read more</b> on any project for the problem, approach, result and a chart.</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/prabhurajendran-14/renewable-hydrogen-optimisation">⚡ Renewable Hydrogen Optimisation</a></h4>
      Schedules an electrolyser against variable renewable power and time-varying prices using linear programming, with fair baselines and a cost-aware objective.
      <br><br>
      <img alt="Python" src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white">
      <img alt="SciPy" src="https://img.shields.io/badge/-SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white">
      <img alt="LP" src="https://img.shields.io/badge/-Linear%20Programming-orange?style=flat-square">
      <img alt="CI" src="https://img.shields.io/badge/-CI%20tested-2088FF?style=flat-square&logo=githubactions&logoColor=white">
      <br><br>
      <sub>−56% power ramping for −3.4% hydrogen · −32% electricity cost per kg (synthetic scenario)</sub>
      <details>
        <summary><b>Read more</b></summary>
        <br>
        <b>Problem.</b> Renewable power is variable, but electrolysers degrade when their load swings sharply. How should one be scheduled across a day?<br><br>
        <b>Approach.</b> A 96-interval linear programme solved with HiGHS, with ramping penalties modelled using auxiliary variables. It is compared against naive and ramp-limited baselines, with a sensitivity sweep over the smoothness weight.<br><br>
        <b>Result.</b> The smoothness-aware schedule cuts ramping by 56% for 3.4% less hydrogen. The cost-aware schedule cuts electricity cost per kg by 32%.<br><br>
        <img src="https://raw.githubusercontent.com/prabhurajendran-14/renewable-hydrogen-optimisation/main/results/figures/schedule_comparison.png" alt="Electrolyser schedules compared" width="100%">
      </details>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/prabhurajendran-14/bbc-news-nlp">📰 BBC News NLP</a></h4>
      Splits 2,225 BBC articles into fine-grained subcategories with BERTopic, identifies people in the news and their jobs from context, and extracts April events, each with measured accuracy.
      <br><br>
      <img alt="BERTopic" src="https://img.shields.io/badge/-BERTopic-6f42c1?style=flat-square">
      <img alt="spaCy" src="https://img.shields.io/badge/-spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white">
      <img alt="NLP" src="https://img.shields.io/badge/-NLP-FF6F00?style=flat-square">
      <img alt="CI" src="https://img.shields.io/badge/-CI%20tested-2088FF?style=flat-square&logo=githubactions&logoColor=white">
      <br><br>
      <sub>90% subcategory accuracy · 88% job accuracy on manual spot-checks</sub>
      <details>
        <summary><b>Read more</b></summary>
        <br>
        <b>Problem.</b> Five broad news categories hide many finer topics, and people are named without saying what they do.<br><br>
        <b>Approach.</b> BERTopic is fitted once per category and topics are named from their keywords. Jobs are read from role cues around each name ("<i>Chancellor</i> Gordon Brown"), and April events are extracted at sentence level.<br><br>
        <b>Result.</b> Version 1 had attached names to the wrong clusters; the fix raised spot-checked labelling accuracy from 22% to 90%.<br><br>
        <img src="https://raw.githubusercontent.com/prabhurajendran-14/bbc-news-nlp/main/docs/figures/subcategories.png" alt="Articles per discovered subcategory" width="100%">
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/prabhurajendran-14/cyberbullying-detection">🛡️ Cyberbullying Detection</a></h4>
      MSc dissertation: classifies tweets into six types of cyberbullying (age, ethnicity, gender, religion, other, none) with a CNN, a BiLSTM and TF-IDF models, evaluated on a clean held-out test set.
      <br><br>
      <img alt="TensorFlow" src="https://img.shields.io/badge/-Keras%20%2F%20TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white">
      <img alt="scikit-learn" src="https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
      <img alt="NLP" src="https://img.shields.io/badge/-NLP-FF6F00?style=flat-square">
      <br><br>
      <sub>Best macro F1 0.853 on 6,431 unseen tweets · F1 &gt; 0.95 on age, ethnicity and religion</sub>
      <details>
        <summary><b>Read more</b></summary>
        <br>
        <b>Problem.</b> Moderators need to know not just whether a tweet is abusive, but who it targets.<br><br>
        <b>Approach.</b> Tweets are cleaned and de-duplicated, then split 70/15/15 before any modelling. A random forest, logistic regression, CNN and BiLSTM are compared on the same held-out tweets.<br><br>
        <b>Result.</b> Targeted abuse is easy to detect (F1 above 0.95). "Other" vs "not cyberbullying" is the hard boundary, and TF-IDF models match or beat the deep models.<br><br>
        <img src="https://raw.githubusercontent.com/prabhurajendran-14/cyberbullying-detection/main/results/figures/per_class_f1.png" alt="Per-class F1 by model" width="100%">
      </details>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/prabhurajendran-14/decision-tree-from-scratch">🌳 Decision Tree from Scratch</a></h4>
      A CART decision tree in plain NumPy (Gini/entropy, depth and leaf limits), benchmarked against scikit-learn over 840 paired runs on Iris and Glass.
      <br><br>
      <img alt="NumPy" src="https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white">
      <img alt="pytest" src="https://img.shields.io/badge/-pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
      <img alt="CI" src="https://img.shields.io/badge/-CI%20tested-2088FF?style=flat-square&logo=githubactions&logoColor=white">
      <br><br>
      <sub>Matches scikit-learn's root split exactly · same accuracy on Glass</sub>
      <details>
        <summary><b>Read more</b></summary>
        <br>
        <b>Problem.</b> Does a hand-written tree really behave like the library version?<br><br>
        <b>Approach.</b> Exhaustive midpoint splits and stopping rules, with 18 tests. Both trees are benchmarked on identical stratified splits over 10 seeds, then compared with a paired Wilcoxon test.<br><br>
        <b>Result.</b> The two are equivalent up to tie-breaking (mean accuracy 0.936 vs 0.938 on Iris, identical on Glass). scikit-learn is 10–60× faster.<br><br>
        <img src="https://raw.githubusercontent.com/prabhurajendran-14/decision-tree-from-scratch/main/results/figures/accuracy_by_depth.png" alt="Accuracy by depth" width="100%">
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/prabhurajendran-14/basel-climate-data-mining">🌦️ Basel Climate Data Mining</a></h4>
      Clusters ten years of daily Basel weather with k-means, a Gaussian mixture and DBSCAN, and classifies vehicles in video from their bounding boxes.
      <br><br>
      <img alt="scikit-learn" src="https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
      <img alt="Clustering" src="https://img.shields.io/badge/-Clustering-0E7490?style=flat-square">
      <img alt="PCA" src="https://img.shields.io/badge/-PCA-475569?style=flat-square">
      <br><br>
      <sub>k-means finds three readable weather types · 99.5% classification accuracy</sub>
      <details>
        <summary><b>Read more</b></summary>
        <br>
        <b>Problem.</b> Are there natural "kinds of day" in the weather data?<br><br>
        <b>Approach.</b> Standardised daily means are projected to two principal components. The number of clusters is chosen by silhouette and Davies–Bouldin, and classifiers are compared with repeated cross-validation.<br><br>
        <b>Result.</b> The clusters are warm sunny days, stormy days and calm grey winter days. DBSCAN shows the data has no density gaps.<br><br>
        <img src="https://raw.githubusercontent.com/prabhurajendran-14/basel-climate-data-mining/main/results/figures/clusters.png" alt="Clusters on the first two principal components" width="100%">
      </details>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://prabhurajendran-14.github.io">🌐 Portfolio site</a></h4>
      All of these projects in one place, with interactive charts, my background and how to get in touch.
      <br><br>
      <a href="https://prabhurajendran-14.github.io"><img alt="Visit site" src="https://img.shields.io/badge/Visit-prabhurajendran--14.github.io-7c3aed?style=for-the-badge&logo=githubpages&logoColor=white"></a>
    </td>
  </tr>
</table>

---

### 🤝 Let's talk

I'm looking for **data analyst, data scientist and research analyst roles** in the UK — universities, the public sector, the NHS and industry. If you're working on something where careful analysis matters, I'd be glad to hear from you on [LinkedIn](https://www.linkedin.com/in/prabhurajendran14) or by [email](mailto:prabhurajendran14.uk@gmail.com).
