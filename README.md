---

**💼 Billing System**
A simple web-based billing application that generates structured bills, supports multiple export formats (TXT, PDF, Excel), and allows easy record-keeping without any backend.

---

### **How it works**

* Collects billing details (creator, client, service, amount, date)
* Automatically calculates and displays total amount
* Generates a formatted bill instantly
* Allows copying the bill text for quick sharing
* Supports downloading bills as:

  * Text file (.txt)
  * PDF (via print)
  * Excel file (.csv for multiple records)

---

### **Run locally**

Open the file directly in your browser:

```bash id="xk6r6k"
open index.html
```

(or just double-click the file)

---

### **Hosting / Usage**

* Can be hosted easily on platforms like:

  * Netlify
  * GitHub Pages
  * Vercel

* No server setup required

* Works directly in browser after hosting

---

### **Notes**

* Built using pure HTML, CSS, and JavaScript (no backend required)
* Works fully offline
* Stores bills temporarily in the browser session (for Excel export)
* No currency symbol is fixed → works with any currency
* Designed for quick and simple manual billing

