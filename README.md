# API Payload Decoder & Verifier

Turns a Base64 payload from the ingest API back into readable JSON and checks that its HMAC-SHA256 hash is correct.

**[Open the tool](https://abelparayil.github.io/PPLIO-API-Payload-Decoder-Verifier/)**

<a href="https://abelparayil.github.io/PPLIO-API-Payload-Decoder-Verifier/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
    <img src="docs/screenshot.png" alt="API Payload Decoder & Verifier with sample data loaded">
  </picture>
</a>

## How to use it

1. Paste the Base64 payload.
2. To verify it, also enter the hash (hex) and the secret key (WebExtPSK). Leave them empty if you only want to decode.
3. Select **Decode and verify**.

If the hash doesn't match, the tool shows the provided and computed values together so you can compare them. To see how it works first, select **Load sample**.

If you copied the payload from a URL, URL-decode it first (for example, `%3D` should be `=`).

## How it works

- **Decoding:** the Base64 text is decoded as UTF-8 and parsed as JSON.
- **Verifying:** the hash is computed from the original Base64 text, not from the decoded JSON, and compared with the one you entered.

## Privacy

Everything runs in your browser. What you paste or type is never sent to a server.

## Run it locally

The whole tool is one file with no build step. Download `index.html` and open it in a current version of Chrome, Edge, Firefox or Safari. It only goes online to load its fonts, and falls back to system fonts without a connection.

## Related tools

- [SQL Statistics Parser](https://github.com/abelparayil/MSSQL-Statistics-Aggregator): add up CPU time, elapsed time and logical reads from SQL Server STATISTICS output
- [PPLIO Universal Sync Tester](https://github.com/abelparayil/PPLIO-API-Request-Creator): build and sign test payloads for the PPLIO sync endpoints
- [Encrypted Storage Data Decryptor](https://github.com/abelparayil/PPLIO-Encrypted-Storage-Data-Decryptor): decrypt AES-GCM strings from browser local storage into readable JSON

## License

This project is licensed under the [MIT License](LICENSE).
