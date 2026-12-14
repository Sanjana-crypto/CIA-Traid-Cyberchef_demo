## 🔒 Demo 2: Confidentiality (AES encryption)

**Goal:** show that encrypted data is unreadable without the key, even if it is stolen.

### Steps (CyberChef)
1. **Input:** `Student A, Marks: 85, Phone: 123456789`
2. Add **AES Encrypt** with the demo key and IV from [`recipes.txt`](recipes.txt), Mode **CBC**, Output **Hex**.
3. The output is unreadable ciphertext.
4. Paste the ciphertext into Input and use **AES Decrypt** with the same settings to restore the text.
5. Change one character of the key and the output turns to garbage.

| Encrypted | Decrypted |
|---|---|
| ![Encrypted](screenshots/03-aes-encrypted.png) | ![Decrypted](screenshots/04-aes-decrypted.png) |

**Takeaways:** encrypt data at rest and in transit, and store keys separately from the data.

---
