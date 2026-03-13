ReadsDot AI

ReadsDot AI is an intelligent accessibility-focused web application that helps convert and understand Braille text using AI-powered detection and translation.
The platform enables users to scan Braille from images, translate it into readable text, and learn Braille interactively, helping bridge the communication gap between visually impaired and sighted individuals.

🚀 Features

🔍 AI-powered Braille Detection from images
📷 Scan Braille using camera or uploaded images
🔤 Text → Braille conversion
🔡 Braille → Text translation
💬 Braille Conversation Mode for communication between sighted and visually impaired users
📚 Interactive Braille learning module
📤 Export Braille as JSON / Unicode for printing or document creation
⚡ Fast and modern responsive UI

🧠 AI Model

ReadsDot uses an object detection model based on YOLOv8 to identify Braille dots in images.
The trained model is converted into ONNX format, allowing it to run directly inside the browser using ONNX Runtime Web.

This allows:
• fast inference
• offline AI processing
• no backend server required

Model file location:
public/models/yolov8n-braille.onnx

⚙️ How It Works
The system processes Braille images using the following pipeline:
Image Upload / Camera Capture
          │
          ▼
Image Preprocessing
(grayscale + thresholding)
          │
          ▼
YOLO Braille Dot Detection
          │
          ▼
Dot Pattern Grouping
          │
          ▼
Braille Character Mapping
          │
          ▼
Braille → Text Translation
          │
          ▼
Display / Export Result

🛠️ Tech Stack
Frontend
React
TypeScript
Tailwind CSS
Vite
AI / Machine Learning
YOLOv8 Object Detection
ONNX Model Format
ONNX Runtime Web
Image Processing
Canvas API
Custom preprocessing pipeline
Development Tools
ESLint
Vitest

📂 Project Structure
src/
 ├── components/      # Reusable UI components
 ├── hooks/           # Custom React hooks
 ├── lib/             # Utility functions and Braille maps
 ├── ml/              # Machine learning pipeline
 │    ├── modelLoader.ts
 │    ├── detector.ts
 │    ├── preprocess.ts
 │    └── brailleMapper.ts
 │
 ├── pages/           # Application pages
 └── test/            # Unit tests
⚙️ Installation

Clone the repository

git clone https://github.com/Guna-garan/ReadsDot.git

Navigate to the project directory

cd ReadsDot

Install dependencies

npm install

Start the development server

npm run dev

The application will run at:

http://localhost:5173
🧪 Running Tests
npm run test
🌐 Deployment

The application can be easily deployed using modern hosting platforms:

Vercel

Netlify

Render

🌍 Social Impact

ReadsDot AI aims to improve digital accessibility for visually impaired individuals by making Braille content understandable for everyone.

The platform contributes toward inclusive technology initiatives aligned with accessibility goals supported by organizations like the
World Health Organization.

📌 Future Improvements

• Real-time live camera Braille detection
• Multi-language Braille support
• Improved AI model accuracy
• Braille book generator (.BRF export)
• Mobile application version
• Integration with speech synthesis for audio output

🤝 Contributing

Contributions are welcome.
Fork the repository
Create a new branch
Commit your changes
Submit a pull request

📜 License
This project is released under the MIT License.
