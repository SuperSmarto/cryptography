# cryptography
chatting via png in a way that no intelligence agency can crack
# Noise Cryptography

**Noise Cryptography** is a visual encryption system that hides secret text messages inside seemingly completely random image noise (grayscale pixels). The project consists of two standalone GUI applications: a **Generator** for creating key images and encrypted target images, and a **Decoder** for rapidly decrypting the hidden messages.

---

## How It Works

The method is based on a symmetric key-image approach (similar to a One-Time Pad / codebook principle at the pixel level):

1. **The Base Key Image (`Base Image`):**
   - For every supported character (`A–Z`, `Ä`, `Ö`, `Ü`, `ß`, space, `.`, `?`, `!`, `,`, `-` — 36 symbols in total), thousands of unique, cryptographically random 200-pixel sequences (`secrets.token_bytes`) are generated and stacked vertically into a narrow grayscale image (width: 200 px).
   - Because each character can be represented by thousands of different noise patterns (homophonic substitution), repeated letters in a text never produce identical pixel patterns.

2. **Encryption (`Noise Cryptography Generator`):**
   - The generator creates a square image of the desired resolution (e.g., `1000×1000` pixels) filled entirely with cryptographically secure random noise.
   - The characters of the secret message are translated into randomly selected 200-pixel code variants from the base image and embedded into the target image's pixel stream with variable, random spacing (jitter).
   - Visually, the result is indistinguishable from pure white noise. Optionally, you can enable *"Highlight codes in preview"* to highlight where the characters are placed within the noise.

3. **Decryption (`Noise Cryptography Decoder`):**
   - The decoder loads the base key image and builds a high-performance 64-bit prefix hash table (for the first 8 bytes of each pattern) alongside a complete byte-lookup dictionary.
   - Using NumPy sliding windows, the decoder scans the target image for known 200-pixel sequences within milliseconds and reconstructs the original message.

---

## Prerequisites & Installation

**Python 3.10 or newer** is required to run the applications.

### 1. Install Dependencies

Install the required Python libraries (`numpy` and `Pillow`) via your command line / terminal:

```bash
pip install numpy pillow
```

*(Note: `tkinter` for the graphical user interface comes pre-installed with most Python installations on Windows and macOS. On Ubuntu/Debian, you can install it if needed via `sudo apt install python3-tk`.)*

### 2. Run the Applications

Make sure both files (`noise_cryptography_generator.py` and `noise_cryptography_decoder.py`) are located in your project directory.

**Start the Generator:**
```bash
python noise_cryptography_generator.py
```

**Start the Decoder:**
```bash
python noise_cryptography_decoder.py
```

---

## Usage Guide

### Step 1: Encrypt a Message (Generator)
1. Run `noise_cryptography_generator.py`. A new base key image is automatically generated on startup.
2. *(Optional)* Adjust the number of noise variants per character under **Codes/Char** (default: `2500`) and save the base image as a lossless `.png` file via **Save Base...**. **Important:** The recipient needs this exact base file to decrypt the message!
3. Type your secret message into the middle text box.
4. Select the desired image size under **Target Size (px)** (e.g., `1000` for `1000×1000` pixels) and click **Generate 1000×1000**.
5. Save the generated noise image as a `.png` file via **Save 1000×1000...**.

### Step 2: Decrypt a Message (Decoder)
1. Run `noise_cryptography_decoder.py`.
2. Click **1. Load Base...** and select the previously saved base key image.
3. Click **2. Load Target Image...** and select the encrypted target image.
4. Decryption starts automatically (or can be triggered manually via **3. Decode Message**) and displays the plaintext in the right-hand output box.

---

## Important Notes
- **Use Lossless Formats:** Always save base and target images as `.png` (or `.bmp`/`.tiff`). Lossy formats like `.jpg` alter pixel values through compression and will render the patterns unreadable.
- **Security:** The base key image acts as a secret key and must be shared over a secure channel separate from the encrypted target image.
