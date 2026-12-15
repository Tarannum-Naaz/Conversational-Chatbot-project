# Conversational Chatbot Using LangChain and OpenAI

## Project Overview

The Conversational Chatbot is a Python-based application that allows users to interact with an AI-powered chatbot through a simple web interface. It uses Streamlit to build the user interface, LangChain to manage conversations, and OpenAI's language model to generate responses to user queries.

The application maintains conversation history using Streamlit session state, allowing the chatbot to retain previous messages during the active session and provide more contextual responses.

## Technologies Used

- **Python** – Core programming language.
- **Streamlit** – Web interface for chatbot interaction.
- **LangChain** – Framework for managing conversational messages.
- **OpenAI API** – Generates AI-powered responses.
- **Python-dotenv** – Manages environment variables.

## Project Structure

```text
convchat/
│
├── app.py
├── .env
├── .gitignore
└── requirements.txt
```

## Key Features

- Interactive chatbot interface built with Streamlit.
- AI-generated responses using OpenAI.
- Conversation history management using Streamlit session state.
- LangChain integration for handling human, AI, and system messages.
- Environment variable configuration for API key management.

## How It Works

1. The user enters a query through the Streamlit interface.
2. The query is added to the conversation history.
3. LangChain sends the conversation messages to the OpenAI model.
4. The model generates a response.
5. The response is stored in the conversation history and displayed to the user.

## Installation and Setup

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd convchat
```

**3. Install the required dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure the OpenAI API key**

Create a `.env` file in the project directory:

```env
OPENAI_API_KEY=your_openai_api_key
```

Replace `your_openai_api_key` with your own API key. Never upload your API key to GitHub.

**5. Run the application**

```bash
streamlit run app.py
```

The chatbot will open in your default web browser.

## Dependencies

The project uses the following Python libraries:

- langchain
- openai
- huggingface_hub
- python-dotenv
- streamlit

## Learning Outcomes

- Understanding how to integrate OpenAI APIs into Python applications.
- Working with LangChain conversational message structures.
- Building interactive applications using Streamlit.
- Managing conversation history using session state.
- Handling API credentials through environment variables.

## Future Enhancements

- Add a modern chat-based interface.
- Improve conversation memory management.
- Add chat history and conversation reset functionality.
- Integrate additional language models.
- Improve error handling and user experience.

## Author

**Syeda Tarannum Naaz**

GitHub: [Tarannum-Naaz](https://github.com/Tarannum-Naaz)

LinkedIn: [Syeda Tarannum Naaz](https://www.linkedin.com/in/syeda-tarannum-505758353/)
