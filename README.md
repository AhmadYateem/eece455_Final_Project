# Steganography Web Application

A web application for hiding secret messages in text and images using steganography techniques, with optional AES encryption for added security.

## What is Steganography?

Steganography is the practice of hiding secret information within ordinary, non-secret data. Unlike encryption (which makes data unreadable), steganography hides the very existence of the secret message.

## Features

- **Text Steganography**: Hide messages using invisible Unicode characters (zero-width spaces)
- **Image Steganography**: Embed data in images using LSB (Least Significant Bit) technique
- **AES Encryption**: Optional 256-bit encryption before hiding messages
- **Detection Tools**: Analyze text and images for hidden content
- **AI Chatbot**: Get help understanding steganography concepts
- **REST API**: Full API access for all features
- **User Authentication**: JWT-based authentication system

## Installation

1. Clone the repository:
```bash
git clone https://github.com/AhmadYateem/eece455_Final_Project.git
cd eece455_Final_Project
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the application:
```bash
python app.py
```

4. Open your browser and go to `http://localhost:5000`

## Project Structure

```
├── app.py              # Main Flask application
├── text_stego.py       # Text steganography implementation
├── image_stego.py      # Image steganography (LSB) implementation
├── crypto.py           # AES encryption/decryption
├── secure_stego.py     # Combined encryption + steganography
├── auth.py             # User authentication (JWT)
├── database.py         # SQLite database operations
├── chatbot_ai.py       # AI chatbot integration
├── features.py         # Detection and analysis features
├── metrics.py          # Image quality metrics (PSNR, SSIM)
├── security.py         # Security utilities
├── requirements.txt    # Python dependencies
└── static/             # Frontend files (HTML, CSS, JS)
```

## Usage

### Web Interface

The web interface provides an easy way to:
- Hide text messages in cover text
- Embed messages in images
- Extract hidden messages
- Detect steganography in files

### API Examples

**Hide a message in text:**
```bash
curl -X POST http://localhost:5000/api/text/encode \
  -H "Content-Type: application/json" \
  -d '{"cover_text": "Hello world", "secret": "hidden message"}'
```

**Extract hidden message:**
```bash
curl -X POST http://localhost:5000/api/text/decode \
  -H "Content-Type: application/json" \
  -d '{"stego_text": "..."}'
```

## Technologies Used

- **Backend**: Python, Flask
- **Frontend**: HTML, CSS, JavaScript
- **Cryptography**: AES-256 encryption
- **Image Processing**: Pillow, NumPy
- **Authentication**: JWT tokens
- **Database**: SQLite

## Course Information

EECE 455 - Computer and Network Security  
Final Project

## License

MIT License
