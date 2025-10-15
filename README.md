# Transformer Model from "Attention Is All You Need"

A PyTorch implementation of the Transformer model from the paper [Attention Is All You Need](https://arxiv.org/abs/1706.03762), built from scratch.

## Description

This project provides a modular implementation of the Transformer architecture, breaking down its core components into easy-to-understand modules. The implementation includes:

- Self-attention and multi-head attention mechanisms
- Positional encodings
- Encoder and decoder blocks
- Full sequence-to-sequence architecture

This is an educational implementation designed to help understand the inner workings of the Transformer model.

## Installation

To get started, clone the repository and install the required dependencies.

1. **Clone the repository:**
```bash
   git clone https://github.com/YourUsername/your-repo-name.git
   cd your-repo-name
```

2. **Create a virtual environment (recommended):**
```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies:**
```bash
   pip install -r requirements.txt
```

## Usage

To run the example and see the model in action, execute the main training script:
```bash
python train.py
```

This will initialize the Transformer model with sample data and print the shape of the output tensor.

## Project Structure

The project is organized into the following modules:
```
transformer/
├── attention.py    # Implements the SelfAttention mechanism
├── blocks.py       # Contains the TransformerBlock and DecoderBlock
├── encoder.py      # The Encoder part of the model
├── decoder.py      # The Decoder part of the model
└── model.py        # Assembles the full Transformer architecture

train.py            # Main script to run the model
```

## Requirements

- Python 3.7+
- PyTorch 1.9+

For a complete list of dependencies, see `requirements.txt`.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
