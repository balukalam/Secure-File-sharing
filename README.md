# 🔐 SecureShare – Password Protected File Sharing

SecureShare is a secure client-side web application that allows users to encrypt and decrypt files using password-based encryption. The application uses **AES-GCM encryption** and **SHA-256 hashing** through the Web Crypto API to ensure secure file sharing.

Since encryption and decryption happen entirely in the browser, no file is uploaded to any server, ensuring maximum privacy and security.

---

## 🚀 Features

* 🔐 Password-based file encryption
* 📤 Send (Encrypt) files securely
* 📥 Receive (Decrypt) encrypted files
* 🖼️ Supports all file types:

  * Images (`.jpg`, `.png`)
  * Documents (`.pdf`, `.docx`, `.txt`)
  * Videos (`.mp4`)
  * ZIP files and more
* 🔒 AES-GCM encryption algorithm
* 🔑 SHA-256 password hashing
* 🌐 Works entirely in browser
* 📱 Responsive and modern UI
* 💻 GitHub Pages compatible

---

## 🛠️ Technologies Used

| Technology     | Purpose                 |
| -------------- | ----------------------- |
| HTML5          | Structure               |
| CSS3           | Styling                 |
| JavaScript     | Application logic       |
| Web Crypto API | Encryption & Decryption |
| AES-GCM        | File encryption         |
| SHA-256        | Password hashing        |
| GitHub Pages   | Deployment              |

---

## 🏗️ Architecture

```
User
  │
  ▼
Upload File
  │
  ▼
Enter Password
  │
  ▼
SHA-256 Key Generation
  │
  ▼
AES-GCM Encryption
  │
  ▼
Encrypted File (.enc)
  │
  ▼
Share File + Password
  │
  ▼
Receiver Uploads .enc File
  │
  ▼
Enter Password
  │
  ▼
AES-GCM Decryption
  │
  ▼
Original File
```

---

## 🔄 Workflow

### 📤 Send File

1. Click **Send File**
2. Select a file
3. Enter password
4. File is encrypted using AES-GCM
5. Download the encrypted `.enc` file
6. Share the file and password separately

### 📥 Receive File

1. Click **Receive File**
2. Upload `.enc` file
3. Enter password
4. File is decrypted
5. Download original file

---

## 🔐 Security

* **AES-GCM** provides authenticated encryption.
* **SHA-256** converts the password into a cryptographic key.
* All processing occurs locally in the browser.
* No server or database is used.
* Files never leave the user's device unencrypted.

---

## 📂 Project Structure

```bash
SecureShare/
│
├── index.html
├── README.md
```

---

## ▶️ Running the Project

### Local

Simply open:

```bash
index.html
```

in your browser.

---

## 🌐 Deploy on GitHub Pages

1. Create a repository on GitHub.
2. Upload project files.
3. Go to:

```text
Settings → Pages
```

4. Select:

```text
Branch: main
Folder: /root
```

5. Save changes.

Your site will be available at:

```text
https://username.github.io/repository-name
```

---

## 📸 Screenshots

Add screenshots of:

* Home Page
* Send File Page
* Receive File Page
* Encryption Success
* Decryption Success

---

## 🎯 Expected Outcome

The project provides a secure and user-friendly platform for sharing files with password protection, ensuring that only authorized users can access the shared content.

---

## 📚 References

1. Web Crypto API Documentation
2. MDN JavaScript Documentation
3. AES-GCM Cryptography Standard
4. SHA-256 Hashing Algorithm

---

## 👨‍💻 Author

**Kalam Bala Murali Krishna**
Computer Science (Artificial Intelligence)
Pragati Engineering College

---

## 📜 License

This project is developed for educational and academic purposes.
