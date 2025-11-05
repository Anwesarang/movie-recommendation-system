<h2>🎬 Movie Recommendation System</h2>
A content-based movie recommendation system using machine learning and Streamlit.
It recommends movies based on similarity of genres, overview, cast, crew, keywords, etc.

🚀 Features
✅ Content-based movie recommendations
✅ Machine learning similarity model (cosine similarity)
✅ User-friendly Streamlit web app
✅ Lightweight, fast & easy to run
✅ Clean folder structure & reproducible setup

📂 Project Structure
movie-recommendation-system/
│── models/
│   └── movies.pkl,similarity.pkl
│── dataset/        # not included in repo
│── mrs.ipynb       # model building notebook
│── app.py          # Streamlit app
│── requirements.txt
│── README.md
│── .gitignore


🧠 Tech Stack
Python
Pandas, NumPy
Scikit-Learn
NLTK
Streamlit
Pickle

📦 Installation & Usage
1️⃣ Clone the repository
git clone https://github.com/<your-username>/movie-recommendation-system.git
cd movie-recommendation-system

2️⃣ Create & activate a virtual environment (recommended)
# Windows
python -m venv venv
venv\Scripts\activate

3️⃣ Install dependencies
pip install -r requirements.txt

4️⃣ Run the app
streamlit run app.py


📁 Download Model File (If not included)
Download movies.pkl and place it in:
models/movies.pkl
models/similarity.pkl

🖼️ Demo
(Add screenshot of your UI here later)
🎥 Enter movie → Get recommendations instantly!

