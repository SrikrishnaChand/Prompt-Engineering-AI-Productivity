
# 02. Structured Outputs in Prompt Engineering

## 1. Introduction

Structured output means instructing an AI model to generate information in a specific format, such as JSON, tables, or lists.

It makes AI responses easier to read, process, and use in applications.

## 2. JSON Output

JSON stands for JavaScript Object Notation. It is a lightweight data format used to store and exchange information.

### Example Prompt

You are an AI assistant. Extract the following information and return it in valid JSON format.

Input:
"My name is Rahul. I am 22 years old. I am learning Python."

Expected Output:

{
  "name": "Rahul",
  "age": 22,
  "skill": "Python"
}

## 3. Text Summarization

Summarization means converting long text into a shorter version while preserving important information.

### Example Prompt

Summarize the following paragraph in 3 bullet points using simple English.

"Artificial Intelligence is transforming industries by automating tasks, improving decision-making, and helping people solve complex problems. It is widely used in healthcare, education, finance, and transportation."

### Expected Output

- AI automates tasks and improves decision-making.
- It helps solve complex problems.
- It is used in healthcare, education, finance, and transportation.

## 4. Text Classification

Classification means assigning text to predefined categories.

### Example Prompt

Classify the following customer feedback as Positive, Negative, or Neutral.

Input:
"The delivery was fast and the product quality was excellent."

### Expected Output

Category: Positive

Reason: The customer is satisfied with the delivery and product quality.

## 5. Content Generation

Content generation means using AI to create new text based on instructions.

### Example Prompt

Write a professional email requesting an internship opportunity.

Requirements:
- Formal tone
- Simple English
- Maximum 100 words
- Include a subject line

## 6. Benefits of Structured Outputs

- Improves readability.
- Makes data easier to process.
- Reduces ambiguity.
- Helps integrate AI with software applications.
- Improves consistency of responses.

## Conclusion

Structured outputs help generate organized and predictable AI responses. JSON, summarization, classification, and content generation are useful applications of prompt engineering.
