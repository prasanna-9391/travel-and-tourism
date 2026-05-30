# TravelMate - Django + React Travel & Tourism Management System

A complete full-stack travel and tourism management system built with Django, Django REST Framework, ReactJS, Bootstrap 5, and SQLite.

## 🎯 Project Overview

TravelMate is a professional travel booking application that allows users to:
- Browse travel destinations
- View detailed destination information
- Book tour packages
- Manage their bookings
- Interact with a dynamic React-powered search interface

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | Django 4.2.0 |
| **Frontend** | Django Templates + ReactJS 18 |
| **REST API** | Django REST Framework 3.14.0 |
| **Database** | SQLite 3 |
| **Styling** | Bootstrap 5.3 + Custom CSS |
| **Image Processing** | Pillow 10.0.0 |

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Python 3.8 or higher
- pip (Python package manager)
- Git (optional, for version control)
- A modern web browser

### Check Python Installation

```bash
python --version
# or
python3 --version
```

If not installed, download from: https://www.python.org/downloads/

## 📦 Project Structure

```
travelmate_project/
│
├── travelmate/                 # Main Django project
│   ├── __init__.py
│   ├── settings.py            # Django settings
│   ├── urls.py                # Main URL routing
│   └── wsgi.py                # WSGI application
│
├── tourism/                    # Django app
│   ├── models.py              # Database models
│   ├── views.py               # View functions
│   ├── urls.py                # App URL routing
│   ├── forms.py               # Django forms
│   ├── admin.py               # Admin interface
│   ├── serializers.py         # DRF serializers
│   ├── api_views.py           # REST API views
│   └── apps.py                # App configuration
│
├── templates/                  # HTML templates
│   ├── base.html              # Base template
│   ├── home.html              # Home page
│   ├── login.html             # Login page
│   ├── register.html          # Registration page
│   ├── details.html           # Destination details
│   ├── booking.html           # Booking page
│   ├── dashboard.html         # User dashboard
│   └── contact.html           # Contact page
│
├── static/                     # Static files
│   └── js/
│       └── search.js          # React search component
│
├── media/                      # User uploaded files
│
├── manage.py                   # Django management script
├── requirements.txt            # Python dependencies
└── README.md                   # This file
```

## 🚀 Installation & Setup Guide

### Step 1: Extract the Project

Extract the `travelmate_project.zip` file to your desired location:

```bash
unzip travelmate_project.zip
cd travelmate_project
```

### Step 2: Create Virtual Environment

Create a Python virtual environment to isolate project dependencies:

```bash
# On Windows
python -m venv env
env\Scripts\activate

# On macOS/Linux
python3 -m venv env
source env/bin/activate
```

After activation, your command prompt should show `(env)` at the beginning.

### Step 3: Install Dependencies

Install all required Python packages:

```bash
pip install -r requirements.txt
```

**Expected packages:**
- Django==4.2.0
- djangorestframework==3.14.0
- Pillow>=10.4.0
- python-decouple==3.8

### Step 4: Configure Database

Create the database tables by running migrations:

```bash
python manage.py migrate
```

Output should show:
```
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions, tourism
Running migrations:
  Applying ... OK
```

### Step 5: Create Superuser (Admin Account)

Create an admin account to access the admin panel:

```bash
python manage.py createsuperuser
```

You'll be prompted to enter:
- Username (e.g., `admin`)
- Email address (e.g., `admin@example.com`)
- Password (choose a strong password)
- Password confirmation

### Step 6: Run the Development Server

Start the Django development server:

```bash
python manage.py runserver
```

Output should show:
```
Starting development server at http://127.0.0.1:8000/
```

**Important:** Do NOT close this terminal window. Keep the server running during your work.

### Step 7: Access the Application

Open your web browser and navigate to:

**Main Application:**
- Home: http://127.0.0.1:8000/
- Login: http://127.0.0.1:8000/login/
- Register: http://127.0.0.1:8000/register/
- Dashboard: http://127.0.0.1:8000/dashboard/
- Contact: http://127.0.0.1:8000/contact/

