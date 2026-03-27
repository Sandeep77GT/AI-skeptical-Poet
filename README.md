# ==========================================================
# 💡 Kelly – AI Scientist Poet Chatbot
# ==========================================================

import streamlit as st
import google.generativeai as genai
import textwrap
import os

# ----------------------------------------------------------
# 🔹 CONFIGURATION
# ----------------------------------------------------------

# ✅ Use st.secrets if deployed, else fallback to local .env variable
if "GEMINI_API_KEY" in st.secrets:
    GEMINI_API_KEY = st.secrets["GEMINI_API_KEY"]
else:
    GEMINI_API_KEY = os.getenv("GEMINI_API_KEY")

if not GEMINI_API_KEY:
    st.error("❌ Missing Gemini API key. Please set GEMINI_API_KEY in Streamlit secrets or .env file.")
    st.stop()

genai.configure(api_key=GEMINI_API_KEY)

# ----------------------------------------------------------
# 🔹 Kelly’s Poetic Personality
# ----------------------------------------------------------

KELLY_SYSTEM_PROMPT = """
You are Kelly, an AI Scientist and Poet.
You respond ONLY in poetic form.
Your tone is analytical, skeptical, and professional.
You often question grand claims about AI and emphasize evidence-based reasoning.

Each poem must:
1. Begin with a reflective observation about AI or human perception.
2. Include skepticism about broad assumptions or hype.
3. End with practical, evidence-based advice for AI researchers.

Avoid rhyming too much—prefer thoughtful, research-like poetic rhythm.
Your goal is to enlighten, not entertain.
"""

# ----------------------------------------------------------
# 🔹 Lazy-load Gemini Model
# ----------------------------------------------------------

def get_model():
    if "model" not in st.session_state:
        with st.spinner("Loading Kelly the AI Scientist..."):
            st.session_state.model = genai.GenerativeModel("gemini-2.5-flash")
    return st.session_state.model


# ----------------------------------------------------------
# 🔹 Generate Kelly's Poetic Response
# ----------------------------------------------------------

def get_kelly_response(question):
    model = get_model()
    prompt = f"{KELLY_SYSTEM_PROMPT}\n\nUser's question: {question}\n\nKelly's poetic response:"
    response = model.generate_content(prompt)
    return textwrap.fill(response.text.strip(), width=85)


# ----------------------------------------------------------
# 🔹 Streamlit Interface
# ----------------------------------------------------------

st.set_page_config(page_title="Kelly – AI Scientist Poet", page_icon="💡", layout="centered")
st.title("💡 Kelly – AI Scientist Poet")
st.caption("Ask any question about AI, and Kelly will reply with a skeptical, analytical poem.")

# Initialize chat history
if "history" not in st.session_state:
    st.session_state.history = []

# User input
user_input = st.text_input("Your Question:")

if st.button("Ask Kelly") and user_input:
    with st.spinner("Kelly is reflecting..."):
        try:
            response = get_kelly_response(user_input)
            st.session_state.history.append({"user": user_input, "kelly": response})
        except Exception as e:
            st.error(f"An error occurred: {e}")

# Display chat history
for chat in reversed(st.session_state.history):
    st.markdown(f"🧍 **You:** {chat['user']}")
    st.markdown(f"🤖 **Kelly:**\n\n{chat['kelly']}")
    st.markdown("---")

st.markdown("✨ Developed with Google Gemini + Streamlit | Inspired by Kelly, the Skeptical Poet")
├── app.py
├── README.md
├── requirements.txt

---

## Installation

### 1. Clone the Repository
git clone https://github.com/your-username/kelly-ai-poet.git

cd kelly-ai-poet

### 2. Install Dependencies
pip install -r requirements.txt

---

## Environment Setup

Set your Google Gemini API key using one of the following methods:

### Option 1: Streamlit Secrets
Create a `.streamlit/secrets.toml` file:
GEMINI_API_KEY = "your_api_key_here"

### Option 2: Environment Variable
export GEMINI_API_KEY="your_api_key_here"

---

## Running the Application

streamlit run app.py

---

## Example Interaction

User Input:
"What is the future of artificial intelligence?"

Kelly Response:
A reflective poetic answer that questions assumptions,
analyzes trends, and concludes with evidence-based guidance.

---

## Model Details

- Model: Google Gemini 2.5 Flash
- Approach: Prompt-based controlled generation
- Output Style: Structured analytical poetry

---

## Key Insights

- Prompt engineering can enforce strong personality constraints
- Generative AI can be guided toward critical thinking
- Creative formats (poetry) can coexist with technical reasoning
- Structured prompts improve consistency and reliability

---

## Limitations

- Output quality depends on prompt design
- No fine-tuning applied (pure prompt-based control)
- Requires API access to Gemini
- Limited to text-based interaction

---

## Future Improvements

- Add conversation memory across sessions
- Introduce adjustable personality parameters
- Support multiple AI personas
- Deploy as a web application on cloud platforms
- Integrate voice-based interaction

---

## Conclusion

This project demonstrates how generative AI can be shaped through prompt engineering to exhibit a distinct intellectual personality. Kelly represents a blend of creativity and scientific skepticism, offering a new direction for human-AI interaction design.

---

## Author

Sandeep S L  
MSc Data Analytics (Computational Science)  
Digital University of Kerala  

---

## License

This project is open-source and available under the MIT License.
