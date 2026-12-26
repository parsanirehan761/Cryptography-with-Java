# 🔐 Cryptography with Java

**Exploring Encryption, Decryption, Hashing & Digital Security Using Java**

Cryptography with Java is a practical programming project focused on understanding and implementing cryptographic concepts using Java. It explores how sensitive information can be protected through encryption, decryption, hashing, digital signatures, and secure key management.

This repository is designed as a learning resource for Java developers, students, and cybersecurity enthusiasts who want to understand cryptography through practical coding examples and real-world security applications.

## ✨ Features

- **Text Encryption:** Convert readable messages into encrypted data.
- **Text Decryption:** Recover original messages using the appropriate keys.
- **AES Encryption:** Implement symmetric encryption and decryption.
- **RSA Encryption:** Explore asymmetric public-key cryptography.
- **Hash Generation:** Generate SHA-256 and SHA-512 hashes.
- **Digital Signatures:** Sign messages and verify their authenticity.
- **Key Generation:** Generate cryptographic keys.
- **Secure Random Generation:** Generate cryptographically strong random values.
- **File Encryption:** Explore protecting files using encryption.
- **Encoding & Decoding:** Work with Base64 encoding and decoding.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Security API | Security and cryptographic operations |
| Java Cryptography Architecture (JCA) | Cryptographic framework |
| javax.crypto | Encryption and decryption |
| java.security | Hashing, signatures and key generation |
| Base64 | Binary-to-text encoding |
| Git & GitHub | Version control |

## 📚 Cryptography Topics Covered

### 1. Classical Cryptography
- Caesar Cipher
- Monoalphabetic Cipher
- Vigenère Cipher
- Substitution Cipher

### 2. Symmetric Encryption
- AES
- DES (educational demonstration only)

### 3. Asymmetric Encryption
- RSA
- Public Key Cryptography
- Private Key Cryptography

### 4. Hashing Algorithms
- SHA-256
- SHA-512
- Message Digest

### 5. Digital Security
- Digital Signatures
- Key Generation
- Secure Random Numbers
- Data Integrity
- Authentication

## 📂 Project Structure

```text
Cryptography-with-Java/
│
├── src/
│   ├── classical/
│   │   ├── CaesarCipher.java
│   │   ├── VigenereCipher.java
│   │   └── SubstitutionCipher.java
│   │
│   ├── symmetric/
│   │   ├── AESEncryption.java
│   │   └── DESEncryption.java
│   │
│   ├── asymmetric/
│   │   └── RSAEncryption.java
│   │
│   ├── hashing/
│   │   ├── SHA256.java
│   │   └── SHA512.java
│   │
│   ├── digital_signature/
│   │   └── DigitalSignature.java
│   │
│   └── Main.java
│
├── screenshots/
├── README.md
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- Java JDK 17 or later
- VS Code / IntelliJ IDEA / Eclipse
- Basic understanding of Java programming

### Clone Repository

```bash
git clone https://github.com/parsanirehan761/Cryptography-with-Java.git
```

### Navigate to Project

```bash
cd Cryptography-with-Java
```

### Compile and Run

```bash
javac -d out src/Main.java
java -cp out Main
```

*Note: Adjust the compilation command according to your actual project structure and packages.*

## 🎯 Learning Objectives

- Understand the fundamentals of cryptography.
- Learn encryption and decryption techniques.
- Practice Java Security API.
- Understand symmetric and asymmetric cryptography.
- Explore hashing and digital signatures.
- Develop practical cybersecurity programming skills.
- Improve Java OOP and problem-solving abilities.

## 🔮 Future Improvements

- GUI-based Cryptography Application.
- Password Encryption and Verification.
- Secure File Sharing System.
- Advanced Key Management.
- Hybrid Encryption System.
- Secure Communication Application.
- Interactive Cryptography Learning Dashboard.

## ⚠️ Security Notice

This repository is intended primarily for educational purposes. For real-world security applications, use established cryptographic APIs and secure configurations. Avoid outdated algorithms such as DES and MD5 for security-sensitive operations.

## 👨‍💻 Author

**Rehan Parsani**

Software Developer | Java & Full-Stack Development

- GitHub: https://github.com/parsanirehan761
- LinkedIn: https://www.linkedin.com/in/rehan-parsani-206166453/

---

⭐ If you find this repository useful, don't forget to give it a star!

**Think Deeper. Build Smarter. Innovate Beyond Limits.**