**Admin Panel:**
- Admin URL: http://127.0.0.1:8000/admin/
- Login with the superuser credentials you created

**API Endpoints:**
- Destinations: http://127.0.0.1:8000/api/destinations/
- Packages: http://127.0.0.1:8000/api/packages/
- Bookings: http://127.0.0.1:8000/api/bookings/
- Stats: http://127.0.0.1:8000/api/stats/

## 📝 Step-by-Step Testing Flow

### Complete User Journey Test

Follow this flow to test the complete application:

#### 1️⃣ Registration
- Click "Register" button on home page
- Fill in username, email, and password
- Click "Create Account"
- Verify success message

#### 2️⃣ Login
- Click "Login" button
- Enter your credentials
- Click "Login"
- Verify welcome message

#### 3️⃣ Browse Destinations
- View destination cards on home page
- See prices, duration, and descriptions
- Use React search bar to find destinations

#### 4️⃣ View Destination Details
- Click "View Details" on any destination
- See full description and images
- View available packages

#### 5️⃣ Book a Package
- Click "Book Now" on a package
- Enter travel date and number of members
- Click "Confirm Booking"
- Verify booking confirmation

#### 6️⃣ Dashboard
- Click on username in navigation
- View all your bookings
- See booking status (Pending/Confirmed/Cancelled)

#### 7️⃣ Admin Panel
- Go to http://127.0.0.1:8000/admin/
- Login with superuser credentials
- Manage destinations, packages, and bookings

## 🗄️ Adding Sample Data

### Method 1: Through Admin Panel (Recommended)

1. Go to http://127.0.0.1:8000/admin/
2. Login with superuser credentials

#### Add a Destination:
1. Click "Destinations" → "Add Destination"
2. Fill in details:
   - **Name:** Paris
   - **Country:** France
   - **Description:** The City of Light offers iconic landmarks...
   - **Price:** 50000 (in currency)
   - **Duration:** 5 Days
   - **Image:** Upload or use a placeholder
3. Click "Save"

#### Add a Package:
1. Click "Packages" → "Add Package"
2. Fill in details:
   - **Destination:** Select the destination you created
   - **Title:** Romantic Paris Tour
   - **Hotel Type:** 4-Star Hotel
   - **Transport:** Flight + AC Bus
   - **Inclusions:** Breakfast, Lunch, City Tour
3. Click "Save"

### Method 2: Bulk Insert (Python Shell)

Run Django shell:
```bash
python manage.py shell
```

Then execute:
```python
from tourism.models import Destination

# Create a destination
Destination.objects.create(
    name="Thailand",
    country="Thailand",
    description="Tropical paradise with beautiful beaches",
    price=35000,
    duration="7 Days"
)

# Verify
print(Destination.objects.all())
exit()
```

## 🔧 Common Issues & Solutions

### Issue 1: "TemplateDoesNotExist"
**Solution:**
```bash
# Verify templates directory exists
ls templates/
# If not found, check DIRS in settings.py
```

### Issue 2: "No module named PIL"
**Solution:**
```bash
pip install pillow
```

