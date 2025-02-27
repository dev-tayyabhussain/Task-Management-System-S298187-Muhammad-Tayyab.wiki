task-management-system/  
│── backend/                 # Django Backend  
│   ├── manage.py            # Django Project Manager  
│   ├── db.sqlite3           # SQLite Database  
│   ├── requirements.txt     # Dependencies  
│   ├── task_manager/        # Django Main App  
│   │   ├── settings.py      # Django Settings  
│   │   ├── urls.py          # URL Routing  
│   │   ├── wsgi.py          # Web Server Gateway Interface  
│   ├── api/                 # API App  
│   │   ├── models.py        # Database Models  
│   │   ├── serializers.py   # DRF Serializers  
│   │   ├── views.py         # API Logic  
│   │   ├── urls.py          # API Routes  
│   │   ├── permissions.py   # Role-Based Access Control  
│   ├                        # User Authentication  
│   │   ├── models.py        # User Model  
│   │   ├── views.py         # Login, Register, JWT  
│── frontend/                # React Frontend  
│   ├── public/              # Static Public Files  
│   ├── src/                 # React Source Code  
│   │   ├── components/      # Reusable UI Components  
│   │   ├── pages/           # Main Pages (Dashboard, Login, etc.)  
│   │   ├── services/        # API Calls (Axios)  
│   │   ├── store/           # Redux Store (if used)  
│   │   ├── App.js           # Main React Component  
│   │   ├── index.js         # React Entry File  
│   ├── package.json         # Frontend Dependencies  