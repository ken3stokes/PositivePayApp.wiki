# Positive Pay Application Documentation

## Table of Contents

1. Introduction
2. Disclaimer
3. Setting Up
4. Usage
5. Features
6. Troubleshooting
7. Acknowledgements

---

## 1. Introduction

The Positive Pay Application is designed to assist with managing and reporting positive pay files. It provides a GUI for easy interaction and offers features like generating, exporting, and reporting of data.

---

## 2. Disclaimer

The data generated and used by this application is **entirely fictional** and auto-generated. It is intended for demonstration and testing purposes only and should not be used for real-world banking or financial transactions.

---

## 3. Setting Up

### Prerequisites

- Python 3.7+
- Required Libraries: `tkinter,` `cryptography`, `fpdf`

### Installation

1. Clone the GitHub repository or download the source code.
2. Install the required libraries using pip:
   ```
   pip install cryptography fpdf
   ```

---

## 4. Usage

1. Run the main.py file:
   ```
   python main.py
   ```
2. The GUI window will pop up, and you can start using the application.

---

## 5. Features

### Generate a Positive Pay File

Click on the "Generate Positive Pay File" button to create a new positive pay file. This will also display the generated data in the window.

### Export Data

Once satisfied with the generated data, click on "Export Positive Pay Data" to export the data to `.txt` files. The files will be saved to specified directories: `UPLOAD` and `BACKUP.`

### Generate Daily and Nightly Reports

Click on the respective buttons to generate daily or nightly reports. These reports are saved in PDF format in the project's root directory.

---

## 6. Troubleshooting

- **Error: Permission Denied**: Ensure you have write permissions in the directory where you're trying to save the report files. Close any open instances of the report files.

---

## 7. Acknowledgments

Special thanks to OpenAI's ChatGPT for guidance and assistance throughout the development process.