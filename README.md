GenAI Study & Document Assistant

Project Overview

The GenAI Study & Document Assistant is a Python-based application designed to help students understand computer science topics, retrieve relevant information, and perform basic calculations.

Key Features

- Study Assistant
- Semantic Search
- RAG-based Document Retrieval
- Calculator Tool
- Agent Memory
- Error Handling
- Interactive Chat Interface

Technologies Used

- Python
- Gradio
- Sentence Transformers
- FAISS
- NumPy
- Google Colab

System Architecture

User Input → Gradio Chat Interface → Tool Selection → RAG Retrieval / Calculator Tool → Result Processing → Assistant Response

Working Process

1. User enters a question through the chat interface.
2. The system selects the appropriate function using rule-based logic.
3. Semantic search retrieves relevant information from the knowledge base.
4. The calculator tool performs supported mathematical operations.
5. Agent memory stores previous interactions during the session.
6. The assistant displays the result to the user.

Project Testing

The application was tested with questions about Artificial Intelligence, Machine Learning, and RAG, along with calculator operations.

Project Limitations

This is a prototype using semantic retrieval and rule-based tool selection. It does not currently include real LLM API integration or LLM-generated answers. Agent memory is maintained during the active session.

Future Enhancements

- Integrate an authorized LLM API.
- Support PDF document uploads.
- Add advanced agent workflows.
- Improve conversational memory.
- Deploy the application as a public web application.

Project Notebook

"GenAI_Capstone_Project.ipynb"

Conclusion

This project demonstrates the basic concepts of Generative AI applications, semantic search, RAG-based retrieval, Python tools, and agent memory.
