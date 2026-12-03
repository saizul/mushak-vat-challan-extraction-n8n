# Mushak-6.3 VAT Challan Extraction — Bangla Invoice AI, VAT Checks & Purchase Register

Accountants in Bangladesh retype every Mushak-6.3 tax challan into the purchase register and check the VAT by hand. This system reads a challan photo or text (Bangla script and Bangla digits), checks BIN format, allowed VAT rates, line and total arithmetic and the credit window, then prepares the Mushak-6.1 purchase register row, a Bangla explanation and a correction e-mail to the supplier.

**▶ Live demo:** https://n8n.saizul.com/form/demo-mushak-vat  
**📄 Case study:** https://saizul.com/project/?id=mushak-vat-extraction

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

Input tax credit is lost when a challan has a wrong BIN, a miscalculated VAT line or arrives late, and finding that by hand across hundreds of challans is slow. Generic OCR tools do not understand Mushak forms or Bangla digits.

## Architecture

```mermaid
flowchart LR
  S0["Challan<br/><small>photo or text · Bangla digits</small>"]
  S1["SW1 · Extractor<br/><small>free vision AI · Nemotron VL</small>"]
  S2["SW2 · VAT rules<br/><small>BIN · rates · maths · window</small>"]
  S3["SW3 · Register writer<br/><small>AI · Mushak-6.1 row</small>"]
  S4["Supplier e-mail<br/><small>only if a check fails</small>"]
  S5["Accounts<br/><small>sheet · Tally · ERP</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

## Workflows (4)

| Workflow | What it does |
|---|---|
| Main · Read challan (public form) | Accepts a JPG, PNG or WEBP photo or pasted text (a Bangla sample with a hidden VAT mistake is built in), rate-limited. |
| SW1 · Extract challan | Free vision model (Nemotron VL, Gemma fallback) extracts seller and buyer BIN, challan number, date, items, rates and totals, converting Bangla digits. |
| SW2 · VAT rules engine | Deterministic checks: Mushak-6.3 detected, BIN format, allowed rates 15/10/7.5/5 %, VAT per line, totals and a simplified credit window, then the claimable credit. |
| SW3 · Register entry + explanation | Writes the Mushak-6.1 purchase register row, a Bangla explanation for the accountant and a supplier correction e-mail when needed. |

## Try the demo

1. Open the demo and press Read challan to use the Bangla sample.
2. See which line has the wrong VAT and how much credit is claimable.
3. Or upload a photo of a sample challan (never a confidential one).

## What it changes

- Challans are captured without retyping
- VAT mistakes are found before the return is filed, not during an audit
- Purchase register rows are consistent
- Supplier correction requests are drafted automatically

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `whisper-large-v3-turbo` on Groq and `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order** (sub-workflows first, main last):
   - `workflows/sub-1-extract-challan-free-vision-text-ai.json` — BD3 · Mushak 6.3 · 1 Extract challan (free vision/text AI)
   - `workflows/sub-2-vat-rules-engine.json` — BD3 · Mushak 6.3 · 2 VAT rules engine
   - `workflows/sub-3-purchase-register-mushak-6-1-entry-explanation.json` — BD3 · Mushak 6.3 · 3 Purchase register (Mushak-6.1) entry + explanation
   - `workflows/main-mushak-6-3-vat-challan-ai.json` — BD 3 · Mushak 6.3 VAT Challan Extraction (public demo · main)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. Publish/activate the sub-workflows, then the main workflow, and open the form URL n8n shows on the trigger node.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Is this tax advice?**  
No. The demo uses simplified rules for illustration. A production version is configured with your accountant against the current VAT and SD Act and NBR rules.

**Can it read handwritten challans?**  
Clear printed challans work best. Free vision models struggle with poor photos and handwriting; paid models do much better.

**Where does the data go?**  
In the demo nothing is stored beyond the n8n execution log, which is pruned. In production rows go to your Google Sheet, Tally or ERP.

**Can it handle Mushak-6.1 and 6.2 too?**  
Yes. The same pattern extracts and checks other Mushak forms; each form gets its own field list and rules.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real CRM, courier, payment or accounting systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
