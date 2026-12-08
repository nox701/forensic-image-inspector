# 🔍 Forensic Image & Privacy Inspector

**Live Demo:** [https://github.io](https://github.io)

A lightweight, **100% client-side** digital forensics and data privacy web application built to inspect hidden image metadata, detect structural anomalies, and generate verifiable forensic reports without uploading sensitive user files to any external server.

## 🛡️ Key Cybersecurity Features
* **EXIF & Metadata Extraction:** Parses hidden camera make/model, timestamps, software signatures, and GPS coordinates.
* **Deep Forensic & Byte-Level Analysis:** Evaluates file structure beyond standard EXIF tags—including Shannon entropy, social media compression fingerprints, and trailing bytes after End-of-File (`EOF`) markers.
* **Cryptographic Integrity (SHA-256):** Computes a unique SHA-256 hash locally via the browser's Web Crypto API to verify evidence integrity.
* **Zero-Trust Local Architecture:** All processing occurs strictly inside browser memory (RAM); zero data leaves the user's device.
* **Automated Evidence Reporting:** Exports structured `.TXT` forensic reports for documentation and analysis.

## ⚠️ Known Limitations & Engineering Observations
* **Modern OS Privacy Stripping:** Contemporary mobile operating systems and messaging apps automatically strip or sandbox GPS tags during sharing, limiting geolocation recovery on compressed files.
* **Binary Noise Filtering:** Raw byte scanning naturally encounters harmless technical headers (such as `ICC_PROFILE` and `XMP` color metadata), which must be distinguished from true steganographic payloads.
