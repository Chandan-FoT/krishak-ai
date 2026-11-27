Krishak AI — Voice & Visual Agri-Intelligence

Krishak AI is a multimodal agricultural assistant built to empower Indian smallholder farmers with instant, hyperlocal, and accessible farming intelligence. Combining visual plant diagnostics, vernacular voice interfaces, live weather grounding, and real-time Mandi market prices, Krishak AI bridges the gap between modern precision agriculture and grassroots farming.

** Key Features:**
 Visual Crop & Disease Diagnosis: Farmers can snap or upload a photo of an infected leaf or plant. Powered by Gemini 2.5 Flash-Lite, the system identifies the plant, diagnoses potential diseases, and suggests actionable organic treatments.

Vernacular Voice-First Interface (Zero-Cost TTS/STT):

Speak to Ask: Integrated Hindi (hi-IN) voice recognition allows farmers to ask questions naturally without typing.

Listen to Answers: Built-in browser-native Web Speech API reads AI responses aloud with a slightly adjusted speaking rate for clarity, complete with a global Stop control—incurring $0 in recurring TTS API costs.

 Hyperlocal Weather Grounding: Automatically detects the farmer's location to fetch live temperature, conditions, and a 5-day forecast via the OpenWeather API, grounding AI recommendations in real-time local climate data.

Soil Health Card Analyzer: Upload an image or PDF of a Soil Health Card to receive AI-driven crop recommendations, yield forecasts, profit margin estimates, and sustainability scores.

Live Mandi Market Portal: Dedicated market portal providing real-time AGMARKNET crop prices so farmers can make informed selling decisions.


**
Tech Stack:**

Frontend Framework: Next.js (App Router, Client Components) & React

Styling & Icons: Tailwind CSS & Lucide React

AI Engine: Google Generative AI (gemini-2.5-flash-lite)

Speech & Accessibility: Web Speech API (SpeechRecognition & speechSynthesis)

Database: MongoDB Atlas

External APIs: OpenWeatherMap API, Geolocation API
