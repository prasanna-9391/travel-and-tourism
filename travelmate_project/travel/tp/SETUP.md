# 🚀 QUICK SETUP GUIDE - TravelMate

Follow these steps to get TravelMate running in 5 minutes!

## Prerequisites
- Python 3.8+
- pip installed

## 📋 Quick Setup (5 Steps)

### Step 1: Navigate to Project
```bash
cd travelmate_project
```

### Step 2: Create Virtual Environment
```bash
# Windows
python -m venv env
env\Scripts\activate

# macOS/Linux
python3 -m venv env
source env/bin/activate
```

### Step 3: Install Dependencies
```bash
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

### Step 4: Setup Database & Create Admin
```bash
python manage.py migrate
python manage.py createsuperuser
```

Follow prompts to create admin account:
- Username: admin
- Email: admin@example.com
- Password: (choose a strong password)

### Step 5: Run Server
```bash
python manage.py runserver
```

## ✅ Access Application

Open browser and go to:

| Component | URL |
|-----------|-----|
| **Home Page** | http://127.0.0.1:8000/ |
| **Admin Panel** | http://127.0.0.1:8000/admin/ |
| **API** | http://127.0.0.1:8000/api/destinations/ |

## 📝 Add Sample Data

### Via Admin Panel:
1. Go to http://127.0.0.1:8000/admin/
2. Login with superuser credentials
3. Click "Add Destination"
4. Fill details and save

**Sample Destination:**
- Name: Paris
- Country: France
- Description: Beautiful city with iconic landmarks
- Price: 50000
- Duration: 5 Days

### Via Django Shell:
```bash
python manage.py shell

from tourism.models import Destination
Destination.objects.create(
    name="Thailand",
    country="Thailand", 
    description="Tropical paradise",
    price=35000,
    duration="7 Days"
)

exit()
```

## 🧪 Test Complete Flow

1. **Register:** http://127.0.0.1:8000/register/
2. **Login:** http://127.0.0.1:8000/login/
3. **Browse:** Home page shows destinations
4. **Book:** Click destination → Select package → Book
5. **Dashboard:** View your bookings at /dashboard/

## 🛑 Troubleshooting

### Port Already In Use?
```bash
python manage.py runserver 8001
```

### Permission Error on Linux/Mac?
```bash
chmod +x manage.py
```

### Module Not Found?
```bash
pip install -r requirements.txt --upgrade
```

## 📚 Full Documentation

See **README.md** for detailed documentation including:
- Project structure
- API documentation
- Model documentation
- Deployment guide
- Advanced exercises

## 🎉 You're All Set!

Start exploring TravelMate! 

**Happy Coding! 🚀**
