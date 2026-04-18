# Agentic AI Travel Agent

An intelligent travel assistant built using the AGNO framework, powered by Groq's Qwen model and DuckDuckGo search tools.

## Overview

This project demonstrates a simple yet powerful AI-powered travel agent that can provide travel-related information, safety advice, and recommendations. The agent uses advanced language models and web search capabilities to give informed responses about travel destinations, safety concerns, and travel planning.

## Features

- **AI-Powered Responses**: Uses Groq's Qwen 3 32B model for intelligent conversation
- **Real-time Information**: Integrates DuckDuckGo search tools for current travel data
- **Safety Checks**: Can provide up-to-date safety information for destinations
- **Markdown Formatting**: Responses are formatted in clean markdown for better readability
- **Context Awareness**: Includes datetime context for time-sensitive information

## Prerequisites

- Python 3.8 or higher
- A Groq API key (sign up at [groq.com](https://groq.com))

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/MaheshaGonal/Agentic-AI-Projects.git
   cd Agentic-AI-Projects
   ```

2. Install the required dependencies:
   ```bash
   pip install agno python-dotenv
   ```

3. Create a `.env` file in the project root and add your Groq API key:
   ```
   GROQ_API_KEY=your_api_key_here
   ```

## Usage

Run the travel agent:

```bash
python agentic_ai_travel_agent.py
```

The agent will respond to travel-related queries. You can modify the query in the `agent.print_response()` call to ask different questions.

### Example Queries

- "What are the best places to visit in Japan?"
- "Is it safe to travel to UAE today?"
- "What documents do I need for traveling to Europe?"
- "Suggest a 7-day itinerary for Paris"

## Project Structure

```
.
├── agentic_ai_travel_agent.py  # Main agent implementation
├── .gitignore                  # Git ignore file
├── .env                        # Environment variables (not committed)
└── README.md                   # This file
```

## How It Works

1. **Model**: Uses Groq's Qwen 3 32B model for natural language processing
2. **Tools**: DuckDuckGo search integration for real-time web information
3. **Instructions**: Configured as a "helpful and expert travel agent"
4. **Context**: Automatically adds current datetime for context-aware responses

## Customization

You can modify the agent's behavior by:

- Changing the model ID in `build_agent()`
- Adding more tools from AGNO's tool library
- Updating the instructions for different expertise areas
- Modifying the query in `agent.print_response()`

## Dependencies

- `agno`: The main framework for building AI agents
- `python-dotenv`: For loading environment variables
- `duckduckgo-search`: Integrated via AGNO for web search capabilities

## Security Note

Never commit your `.env` file or any files containing API keys to version control. The `.gitignore` file is configured to exclude sensitive files.

## Contributing

Feel free to fork this repository and enhance the travel agent with additional features like:

- Multiple destination comparisons
- Budget planning tools
- Weather integration
- Booking capabilities

## License

This project is open source. Please check the repository for any specific licensing information.