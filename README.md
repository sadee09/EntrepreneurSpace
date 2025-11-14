# EntrepreneurSpace

A Django-based e-commerce platform that connects local entrepreneurs and sellers with customers. This platform enables sellers to showcase their products, manage inventory, post job vacancies, and receive orders, while customers can browse products, add items to cart, place orders, and provide feedback.

## Features

### For Sellers
- **Seller Dashboard**: Manage your shop, products, and orders
- **Product Management**: Add, edit, and delete products with multiple images
- **Inventory Management**: Track product inventory levels
- **Order Management**: View and manage customer orders
- **Job Postings**: Post full-time and part-time job vacancies
- **Portfolio Management**: Create and update shop profile with descriptions and images
- **Product Feedback**: View customer reviews and ratings for products

### For Customers
- **Product Browsing**: Browse products by collections/categories
- **Shop Discovery**: Explore different seller shops
- **Shopping Cart**: Add products to cart and manage quantities
- **Order Placement**: Place orders and view order history
- **Product Reviews**: Rate and review products (1-5 stars)
- **Invoice Generation**: View detailed invoices for orders
- **Address Management**: Manage delivery addresses with province selection

### General Features
- **User Authentication**: Separate registration and login for sellers and customers
- **Password Reset**: Email-based password reset functionality
- **Search Functionality**: Search for products across the platform
- **Collections/Categories**: Organize products into collections
- **Image Upload**: Support for product and shop images using Pillow
- **Responsive Design**: Modern UI with Bootstrap and custom styling

## Technology Stack

- **Backend Framework**: Django 5.0.1
- **Database**: SQLite3 (development) / MySQL (production-ready)
- **Image Processing**: Pillow 10.2.0
- **Development Tools**: Django Debug Toolbar 4.2.0
- **Python Version**: 3.10+

## Project Structure

```
EntrepreneurSpace/
├── localstore/              # Main application
│   ├── models.py           # Database models (User, Seller, Product, Order, etc.)
│   ├── views.py            # View functions
│   ├── forms.py            # Django forms
│   ├── admin.py            # Django admin configuration
│   ├── urls.py             # URL routing
│   ├── templates/          # HTML templates
│   │   ├── customer-template/
│   │   └── seller-template/
│   └── migrations/         # Database migrations
├── store/                  # Django project settings
│   ├── settings.py         # Project configuration
│   ├── urls.py             # Root URL configuration
│   └── wsgi.py             # WSGI configuration
├── static/                 # Static files (CSS, JS, images)
├── templates/              # Base templates
├── manage.py               # Django management script
└── requirements.txt        # Python dependencies
```

## Installation

### Prerequisites

- Python 3.10 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd EntrepreneurSpace
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   
   On Linux/Mac:
   ```bash
   source venv/bin/activate
   ```
   
   On Windows:
   ```bash
   venv\Scripts\activate
   ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Configure database settings**
   
   The project is configured to use SQLite3 by default. To use MySQL, uncomment and configure the MySQL settings in `store/settings.py`:
   ```python
   DATABASES = {
       'default': {
           'ENGINE': 'django.db.backends.mysql',
           'NAME': 'store',
           'USER': 'your_username',
           'PASSWORD': 'your_password',
           'HOST': 'localhost',
           'PORT': '3306',
       }
   }
   ```

6. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

7. **Create a superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

8. **Collect static files**
   ```bash
   python manage.py collectstatic
   ```

9. **Run the development server**
   ```bash
   python manage.py runserver
   ```

10. **Access the application**
    - Homepage: http://127.0.0.1:8000/
    - Admin panel: http://127.0.0.1:8000/admin/
    - Debug toolbar: Available when DEBUG=True

## Configuration

### Email Settings

Configure email settings in `store/settings.py` for password reset functionality:

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your_email@gmail.com'
EMAIL_HOST_PASSWORD = 'your_app_password'
```

**Note**: For Gmail, you'll need to generate an app-specific password.

### Security Settings

Before deploying to production:

1. Change `SECRET_KEY` in `store/settings.py`
2. Set `DEBUG = False`
3. Configure `ALLOWED_HOSTS`
4. Use environment variables for sensitive data
5. Set up proper database (MySQL/PostgreSQL)
6. Configure static file serving


## Database Models

- **User**: Custom user model extending AbstractUser
- **Seller**: Seller profile with shop information
- **Customer**: Customer profile
- **Product**: Product information with inventory tracking
- **ProductImage**: Multiple images per product
- **Collection**: Product categories/collections
- **Cart & CartItem**: Shopping cart functionality
- **Order & OrderItem**: Order management
- **ProductFeedback**: Customer reviews and ratings
- **Address**: Customer delivery addresses
- **Vacancy**: Job postings by sellers

## Development

### Running Tests

```bash
python manage.py test
```

### Creating Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Accessing Django Admin

1. Create a superuser: `python manage.py createsuperuser`
2. Access admin panel at: http://127.0.0.1:8000/admin/

## Dependencies

- **Django==5.0.1**: Web framework
- **asgiref==3.7.2**: ASGI support
- **sqlparse==0.4.4**: SQL parsing
- **tzdata==2023.4**: Timezone data
- **django-debug-toolbar==4.2.0**: Development debugging tool
- **Pillow==10.2.0**: Image processing
- **mysqlclient==2.2.1**: MySQL database adapter (optional)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

**Note**: This is a development version. For production deployment, ensure proper security configurations, use a production database, and follow Django deployment best practices.

