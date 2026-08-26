# Gradio Chat with IBM Granite and "Thinking Mode"

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This repository contains a Jupyter Notebook that demonstrates how to create an interactive chat interface for the `ibm-granite/granite-3.3-2b-instruct` model using Gradio. A key feature of this interface is the "Thinking Mode," which reveals the model's chain-of-thought process before it provides a final answer.

## Features

- **Interactive Chat Interface**: A clean and simple web UI built with Gradio.
- **Powered by IBM Granite**: Utilizes the powerful `ibm-granite/granite-3.3-2b-instruct` model from Hugging Face.
- **Streaming Responses**: The model's response is streamed token-by-token for a real-time conversational experience.
- **"Thinking Mode"**: A unique feature to toggle the visibility of the model's internal reasoning, which is parsed from special `<think>` tags in the model's output.
- **GPU Accelerated**: Designed to run on a GPU using `torch` and `transformers` with `device_map='auto'`.

## Demo

When "Thinking Mode" is enabled, the UI separates the model's reasoning from its final answer, providing insight into its process.

**User:**
> What are the main benefits of using a Jupyter Notebook?

**Model's Display in the UI:**

🤔 *Thinking...*

> The user is asking about the benefits of Jupyter Notebooks. I should structure my answer to cover the key advantages. I'll list points like interactive computing, data visualization, documentation capabilities (Markdown), and its shareable format. I'll make sure to explain each point clearly.
> 1.  **Interactivity:** Code can be run in cells.
> 2.  **Visualization:** Can display plots and charts inline.
> 3.  **Narrative:** Mix code with rich text.
> 4.  **Sharing:** Easy to share complete workflows.

---

Jupyter Notebooks offer several key benefits for developers, data scientists, and researchers:

1.  **Interactive Computing**: You can write and execute code in small, manageable cells. This allows for rapid prototyping, experimentation, and debugging.
2.  **Inline Data Visualization**: Libraries like Matplotlib and Seaborn can render plots and charts directly within the notebook, keeping your analysis and results in one place.
3.  **Rich-Text Narration**: Notebooks support Markdown, allowing you to create detailed documentation, add notes, and embed images and equations alongside your code. This makes your work highly readable and easy to follow.
4.  **Easy Collaboration and Sharing**: A single notebook file (`.ipynb`) contains your code, output, visualizations, and narrative text, making it a self-contained and easily shareable document.

## Setup and Installation

To run this project, you'll need Python and a few libraries. A GPU is highly recommended for running the model efficiently.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/azario0/Gradio-Granite-Think-Chat.git
    cd Gradio-Granite-Think-Chat
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required libraries:**
    A `requirements.txt` file is included for easy installation.
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  **Start Jupyter:**
    Launch Jupyter Lab or a classic Jupyter Notebook server.
    ```bash
    jupyter lab
    # or
    jupyter notebook
    ```

2.  **Run the Notebook:**
    Open the `notebook.ipynb` file and run all the cells.

3.  **Launch the App:**
    The final cell will start the Gradio web server and provide a local URL (e.g., `http://127.0.0.1:7860`) and a public share link. Open one of these links in your browser to start chatting with the model.

## How "Thinking Mode" Works

The `ibm-granite/granite-3.3-2b-instruct` model can be prompted to output its reasoning process by enclosing it in `<think>` and `</think>` tags.

The `chat_logic` function in the notebook is designed to handle this:
1.  It streams the model's full output, including the thinking block.
2.  On each new token, it uses regular expressions to parse the content.
3.  If a complete `<think>...</think>` block is found, its content is extracted and formatted as the "Thinking..." part of the response.
4.  The text that appears after the `</think>` tag is treated as the final answer.
5.  The Gradio UI is updated in real-time with the formatted output, providing a seamless view of the model's thought process.


## Tutorial
https://softwarejournal.blog/blog/gradio-granite-think-chat-explained/

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.
