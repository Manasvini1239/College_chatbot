# College FAQ Chatbot using Retrieval-Augmented Generation (RAG)

## Overview
This project implements a domain-specific College FAQ Chatbot using the Retrieval-Augmented Generation (RAG) approach. The chatbot answers college-related frequently asked questions by retrieving relevant information from a predefined knowledge base and generating context-aware responses using a language model.

The system combines information retrieval techniques with natural language generation to improve answer accuracy and reduce irrelevant responses.

---

## Features
- College-specific FAQ chatbot
- Retrieval-Augmented Generation (RAG) architecture
- TF-IDF based document retrieval
- Cosine similarity for relevant document selection
- Response generation using FLAN-T5 model
- Interactive command-line chatbot
- Easy-to-extend knowledge base

---

## Project Structure

```bash
College-FAQ-Chatbot/
│
├── college_data.txt          # Knowledge base
├── chatbot.py                # Main chatbot implementation
├── requirements.txt          # Dependencies
├── README.md                 # Project documentation
└── output_images/            # Screenshots and output images
```

---

## System Architecture

The chatbot follows the Retrieval-Augmented Generation pipeline:

1. User enters a college-related query
2. Query is converted into TF-IDF vector
3. Similar documents are retrieved from knowledge base
4. Retrieved documents are combined into prompt
5. FLAN-T5 generates context-aware response
6. Final answer is displayed to user

---

## Technologies Used
- Python
- Scikit-learn
- Hugging Face Transformers
- FLAN-T5-base
- TF-IDF Vectorization
- Cosine Similarity

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/College-FAQ-Chatbot.git
cd College-FAQ-Chatbot
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Usage

Run the chatbot:

```bash
python chatbot.py
```

Example:

```bash
College FAQ Chatbot
Type 'quit' to exit

You: What is hostel fee?
Bot: $1200 per semester
```

---

## Sample Outputs

### Sample 1
**Input:**
```bash
What is hostel fee?
```

**Output:**
```bash
$1200 per semester
```

### Sample 2
**Input:**
```bash
What courses are available?
```

**Output:**
```bash
Computer Science, Mechanical Engineering, Civil Engineering, and Business Administration
```

---

## Future Improvements
- Web interface using Flask or Streamlit
- Semantic search using BERT embeddings
- Database integration
- Advanced LLM support
- Multi-language support

---

## Conclusion
This project demonstrates how Retrieval-Augmented Generation can be effectively used to build an educational support chatbot. The system improves accessibility to college-related information while reducing hallucinated responses.

---

## Author
Your Name

---

## License
This project is for academic and educational purposes.
