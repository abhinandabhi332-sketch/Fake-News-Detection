# 📰 Fake News Detection Using Naive Bayes

## 📌 Project Overview

The **Fake News Detection System** is a Machine Learning project designed to identify whether a news article is REAL or FAKE.

In today's digital world, fake news spreads rapidly through social media and online platforms. This project uses the **Naive Bayes Algorithm** to analyse news content and classify it into real and fake categories.

The main objective is to reduce the spread of misinformation and promote reliable information sharing.

## 🎯 Objectives

- To identify fake and real news articles.
- To understand the application of Machine Learning in text classification.
- To train a model using the Naive Bayes algorithm.
- To promote awareness about online misinformation.

## 📂 Dataset Description

This project uses the **WELFake Dataset**.

- Total Records: 72,134
- Columns: ID, Title, Text, Label
- Real News: 0
- Fake News: 1

The dataset is used to train and test the machine learning model.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Handling |
| Scikit-learn | Machine Learning |
| CountVectorizer | Text Feature Extraction |
| Google Colab | Development Environment |

## 🧠 Algorithm Used

**Multinomial Naive Bayes**

Naive Bayes is a supervised machine learning algorithm based on Bayes' theorem. It is commonly used for text classification tasks.

In this project, Multinomial Naive Bayes is used to classify news articles based on their text content.

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the WELFake dataset.
3. Explore the dataset.
4. Separate input features and target labels.
5. Split the dataset into training and testing sets.
6. Convert text into numerical features using CountVectorizer.
7. Build and train the Multinomial Naive Bayes model.
8. Evaluate model performance.
9. Predict whether news content is real or fake.

## 📊 Model Performance

- Algorithm: Multinomial Naive Bayes
- Dataset: WELFake
- Reported Accuracy: **88.89%**

## 📁 Project Structure

```text
Fake-News-Detection/
│
├── NAIVE_BAYES_PROJECT.ipynb
├── README.md
└── WELFake_Dataset.csv
```

*Note: The dataset file should be added separately if you want the project to run directly from the repository.*

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the notebook using Google Colab.
3. Upload the WELFake dataset.
4. Update the dataset file path in the notebook.
5. Run all the cells.
6. View the model evaluation and prediction results.

## 🔮 Future Enhancements

- Develop a user-friendly web interface.
- Integrate real-time news classification.
- Explore advanced machine learning and NLP techniques.
- Improve model performance.

## 🎓 Conclusion

This project demonstrates how Machine Learning can be used to identify fake and real news articles. By applying the Naive Bayes algorithm to the WELFake dataset, the system achieves approximately 88.89% accuracy.

It also provides practical experience in Python programming, text classification, and machine learning model development.

---

## 👨‍💻 Author

**Abhin
