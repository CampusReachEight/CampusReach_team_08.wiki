## Template code:
---
### **1. TIP :bulb:**

````markdown
> [!TIP]
> Description of the tip or suggestion.
>
````



---

### **2. WARNING :warning:**

````markdown
> [!WARNING]
> Description of the potential issue or risk.
>
````

---

### **3. CAUTION :exclamation:**

````markdown
> [!CAUTION]
> Description of something that requires careful handling.
> 
````

---

### **4. INFO :information_source:**

````markdown
> [!INFO]
> General information or context for the reviewer.
> 
````

---

## Example outputs:

---
### **1. TIP :bulb:**

> [!TIP]
> Run unit tests after each change to catch regressions early. Use `npm test --watch` for fast feedback.

---

### **2. WARNING :warning:**

> [!WARNING]
> Pushing directly to `main` without a code review can introduce critical production failures. Require at least one approval.

---

### **3. CAUTION :exclamation:**

> [!CAUTION]
> Store API keys in a secrets manager — never commit them to the repository. If exposed, rotate immediately.

---

### **4. INFO :information_source:**

> [!INFO]
> Project runs on Node.js 18 and PostgreSQL 14. Patch dependencies monthly and run `npm audit` before releases.