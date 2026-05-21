# LSTM Text Generator

## Overview
This project uses an LSTM (Long Short-Term Memory) model to generate text based on a dataset.

## Dataset
Shakespeare text dataset (public domain).

## Features
- Text preprocessing
- Tokenization
- LSTM model training
- Text generation

## Sample Output
Input: "to be or not to be"  
Output: "to be or not to be the the the the the"

## Technologies Used
- Python
- TensorFlow / Keras

## How to Run
1. Install dependencies (tensorflow, numpy)
2. Run the Python script
3. Generate text using seed input

## Note
Due to limited training epochs and smaller dataset, the generated text may repeat words. Increasing epochs and dataset size improves output quality.