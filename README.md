# LangChain Output Parsers

This repository contains practical examples of different LangChain output parsers, demonstrating how to structure and parse LLM responses for various use cases.

## Overview

LangChain output parsers help transform raw LLM text responses into structured, usable data formats. This collection showcases five different parsing approaches, each suited for specific scenarios.

## Files Description

### 1. `jsonoutputparser.py`
**Purpose**: Demonstrates JSON output parsing using HuggingFace models.

**Features**:
- Uses `JsonOutputParser` to structure responses as JSON
- Implements a fact-finding chain about any topic
- Works with HuggingFace's Gemma-2-2b-it model

**Use Case**: When you need structured data in JSON format from LLM responses.

### 2. `pydanticoutputparser.py`
**Purpose**: Shows structured output parsing using Pydantic models with validation.

**Features**:
- Uses `PydanticOutputParser` with custom Pydantic models
- Includes field validation (e.g., age > 18)
- Generates fictional person data with specific constraints
- Works with HuggingFace models

**Use Case**: When you need strongly-typed, validated structured data with business rules.

### 3. `stroutputparser.py`
**Purpose**: Demonstrates basic string output parsing with chained operations.

**Features**:
- Uses `StrOutputParser` for simple text extraction
- Implements a two-step process: detailed report → summary
- Shows how to chain multiple prompts and parsers
- Uses OpenAI's ChatOpenAI model

**Use Case**: When you need to process and transform text through multiple stages.

### 4. `stroutputparser1.py`
**Purpose**: Alternative string parsing approach without explicit parser usage.

**Features**:
- Manual string processing without explicit output parser
- Two-step text processing pipeline
- Uses HuggingFace models
- Demonstrates direct content extraction

**Use Case**: When you prefer manual text processing over formal parsers.

### 5. `structuredoutputparser.py`
**Purpose**: Shows legacy structured output parsing with response schemas.

**Features**:
- Uses `StructuredOutputParser` with `ResponseSchema`
- Defines custom response structure for facts
- Works with HuggingFace models
- Demonstrates legacy LangChain parsing approach

**Use Case**: When working with older LangChain versions or specific schema requirements.

## Prerequisites

Before running these examples, ensure you have:

1. **Python 3.8+**
2. **Required packages**:
   ```bash
   pip install langchain-huggingface langchain-openai langchain-core python-dotenv pydantic
   ```

3. **Environment variables**:
   Create a `.env` file with your API keys:
   ```
   HUGGINGFACE_API_TOKEN=your_huggingface_token
   OPENAI_API_KEY=your_openai_key
   ```

## Installation

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd langchain-output-parsers
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up your environment variables in `.env` file

## Usage

Run any of the example files:

```bash
# JSON output parsing
python langchain-output-parsers/jsonoutputparser.py

# Pydantic output parsing
python langchain-output-parsers/pydanticoutputparser.py

# String output parsing
python langchain-output-parsers/stroutputparser.py

# Manual string processing
python langchain-output-parsers/stroutputparser1.py

# Structured output parsing
python langchain-output-parsers/structuredoutputparser.py
```

## Key Concepts

### Output Parsers
- **JsonOutputParser**: Converts LLM responses to JSON format
- **PydanticOutputParser**: Validates and structures responses using Pydantic models
- **StrOutputParser**: Extracts text content from LLM responses
- **StructuredOutputParser**: Legacy parser for custom response schemas

### Chaining
All examples demonstrate LangChain's powerful chaining capabilities:
```python
chain = template | model | parser
result = chain.invoke({'topic': 'your_topic'})
```

### Prompt Templates
Templates define the structure and format of prompts sent to LLMs, with support for:
- Input variables
- Partial variables (like format instructions)
- Dynamic content injection

## Examples Output

### JSON Parser
```json
{
  "facts": [
    "Black holes have such strong gravity that not even light can escape",
    "They form when massive stars collapse at the end of their lives",
    "The boundary around a black hole is called the event horizon",
    "Black holes can merge and create gravitational waves",
    "They play a crucial role in galaxy formation and evolution"
  ]
}
```

### Pydantic Parser
```python
Person(
    name="Priya Fernando",
    age=25,
    city="Colombo"
)
```

## Best Practices

1. **Choose the right parser**: Use JSON for simple structures, Pydantic for validation
2. **Handle errors**: Implement try-catch blocks for parsing failures
3. **Validate inputs**: Use Pydantic models for data validation
4. **Chain efficiently**: Combine multiple operations for complex workflows
5. **Environment security**: Never commit API keys to version control

## Troubleshooting

### Common Issues

1. **API Key Errors**: Ensure your `.env` file contains valid API keys
2. **Model Loading**: Check your internet connection for HuggingFace model downloads
3. **Parsing Errors**: Verify that your prompts generate the expected output format
4. **Dependency Issues**: Ensure all required packages are installed

### Getting Help

- Check the [LangChain documentation](https://python.langchain.com/)
- Review the [HuggingFace documentation](https://huggingface.co/docs)
- Open an issue in this repository for specific problems

## Contributing

Feel free to contribute by:
- Adding new parser examples
- Improving existing code
- Adding error handling
- Creating additional use cases

## License

This project is open source and available under the MIT License.
