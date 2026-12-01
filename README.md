# QnTpixcode

**QnTpixcode** is a small Python project that hides an encrypted text message inside the red channel of PNG image pixels.

## How it works

1. The message is encrypted through the AntCrypt API.
2. The character values are stored in the first color channel of image pixels.
3. The number of characters is encrypted and provided as the password hash needed during decoding.
4. Decoding reads the pixels, decrypts the character values, and returns the original message.

## Requirements

- Python 3
- OpenCV
- Matplotlib
- Requests

Install the dependencies with:

```bash
pip install opencv-python matplotlib requests
```

## Usage

Run the interactive program:

```bash
python main.py
```

Choose `1` to encrypt a message or `2` to decrypt it.

### Hide a message

1. Enter `1`.
2. Enter the path to a PNG image.
3. Enter the message to hide.
4. Enter an output filename.
5. The program creates `<filename>.png` and prints a `Password_hash` value.

### Read a hidden message

1. Enter `2`.
2. Enter the path to the generated PNG image.
3. Enter the `Password_hash` printed during encryption.
4. The original message is printed when decoding succeeds.

## Example image

The repository includes `test.png`. The existing README previously listed `8y@vFh` as its password; verify it against the current program if the bundled file was produced by an earlier version.

## Notes

- Only PNG images are supported by the interactive prompt.
- `test.png` and other source images should have enough pixels to contain the encrypted message.
- Encryption and decryption depend on the external AntCrypt API implemented in `antapi.py`.
- This project is intended as a simple demonstration, not a cryptographically secure steganography solution.
