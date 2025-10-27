# 🎙️ Voice Assistant Web App

An interactive AI-powered voice assistant built using **Next.js**, **OpenAI GPT API**, and the **Web Speech API**.  
It listens to user speech, transcribes it, sends it to GPT for processing, and responds both as text and voice — creating a natural, real-time conversational experience.

---

## 🚀 Features

- 🎤 **Voice Input:** Uses the Web Speech API to capture and transcribe user speech.
- 💬 **AI Responses:** Integrates with the OpenAI GPT API to generate intelligent responses.
- 🔊 **Voice Output:** Uses SpeechSynthesis API to speak responses aloud.
- 🧠 **Real-Time Interaction:** Displays live conversation with animated chat bubbles.
- 🎨 **Modern UI:** Built using Tailwind CSS and Framer Motion for smooth animations and responsive design.
- ⚙️ **Settings Panel:** Includes options to toggle voice, clear chat history, and switch between text/voice mode.
- 💾 **Environment Security:** Stores OpenAI API key in `.env.local` for secure server-side usage.

---

## 🛠️ Tech Stack

- **Frontend:** Next.js, React, Tailwind CSS, Framer Motion  
- **AI Integration:** OpenAI GPT API  
- **Voice APIs:** Web Speech API (SpeechRecognition), SpeechSynthesis API  
- **Hosting:** Vercel (recommended)  

---

## 🧩 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/zorothelost123/voice-assistant
   cd voice-assistant
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a file named `.env.local` in the root directory and add your OpenAI API key:
   ```
   NEXT_PUBLIC_OPENAI_API_KEY=your_api_key_here
   ```

4. **Run the app**
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

---

## 📸 UI Preview

*(Optional — you can drag screenshots of your web app here once uploaded to GitHub)*

---

## 🧑‍💻 How It Works

1. **User speaks a query** through the browser’s microphone.  
2. The **Web Speech API** transcribes the audio into text.  
3. The transcribed text is sent to **OpenAI GPT API** for response generation.  
4. The assistant’s reply is:
   - Displayed on-screen as an animated chat bubble, and  
   - Spoken aloud using **SpeechSynthesis API**.  
5. Conversation history updates dynamically with each interaction.

---

## 💡 Future Enhancements

- Add multilingual voice recognition  
- Integrate context memory across sessions  
- Include downloadable chat transcripts  
- Add voice customization for assistant replies  

---

## 📄 License

This project is open-source under the **MIT License**.

---

## 👤 Author

**Akhil Cherupalli**  
Java Full Stack Developer | AIML Engineer  
📧 [akhilyeswanth5@gmail.com](mailto:akhilyeswanth5@gmail.com)  
🔗 [LinkedIn](https://www.linkedin.com/in/akhil-cherupalli-b56a61246/)
