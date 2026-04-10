Text Classification using Naive Bayes

This project demonstrates how to classify text documents into predefined categories using the Naive Bayes algorithm. It is a simple and efficient approach widely used in Natural Language Processing (NLP).

📌 Project Overview

The model classifies text into the following categories:

💻 Technology
🏏 Sports
🏛 Politics
🎬 Entertainment

It uses Multinomial Naive Bayes, which is well-suited for text data based on word frequency.

⚙️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
📂 Dataset

The dataset contains short text samples labeled into different categories.

Example:

Text	Category
"AI is transforming the world"	Technology
"India won the cricket match"	Sports
🚀 How It Works
Load the dataset
Split into training and testing data
Convert text into numerical features using CountVectorizer
Train model using Multinomial Naive Bayes
Predict categories
Evaluate using accuracy and confusion matrix
📊 Results
Achieved accuracy of around 88%
Confusion matrix used to visualize model performance
🧪 Example Prediction

Input:

"I love artificial intelligence and machine learning"

Output:

Technology
▶️ How to Run
Clone the repository:
git clone (https://github.com/KALPESHM7/Classification-of-Text-Documents-using-Naive-Bayes)
Navigate to the folder:
cd your-repo-name
Install dependencies:
pip install -r requirements.txt
Run the notebook or script:
jupyter notebook
