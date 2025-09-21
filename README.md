# Supermarket Companion

A comprehensive smart supermarket system that combines people counting, barcode scanning, AI-powered recipe suggestions, and smart checkout functionalities.

## Features

### 1. People Counter
- Real-time tracking of people entering and exiting the store
- Advanced tracking using centroid tracking algorithm
- Email alerts when people limit is exceeded
- Visual interface showing entry/exit counts and total people inside
- Logging system for movement data

### 2. Smart Barcode Scanner
- Real-time barcode scanning functionality
- Product information retrieval from database
- Support for inventory management
- Integration with cart system

### 3. AI Chef Assistant
- AI-powered recipe suggestions using Google's Gemini Pro model
- Ingredient compatibility checking
- Smart recommendations based on user preferences

### 4. Smart Checkout System
- Shopping cart management
- Real-time price calculation
- Support for multiple payment methods
- Item verification and validation

### 5. User Management
- User registration and authentication
- Personal preference storage (allergies, food preferences)
- Secure password hashing
- Email verification

## Technical Stack

### Backend
- Python 3.x
- Flask web framework
- MySQL database
- OpenCV for computer vision
- dlib for object tracking
- Google Generative AI (Gemini Pro)

### Frontend
- HTML5
- CSS3
- JavaScript
- Custom static files and templates

### Additional Technologies
- MobileNetSSD for object detection
- Centroid tracking algorithm
- SMTP for email notifications

## Setup Instructions

1. Clone the repository
```bash
git clone <repository-url>
```

2. Install required Python packages
```bash
pip install -r requirementsss.txt
```

3. Configure MySQL Database
- Create a MySQL database named 'miniproject'
- Update database configuration in main_code.py:
```python
config = {
    'host': 'localhost',
    'user': 'root',
    'password': 'your_password',
    'database': 'miniproject'
}
```

4. Set up Environment Variables
- Configure Google AI API key
- Set up email credentials for notifications

5. Run the Application
```bash
python main_code.py
```

## Project Structure

```
├── detector/                  # Object detection models
├── models/                    # Deep learning models
├── static/                    # Static files (CSS, JS, images)
├── templates/                 # HTML templates
├── tracker/                   # People tracking algorithms
├── utils/                    # Utility functions
├── main_code.py             # Main application file
├── people_counter.py        # People counting implementation
└── requirementsss.txt       # Python dependencies
```

## API Endpoints

- `/`: Home page
- `/signup`: User registration
- `/search`: Product search
- `/scan_barcode`: Barcode scanning endpoint
- `/checkout`: Checkout process
- `/get_response`: AI chef assistant endpoint
- `/check_ingredients`: Ingredient compatibility checking

## Dependencies

Major dependencies include:
- Flask
- OpenCV
- dlib
- MySQL Connector
- Google Generative AI
- imutils
- NumPy

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a new Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- OpenCV community
- Flask framework
- Google Generative AI team
- Contributors and testers

## Security Notes

- Ensure to update all dependencies regularly
- Never commit sensitive credentials
- Use environment variables for sensitive data
- Regularly backup database
- Monitor system logs for unusual activity
