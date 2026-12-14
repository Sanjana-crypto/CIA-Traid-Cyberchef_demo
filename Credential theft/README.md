
## 🔑 Demo 3: Credential theft (MD5 vs bcrypt)

---

**Goal:** show why weak password hashing fails after a database breach.

---

### Steps (CyberChef)
1. **Input:** `password123` (a fake password)
2. Apply **MD5**. A public lookup service cracks it in seconds.
3. Apply **Bcrypt** instead. It adds a random salt and is deliberately slow, so the same password gives a different hash each time and lookups find nothing.

---

### Screenshots

| MD5 (Weak) | Crackstation (Cracked) |
|---|---|
| ![MD5](md5-cracked.png) | ![Crackstation](Crackstation.png) |

| Bcrypt (Strong) |
|---|
| ![Bcrypt](bcrypt-not-found.png) |

---

**Takeaways:**
- MD5 is a weak hashing algorithm for password storage.
- Crackstation can identify many weak, commonly used hashes.
- Bcrypt is designed for secure password hashing.
- Always use salted password hashing and enable MFA.
