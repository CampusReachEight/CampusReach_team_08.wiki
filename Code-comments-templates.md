For this markdown code: ## Template code:
---
### **1. TIP**

````markdown
> 💡 **Tip**
> Description of the tip or suggestion.
>
````

---

### **2. WARNING**

````markdown
> ⚠️ **Warning**
> Description of the potential issue or risk.
>
````

---

### **3. CAUTION**

````markdown
> ❗ **Caution**
> Description of something that requires careful handling.
> 
````

---

### **4. INFO**

````markdown
> ℹ️ **Info**
> General information or context for the reviewer.
> 
````
--- 
## Example outputs:
---
### **1. TIP**

> 💡 **Tip**
> Run unit tests after each change to catch regressions early. Use `npm test --watch` for fast feedback.

---

### **2. WARNING**

> ⚠️ **Warning**
> Pushing directly to `main` without a code review can introduce critical production failures. Require at least one approval.

---

### **3. CAUTION**

> ❗ **Caution**
> Store API keys in a secrets manager — never commit them to the repository. If exposed, rotate immediately.

---

### **4. INFO**

> ℹ️ **Info**
> Project runs on Node.js 18 and PostgreSQL 14. Patch dependencies monthly and run `npm audit` before releases. can you 1. Make it so the outines have different colors depending on the type of comments (e.g. info = blue, tip = green, caution = red and warning = orange) 2. Make it so after each of the 4 code templates, there is a clickable text [Output preview available here] that redirects to the corresponding output example