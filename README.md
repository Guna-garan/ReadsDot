ReadsDot AI

ReadsDot AI is an intelligent, accessibility-focused web application that helps convert and understand Braille text using AI-powered detection and translation.

The platform enables users to scan Braille from images, translate it into readable text, and learn Braille interactively, helping bridge the communication gap between visually impaired and sighted individuals.

🚀 Features
🔍 AI-powered Braille detection from images
📷 Scan Braille using a camera or uploaded images
🔤 Text → Braille conversion
🔡 Braille → Text translation
💬 Braille Conversation Mode for communication between sighted and visually impaired users
📚 Interactive Braille learning module
📤 Export Braille as JSON / Unicode for printing or document creation
⚡ Fast, modern, and responsive user interface
🧠 AI Model

ReadsDot uses an object detection model based on YOLOv8 to identify Braille dots in images.

The trained model is converted into ONNX format, allowing it to run directly inside the browser using ONNX Runtime Web.

Key Benefits
Fast inference
Offline AI processing
No backend server required

Model file location:

text
public/models/yolov8n-braille.onnx

⚙️ How It Works

The system processes Braille images using the following pipeline:

text
Image Upload / Camera Capture
           │
           ▼
Image Preprocessing
(Grayscale + Thresholding)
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
text
ReadsDot/
│
├── public/
│   └── models/
│       └── yolov8n-braille.onnx
│
├── src/
│   ├── components/       # Reusable UI components
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # Utility functions and Braille maps
│   ├── ml/               # Machine learning pipeline
│   │   ├── modelLoader.ts
│   │   ├── detector.ts
│   │   ├── preprocess.ts
│   │   └── brailleMapper.ts
│   ├── pages/            # Application pages
│   └── test/             # Unit tests
│
└── ...

⚙️ Installation

Follow these steps to run the project locally.

1. Clone the Repository
bash
git clone https://github.com/Guna-garan/ReadsDot.git

2. Navigate to the Project Directory
bash
cd ReadsDot

3. Install Dependencies
bash
npm install

4. Start the Development Server
bash
npm run dev


The application will be available at:

text
http://localhost:5173

🧪 Running Tests

To execute the unit tests, run:

bash
npm run test

🌐 Deployment

The application can be deployed using modern hosting platforms such as:

Vercel
Netlify
Render
🌍 Social Impact

ReadsDot AI aims to improve digital accessibility for visually impaired individuals by making Braille content understandable to everyone.

The platform contributes toward inclusive technology initiatives and supports accessibility goals promoted by organizations such as the World Health Organization (WHO).

📌 Future Improvements
Real-time live camera Braille detection
Multi-language Braille support
Improved AI model accuracy
Braille book generator (.BRF export)
Mobile application version
Integration with speech synthesis for audio output
🤝 Contributing

Contributions are welcome! If you'd like to improve ReadsDot AI, follow these steps:

Fork the repository.
Create a new branch for your feature or bug fix.
Commit your changes.
Push your branch to your fork.
Submit a pull request.
📜 License

This project is released under the MIT License.
