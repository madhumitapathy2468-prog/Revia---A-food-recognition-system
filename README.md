Revia - AI Recipe & Food Solution Platform

https://img.icons8.com/color/96/000000/ingredients.png

Revia is an AI-powered web application that helps you transform ingredients into delicious recipes and reduce food waste through intelligent technology.

🌟 Features
Core Functionality
AI-Powered Ingredient Recognition: Upload photos of your ingredients and let our AI identify them automatically

Manual Ingredient Input: Alternatively, manually enter your available ingredients

Smart Recipe Generation: Get personalized recipe suggestions based on your ingredients

Food Donation System: Easily donate excess food to reduce waste

Dark/Light Mode: Toggle between themes for comfortable viewing

User Experience
Responsive Design: Works seamlessly on desktop, tablet, and mobile devices

Intuitive Interface: Clean, modern UI with smooth animations

Real-time Feedback: Status messages and loading indicators

Ingredient Management: Edit, select, and manage your ingredients easily

🚀 Quick Start
Prerequisites
A modern web browser (Chrome, Firefox, Safari, Edge)

Gemini API key for AI features (optional for basic functionality)

Installation
Clone or download the project files

Open index.html in your web browser

For full AI functionality, add your Gemini API key in the JavaScript section

Getting Your API Key
Visit Google AI Studio

Sign in with your Google account

Generate an API key

Replace "YOUR_GEMINI_API_KEY_HERE" in the JavaScript with your actual key

🎯 How to Use
Step 1: Identify Ingredients
Option A (AI Detection): Click "Upload Food Image" and select a photo of your ingredients

Option B (Manual Input): Enter ingredients manually in the text fields

Click "Analyze Image" or "Use Manual Ingredients" to proceed

Step 2: Review & Select
Verify the detected ingredients

Use checkboxes to select which ingredients to use

Edit ingredients if needed using the "Edit" button

Step 3: Choose Action
Generate Recipes: Get AI-powered recipe suggestions

Donate Food: Schedule pickup for excess ingredients

🛠️ Technology Stack
Frontend: HTML5, CSS3, JavaScript (ES6+)

Styling: Tailwind CSS

Font: Inter (Google Fonts)

AI Integration: Google Gemini API

Icons: Heroicons (SVG)

📁 Project Structure
text
revia/
├── index.html              # Main application file
├── README.md              # This file
└── assets/               # (Optional) Additional assets
    ├── images/
    └── icons/
🎨 Customization
Color Scheme
Primary Green: #10b981

Dark Green: #047857

Purple: #8b5cf6

Orange: #f59e0b

Adding Features
The modular JavaScript structure makes it easy to extend functionality:

Add new recipe categories

Integrate with food donation APIs

Include nutritional information

Add user accounts and recipe saving

🔧 API Integration
Current AI Features
Image Analysis: Uses Gemini Vision API to identify food items

Recipe Generation: Uses Gemini Text API to create recipes

API Configuration
javascript
const apiKey = "YOUR_GEMINI_API_KEY_HERE";
const apiUrl = 'https://generativelanguage.googleapis.com/v1beta/models/';
🌙 Dark Mode
The application includes a complete dark mode implementation:

Toggle via settings panel

Persists user preference

Custom scrollbars for both themes

Proper contrast ratios for accessibility

📱 Responsive Design
Mobile-first approach

Breakpoints for tablets and desktops

Touch-friendly interface elements

Optimized layouts for all screen sizes

🚀 Deployment
Local Deployment
Simply open index.html in a web browser

Web Server Deployment
Upload all files to any web hosting service:

Netlify

Vercel

GitHub Pages

Traditional web hosting

🤝 Contributing
We welcome contributions! Areas for improvement:

Additional recipe categories

International cuisine support

Nutritional information

User authentication

Social sharing features

📄 License
This project is open source and available under the MIT License.

🐛 Troubleshooting
Common Issues
API Key Error: Ensure your Gemini API key is properly set

Image Upload Issues: Check file size (max 5MB) and format

Dark Mode Not Saving: Check browser localStorage permissions

Browser Compatibility
Chrome 90+

Firefox 88+

Safari 14+

Edge 90+

📞 Support
For issues and questions:

Check the troubleshooting section above

Verify your API key configuration

Ensure JavaScript is enabled in your browser

🎉 Acknowledgments
Google Gemini API for AI capabilities

Tailwind CSS for styling framework

Heroicons for beautiful SVG icons

Inter Font for typography