### Issue 3: "Media files not loading"
**Solution:**
Check your settings.py has:
```python
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

### Issue 4: Port 8000 already in use
**Solution:**
```bash
# Use a different port
python manage.py runserver 8001
```

### Issue 5: Database locked
**Solution:**
```bash
# Delete the database and recreate
rm db.sqlite3
python manage.py migrate
python manage.py createsuperuser
```

## 📚 Models Documentation

### Destination Model
Stores travel destination information.

**Fields:**
- `name` - Destination name
- `country` - Country name
- `description` - Detailed description
- `image` - Destination image
- `price` - Price per person
- `duration` - Trip duration
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### Package Model
Stores tour package information.

**Fields:**
- `destination` - Foreign key to Destination
- `title` - Package name
- `hotel_type` - Type of accommodation
- `transport` - Transportation method
- `inclusions` - What's included
- `created_at` - Creation timestamp

### Booking Model
Stores user bookings.

**Fields:**
- `user` - Foreign key to User
- `package` - Foreign key to Package
- `travel_date` - Planned travel date
- `members` - Number of travelers
- `status` - Booking status (Pending/Confirmed/Cancelled)
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

## 🔌 API Endpoints

### Destinations API
**GET** `/api/destinations/`
- Returns all destinations in JSON format
- No authentication required

**GET** `/api/destinations/<id>/`
- Returns specific destination details
- No authentication required

### Packages API
**GET** `/api/packages/?destination_id=<id>`
- Returns packages for a destination
- Optional destination_id filter

### Bookings API
**GET** `/api/bookings/`
- Returns user's bookings (requires authentication)

**POST** `/api/bookings/create/`
- Creates new booking (requires authentication)

### Statistics API
**GET** `/api/stats/`
- Returns application statistics
- Shows total destinations, packages, bookings, etc.

## 🎨 Features

### User Features ✅
- [x] User Registration & Login
- [x] Browse Destinations
- [x] View Destination Details
- [x] Book Tour Packages
- [x] View Dashboard with Bookings
- [x] Contact Support
- [x] React-powered Search

### Admin Features ✅
- [x] Add/Edit/Delete Destinations
- [x] Manage Packages
- [x] View All Bookings
- [x] Manage Users
- [x] Bulk Actions (Confirm/Cancel Bookings)
- [x] Admin Statistics

### Technical Features ✅
- [x] Responsive Bootstrap UI
- [x] REST API Endpoints
- [x] React Integration
- [x] Form Validation
- [x] Message Notifications
- [x] Admin Customization

## 📤 Deployment (Production)

### Prepare for Production

1. **Update Settings:**
```python
DEBUG = False
ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']
SECRET_KEY = 'your-new-secret-key'
```

2. **Collect Static Files:**
```bash
python manage.py collectstatic
```

3. **Create Requirements:**
```bash
pip freeze > requirements.txt
```

### Deploy on Render

1. Push your code to GitHub
2. Create `build.sh`:
```bash
#!/bin/bash
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --noinput
```
3. Deploy on Render: https://render.com/

## 📊 Learning Outcomes

By completing this project, students will learn:

✅ Django project architecture and configuration
✅ Models, Views, URLs, Templates (MVT pattern)
✅ Database design and relationships
✅ User authentication and authorization
✅ CRUD operations
✅ Django Forms and validation
✅ REST APIs with Django REST Framework
✅ React integration with Django
✅ Bootstrap responsive design
✅ Admin customization
✅ Deployment basics
✅ Best practices in full-stack development

## 🎯 Exercises & Extensions

### Beginner Exercises:
1. Add a "Featured Destinations" section on home page
2. Create a "Testimonials" section
3. Add filtering by price range
4. Implement destination search functionality

### Intermediate Exercises:
1. Add user profile management
2. Implement email notifications
3. Add review and rating system
4. Create booking cancellation functionality

### Advanced Exercises:
1. Integrate payment gateway (Stripe/Razorpay)
2. Add Google Maps integration
3. Implement JWT authentication
4. Create recommendation engine using AI
5. Add chatbot support

## 📖 Best Practices Used

✅ **Clean Code:** Well-organized, readable code
✅ **DRY Principle:** Don't Repeat Yourself
✅ **Security:** Password hashing, CSRF protection
✅ **Responsiveness:** Mobile-friendly design
✅ **Documentation:** Comprehensive comments
✅ **Error Handling:** Proper exception handling
✅ **Database Design:** Proper relationships and indexes
✅ **API Design:** RESTful API principles

## 🤝 Contributing

Feel free to fork and submit pull requests for improvements.

## 📄 License

This project is open source and available under the MIT License.

## 💬 Support & Troubleshooting

For issues or questions:
1. Check the "Common Issues & Solutions" section
2. Review Django documentation: https://docs.djangoproject.com/
3. Check DRF docs: https://www.django-rest-framework.org/
4. Search Stack Overflow for error messages

## 📞 Contact

- **Email:** support@travelmate.com
- **Phone:** +91 123-456-7890
- **Website:** www.travelmate.com

---

**Happy Coding! 🚀**

*Created as a comprehensive learning project for full-stack web development with Django and React.*
