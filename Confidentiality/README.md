## 🔒 Demo 2: Confidentiality (AES encryption)

---

**Goal:** show that encrypted data is unreadable without the key, even if it is stolen.

---

### Steps (CyberChef)
1. **Input:** `Student A, Marks: 85, Phone: 123456789`
2. Add **AES Encrypt** with the demo key and IV from [`recipes.txt`](recipes.txt), Mode **CBC**,
3. Output **Hex**.
4. The output is unreadable ciphertext.
5. Paste the ciphertext into Input and use **AES Decrypt** with the same settings to restore the text.
6. Change one character of the key and the output turns to garbage.

---

### Screenshots

| Encrypted | Decrypted |
|---|---|
| ![Encrypted](aes-encrypted.png) | ![Decrypted](aes-decrypted.png) |

---

### Takeaways

- AES encryption converts readable plaintext into ciphertext.
- Decryption converts ciphertext back into the original plaintext.
- The encryption key must be protected.
- Encryption helps maintain data confidentiality.
