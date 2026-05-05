Client
↓
API Router
↓
Schema validation
↓
Dependency Injection
↓
AuthService
↓
UserRepository
↓
SQLAlchemy
↓
Database

venv\Scripts\activate

streetmap/
├── backend/
│ ├── app/
│ │ ├── alembic/
│ │ │ └── env.py
│ │ ├── api/
│ │ │ ├── **init**.py
│ │ │ ├── question_routes.py
│ │ │ ├── profile_routes.py
│ │ │ ├── location_routes.py
│ │ │ ├── auth_routes.py
│ │ │ └── answer_routes.py
│ │ ├── core/
│ │ │ ├── **init**.py
│ │ │ ├── security.py
│ │ │ └── config.py
│ │ ├── db/
│ │ │ ├── **init**.py
│ │ │ ├── models.py
│ │ │ └── database.py
│ │ ├── dependencies/
│ │ │ ├── **init**.py
│ │ │ ├── services.py
│ │ │ ├── repositories.py
│ │ │ └── auth.py
│ │ ├── repositories/
│ │ │ ├── **init**.py
│ │ │ ├── user_repository.py
│ │ │ ├── question_repository.py
│ │ │ ├── profile_repository.py
│ │ │ ├── location_repository.py
│ │ │ └── answer_repository.py
│ │ ├── schemas/
│ │ │ ├── **init**.py
│ │ │ ├── user_schema.py
│ │ │ ├── question_schema.py
│ │ │ ├── profile_schema.py
│ │ │ ├── location_schema.py
│ │ │ ├── auth_schema.py
│ │ │ └── answer_schema.py
│ │ ├── services/
│ │ │ ├── **init**.py
│ │ │ ├── user_service.py
│ │ │ ├── question_service.py
│ │ │ ├── profile_service.py
│ │ │ ├── location_service.py
│ │ │ ├── geocoding_service.py
│ │ │ ├── auth_service.py
│ │ │ └── answer_service.py
│ │ ├── **init**.py
│ │ ├── alembic.ini
│ │ ├── app.db
│ │ ├── main.py
│ │ └── requirements.txt
│ ├── Dockerfile
│ ├── init_db.py
│ └── requirements.txt
├── frontend/
│ ├── node_modules/
│ ├──dist/
│ │ ├──assets/
│ │ ├──favicons.svg
│ │ ├──icons.svg
│ │ └──index.html
│ ├── public/
│ │ ├── favicon.svg
│ │ └── icons.svg
│ ├── src/
│ │ ├── assets/
│ │ │ ├── hero.png
│ │ │ ├── react.svg
│ │ │ └── vite.svg
│ │ ├── layout/
│ │ │ └── layout.jsx
│ │ ├── pages/
│ │ │ ├── auth/
│ │ │ │ ├── login.jsx
│ │ │ │ └── register.jsx
│ │ │ ├── map/
│ │ │ │ └── map.jsx
│ │ │ └── questions/
│ │ │ └── questions.jsx
│ │ ├── routes/
│ │ │ ├── hooks/
│ │ │ │ ├── index.js
│ │ │ │ ├── use-active-link.js
│ │ │ │ ├── use-params.js
│ │ │ │ ├── use-pathname.js
│ │ │ │ ├── use-router.js
│ │ │ │ └── use-search-params.js
│ │ │ └── index.jsx
│ │ ├── sections/
│ │ │ ├── auth/
│ │ │ │ ├── model/
│ │ │ │ │ └── auth.schema.js
│ │ │ │ └── view/
│ │ │ │ ├── login-view.jsx
│ │ │ │ └── register-view.jsx
│ │ │ ├── map/
│ │ │ │ ├── ui/
│ │ │ │ │ └── location-picker.jsx
│ │ │ │ └── view/
│ │ │ │ └── map-view.jsx
│ │ │ └── questions/
│ │ │ ├── model/
│ │ │ │ └── questions.schema.js
│ │ │ ├── ui/
│ │ │ │ ├── location-picker.jsx
│ │ │ │ ├── step-location.jsx
│ │ │ │ ├── step-objective.jsx
│ │ │ │ ├── step-skill.jsx
│ │ │ │ ├── stepper-form.jsx
│ │ │ │ └── stepper-personal-info.jsx
│ │ │ └── view/
│ │ │ └── question-view.jsx
│ │ ├── App.css
│ │ ├── App.jsx
│ │ ├── index.css
│ │ └── main.jsx
│ ├── eslint.config.js
│ ├── index.html
│ ├── jsconfig.json
│ ├── package-lock.json
│ ├── package.json
│ ├── README.md
│ └── vite.config.js
└── docker-compose.yml
