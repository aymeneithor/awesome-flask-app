# إنشاء مجلد المشروع
mkdir awesome-flask-app
cd awesome-flask-app

# تهيئة Git
git init

# إنشاء بيئة افتراضية (اختياري لكن محترف)
python -m venv venv
source venv/bin/activate  # على Mac/Linux
venv\Scripts\activate     # على Windows

# تثبيت Flask
pip install Flask
pip freeze > requirements.txt# awesome-flask-appfrom flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return "<h1>Welcome to My Awesome Flask App!</h1>"

if __name__ == "__main__":
    app.run(debug=True)# إضافة الملفات
git add .
git commit -m "Initial commit: basic Flask app"

# ربط المستودع المحلي بـ GitHub
git remote add origin https://github.com/aymeneither/awesome-flask-app.git
git branch -M main
git push -u origin main
