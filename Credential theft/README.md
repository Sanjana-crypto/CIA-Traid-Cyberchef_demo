
## 🔑 Demo 3: Credential theft (MD5 vs bcrypt)

---

**Goal:** show why weak password hashing fails after a database breach.

---

### Steps (CyberChef)
1. **Input:** `password123` (a fake password)
2. Apply **MD5**. A public lookup service cracks it in seconds.
3. Apply **Bcrypt** instead. It adds a random salt and is deliberately slow, so the same password gives a different hash each time and lookups find nothing.

---

| MD5 (weak) | Bcrypt (strong) |
|---|---|
| ![MD5](screenshots/05-md5-cracked.png) | ![Bcrypt](screenshots/06-bcrypt-not-found.png) |

---

**Takeaways:** use bcrypt (or similar) with salt, never reuse passwords, and enable MFA.

---
