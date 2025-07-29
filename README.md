# API Payload Decoder & Verifier

A simple, client-side web tool to decode a Base64 encoded payload and verify its HMAC-SHA256 signature. This utility runs entirely in your browser, ensuring that your sensitive data, like secret keys, is never transmitted over the network.

---

## ✨ Features

* **Base64 Decoding**: Decodes any Base64 string into a human-readable, formatted JavaScript Object (JSON).
* **HMAC-SHA256 Verification**: Verifies the payload's integrity and authenticity by comparing a provided HMAC-SHA256 hash against a computed one.
* **Fully Client-Side**: All operations are performed locally in your browser using the standard Web Crypto API. Nothing is ever sent to a server.
* **UTF-8 Support**: Correctly decodes Base64 strings that represent UTF-8 encoded data.
* **Responsive UI**: A clean and easy-to-use interface built with Tailwind CSS.

---

## 🚀 How to Use

Since this is a single HTML file, you can use it directly without any build steps or server setup.

1.  Download the `index.html` file from this repository.
2.  Open the `index.html` file in any modern web browser (e.g., Chrome, Firefox, Edge).
3.  **Paste the Base64 encoded string** into the `Base64 Payload` text area.
4.  To verify the payload, paste the **expected HMAC-SHA256 hash** (in hexadecimal format) into the corresponding input field.
5.  Enter the **secret key** that was used to sign the payload into the `HMAC Secret Key` field.
6.  Click the **"Decode and Verify"** button.
7.  The decoded JSON object will appear in the output box on the right, and the hash verification result will be displayed directly above it.

---

## 🛠️ How It Works

The tool's logic is self-contained within the HTML file and relies on standard browser APIs.

### Decoding Process

1.  The Base64 input string is first decoded into a binary string using the `atob()` function.
2.  This binary string is converted into a `Uint8Array` to represent the raw byte data.
3.  The `TextDecoder` API is then used to decode this byte array as a UTF-8 string. This correctly handles multi-byte characters that might be present in the original data.
4.  Finally, `JSON.parse()` converts the resulting JSON string into a JavaScript object, which is then pretty-printed for display.

### Verification Process

1.  The verification uses the **Web Crypto API** (`crypto.subtle`), which is a secure and standard way to perform cryptographic operations in the browser.
2.  The provided `HMAC Secret Key` is imported using `crypto.subtle.importKey`.
3.  The HMAC-SHA256 signature is computed using `crypto.subtle.sign`. **Important:** The signature is calculated based on the **original Base64 payload string**, not the decoded JSON.
4.  The computed signature (an `ArrayBuffer`) is converted into a hexadecimal string.
5.  This computed hex string is then compared to the provided hash to determine if the verification is successful.

---

## License

This project is licensed under the MIT License.
