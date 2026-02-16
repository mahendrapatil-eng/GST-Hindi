# GST-Hindi

---

```md
# 🗂️ Vyapar TaxOne GST Automation Module – Trainer’s Handbook (Conversational Style)

**For:** Sales & Support Teams  
**Module:** GST Automation  
**Trainer Version:** Internal Use Only  

---

# 🧭 1. GST Automation Module में आपका स्वागत है

Hey team! 👋  

इस session में हम explore करेंगे Vyapar TaxOne का एक powerful feature — **GST Automation**.

यह सिर्फ एक dashboard नहीं है — यह एक automation layer है specially CAs और Accountants के लिए, जिससे वे अपने सभी clients का GST compliance monitor, reconcile और manage कर सकते हैं — directly Vyapar TaxOne के अंदर।

## 🎯 By the end of this module, you’ll understand:

- Each section क्या करता है (Dashboard, Company Summary, Notices & Orders, GST Reconciliation & Return Filing – R1 & 3B)  
- Clients को setup और usage कैसे guide करना है  
- Prospects को इसका value कैसे pitch करना है  
- Common issues कैसे troubleshoot करने हैं  

Let’s jump in 🚀  

---

# ⚙️ 2. Why We Built This

आज हर CA multiple GSTINs handle करता है, dozens of clients manage करता है और hundreds of filings file करता है।

Earlier, उन्हें GST portal पर बार-बार login करना पड़ता था सिर्फ यह check करने के लिए:

- Filing status (Online / Late / Not Filed)  
- Notices received  
- Return mismatches  

यह process time-consuming भी था और error-prone भी।

With Vyapar TaxOne GST Automation, हमने सोचा:

> “Why not bring the entire GST visibility — filings, notices, returns और compliance health — into one single place?”

और यही काम यह module करता है।

---

# 🧩 3. Dashboard & Company Overview

GST Automation module के 3 major sections हैं:

1. **Dashboard** – Big picture compliance view  
2. **Company Summary** – Single company deep dive  
3. **Notices & Orders** – Government communication tracking  

---

# 📊 3.1 Dashboard – “The Compliance Control Room”

Dashboard first screen है जो GST Automation open करते ही दिखती है।

## 🧠 What It Shows:

- GSTIN validity (Active / Cancelled / Suspended / Invalid)  
- GSTR-1 & GSTR-3B filing status  
- Current month filing summary  
- Notices & alerts (graphical format)  

Imagine करें:

आप 60 clients handle करते हैं। Normally 60 GST logins open करने पड़ते।  
अब सिर्फ Vyapar TaxOne open करें — और seconds में सभी clients का compliance health देखें।

## 💬 For Sales

Use this line in demo:

> “With Vyapar TaxOne, your clients’ entire GST filing health is visible at a glance — no manual checks, no portal hopping.”

## 💬 For Support

If data not showing:

1. GSTIN added in Client & Company?  
2. GST credentials connected in GST Manager?  
3. GST number correct & active?  

---

# 🧾 3.2 Company Summary – “Your Client’s GST Storyboard”

किसी company पर click करने पर full filing analytics दिखता है।

## 🔍 What’s Inside:

- Return Filing Tracker (Online / Late / Processing)  
- GSTR-1 & GSTR-3B summary  
- Graphs:
  - GSTR-1 vs GSTR-3B  
  - GSTR-2B vs GSTR-3B  
  - Interest Paid vs Late Fees Paid  
- Tax Ledger Summary (Payable / Paid / Pending)  
- One-click GST Summary PDF  

## 💬 For Sales

> “You can share a professional one-page GST summary PDF directly with your client.”

## 💬 For Support

If data missing:

- Check GST credentials  
- Ensure GST Connected  
- Perform Sync again  

---

# 📬 3.3 Notices & Orders – “Never Miss a Notice Again”

GST portal से issued सभी notices automatically fetch होते हैं।

## 🧭 Key Points:

- ‘GST Connected’ button fetches portal data  
- Notice types:
  - General Notices (FYI only)  
  - Additional Notices (Action required)  
- Calendar View & Company View  
- Direct download option  

---

# 🔐 IMPORTANT: Data Sync & Portal Fetching

## 🗂️ Option 1 — OTP Sync (Manual)

- OTP registered mobile/email पर  
- Valid for 6 hours  
- Suitable for occasional sync  

## 🗂️ Option 2 — Desktop App Sync (Automated)

- Uses saved GST credentials  
- Faster & recurring sync  
- Recommended for multi-GSTIN firms  

### Pre-Requisites:

1. GST credentials correct हों  
2. If not fetching → retry password + OTP  
3. GST portal browser में open न हो  

### Sync Options:

- Global Sync → Full data sync  
- Month-wise Sync → Selected month only  

---

# 🧾 Section 2: GST Reconciliation

## 1️⃣ Overview

यह module GST Portal और Tally data की line-by-line comparison करता है based on:

- GSTIN  
- Invoice Number  
- Invoice Date  
- Taxable Amount  
- Tax Amount  

---

## 2️⃣ Supported Reconciliation Types

- GSTR-1 vs Tally Sales Register  
- GSTR-2A / 2B / IMS vs Tally Purchase Register  

Credit Notes, Debit Notes & Journal Entries automatically included होते हैं।

---

## 3️⃣ Match Categories

| Match Type | Description |
|------------|------------|
| Exact Match | 99–100% match |
| Suggested Match | Minor differences |
| Partial Match | Major mismatch |
| Not in Portal | Present in Tally only |
| Not in Books | Present in Portal only |

---

## 4️⃣ Error Configuration

Location: `More Action > Error Configuration`

Settings:

- Round-off tolerance  
- Invoice number tolerance  
- Date allowance  
- Amount tolerance (₹200 etc.)  
- Auto Forward/Backward  

---

## 5️⃣ Best Practices

- Correct GST rate configuration in Tally  
- Proper GSTIN & state  
- Maintain correct invoice numbers  
- Sync Masters before Vouchers  
- Review data periodically  

---

# 📘 Invoice Management System (IMS)

## Available Actions:

- ✅ Accept  
- ❌ Reject  
- ⏳ Pending  

## ITC Comparison:

- As per Vyapar TaxOne  
- As per GSTR-3B  
- As per GSTR-2B  

Suggested invoices → One-click Accept → Submit to Portal  

---

# 📑 Section 4: Return Filing (GSTR-1 / IFF / 3B)

## GSTR-1 / IFF Filing

Supports:

- Government Excel formats  
- Amazon / Flipkart files  
- OCR JPG/PDF  
- Any Format Upload  

No reformatting required.

---

## Validation (Rule 59, CGST Rules 2017)

- Invalid Invoice Number  
- Invalid GSTIN  
- POS mismatch  
- Invalid Tax Rate  
- Duplicate Invoice  

Review & Fix Errors panel available.

---

## GSTR-3B Filing

- Auto-fetched data  
- Editable ITC & liability  
- Payment of Tax  
- File Return  

Interface similar to GST portal.

---

# ⭐ Key Advantages

- All file formats supported  
- Integrated error detection  
- Direct linkage with Reconciliation & IMS  
- Complete GST automation ecosystem  

---

# 🏁 Demo Closing Line

> “Vyapar TaxOne’s GST Automation isn’t just software — it’s a CA’s compliance command center.”
```

---

If you want, I can now:

* Add **Table of Contents with anchor links**
* Add **GitHub collapsible sections**
* Make it **enterprise documentation style**
* Or convert it into **Developer Documentation structure**

Tell me your target usage (GitHub / Client Documentation / Internal Wiki).
