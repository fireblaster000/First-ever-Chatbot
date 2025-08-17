# Eliza Chatbot - Aleeza

## Overview

Aleeza is a modern implementation of the classic ELIZA chatbot, designed to simulate human-like conversation using rule-based responses and basic emotional intelligence. This project demonstrates both retrieval-based and emotion-aware conversational AI using Python and Jupyter Notebook.

## Features

- **Reflection Table:** Converts pronouns and verb forms between first and second person for natural conversation.
- **Response Table:** Uses regular expressions to match user input and generate contextually appropriate responses.
- **Emotion Detection:** Integrates a machine learning model to classify user input into emotions and respond empathetically.
- **Interactive CLI:** Allows users to chat with Aleeza in a command-line interface.
- **Test Suite:** Includes a set of test sentences to evaluate chatbot responses.

## File Structure

- `Eliza.ipynb` - Main Jupyter Notebook containing all code, documentation, and experiments.
- `responseTable.json` - Primary response table with regex patterns and responses.
- `responseTable2.json` - Alternative response table for emotion-aware responses.

## How It Works

1. **Reflection Table:**  
   Maps pronouns and verbs (e.g., "I" → "you", "am" → "are") to reflect user statements for more natural replies.

2. **Response Table:**  
   Contains regex patterns and corresponding responses. When user input matches a pattern, a response is selected and placeholders (e.g., `%1`) are replaced with reflected text.

3. **Emotion Detection:**  
   Uses the [dair-ai/emotion](https://huggingface.co/datasets/dair-ai/emotion) dataset and a Naive Bayes classifier to predict the emotion of user input. If no regex matches, the bot responds based on detected emotion using the `emotionTable`.

## Usage

### Requirements

- Python 3.7+
- Jupyter Notebook
- Required packages: `datasets`, `scikit-learn`

### Running the Chatbot

1. **Open `Eliza.ipynb` in Jupyter Notebook.**
2. **Run all cells sequentially.**
3. **Interact with the bot using the CLI or test sentences.**

#### CLI Example

```python
command_interface()
```

#### Test Sentences Example

```python
for pair in zip(test_sentences, get_responses(test_sentences, therapist)):
    print('='*72)
    print(pair[0])
    print(pair[1])
```

#### Emotion-Aware Bot Example

```python
intelligent_therapist = IntelligentAleeza(reflectionTable, responseTable, emotionTable, model)
responses = get_responses(test_instances, intelligent_therapist)
for pair in zip(test_instances, responses):
    print('='*72)
    print(pair[0])
    print(pair[1])
```

## Customization

- **Add/Edit Reflections:** Modify `reflectionTable` in the notebook.
- **Add/Edit Responses:** Update `responseTable.json` or `responseTable2.json` with new regex patterns and responses.
- **Emotion Responses:** Edit `emotionTable` in the notebook for custom emotion-based replies.

## References

- [Original ELIZA Paper](https://web.stanford.edu/class/cs124/p36-weizenabaum.pdf)
- [dair-ai/emotion Dataset](https://huggingface.co/datasets/dair-ai/emotion)
- [scikit-learn Documentation](https://scikit-learn.org/stable/)

## License

This project is for educational purposes and does not include any proprietary code from the original ELIZA implementation.

## Authors

- Based on the ELIZA concept by Joseph Weizenbaum.
- Modern implementation and emotional intelligence extension by project contributors.

## Acknowledgements

- MIT for the original ELIZA concept.
- Hugging Face for the emotion dataset.
- scikit-learn for machine learning utilities.
