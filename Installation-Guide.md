Installation Guide

Follow these steps to set up the project locally.

Clone the Repository
bash
git clone https://github.com/dev-tayyabhussain/Task-Management-System-S298187-Muhammad-Tayyab.git
cd repo

Backend Setup (Django)
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

Frontend Setup (React)
cd frontend
npm install
npm start