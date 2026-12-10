# XRechnung & ZUGFeRD 2027 Engineering Checklist (DE / EN)

A practical pre-flight checklist for German B2B e-invoicing (`EN 16931`, `XRechnung 3.0`, `ZUGFeRD 2.2 / 2.3`, and `DATEV` import pipelines).

Need to run a quick check on a real invoice without uploading customer IBANs or tax IDs to an external server? Use our 0-byte local browser validator at **[audit.intellifin.org/en16931](https://audit.intellifin.org/en16931/?utm_source=github&utm_medium=checklist)** (runs entirely in browser RAM; verifiable in DevTools `F12 -> Network` with offline mode enabled).

---

## 1. Germany B2B E-Rechnungspflicht Timeline (2025-2028)

| Effective Date | Scope (DE B2B) | Requirement |
|---|---|---|
| **2025-01-01** | All domestic B2B businesses | **Empfangspflicht**: Must be able to receive and archive EN 16931 structured e-invoices. |
| **2027-01-01** | Businesses with **> 800,000 EUR** prior-year turnover | **Ausstellungspflicht**: Must issue EN 16931 compliant invoices (no paper/plain PDF fallback without exception). |
| **2028-01-01** | All domestic B2B businesses | Full issuing mandate regardless of revenue. |

**Format reality check:**
- [ ] **EN 16931 compliant profiles only:** Use `XRechnung` (UBL 2.1 or UN/CEFACT CII XML) or `ZUGFeRD >= 2.0.1` (`EN 16931 / COMFORT` or `EXTENDED` profile).
- [ ] **Avoid non-compliant ZUGFeRD profiles:** `MINIMUM` and `BASIC-WL` fail EN 16931 VAT requirements under the German Growth Opportunities Act (Wachstumschancengesetz).

---

## 2. KoSIT, PEPPOL & DATEV Top Validation Failures

### `BR-DE-15`: Missing Leitweg-ID / Buyer Reference (`BT-10`)
Even for pure B2B invoices where no public-sector `Leitweg-ID` exists, the KoSIT XRechnung Schematron rule `BR-DE-15` rejects invoices if `BT-10` is missing or empty.

- **XPath (CII):** `/rsm:CrossIndustryInvoice/rsm:SupplyChainTradeTransaction/ram:ApplicableHeaderTradeAgreement/ram:BuyerReference`
- **XPath (UBL):** `/ubl:Invoice/cbc:BuyerReference`
- [ ] For **B2G**: insert the exact `Leitweg-ID` (e.g., `04011000-12345-67`).
- [ ] For **B2B**: populate `BT-10` with the buyer's PO number, cost center, or an agreed fallback token (such as `nicht-vorhanden` or customer ID) rather than omitting the tag.

```xml
<!-- Fails BR-DE-15 (tag omitted or empty) -->
<ram:ApplicableHeaderTradeAgreement>
  <ram:BuyerReference></ram:BuyerReference>
</ram:ApplicableHeaderTradeAgreement>

<!-- Passes BR-DE-15 -->
<ram:ApplicableHeaderTradeAgreement>
  <ram:BuyerReference>PO-2026-4419</ram:BuyerReference>
</ram:ApplicableHeaderTradeAgreement>
```

### `BR-CO-15` & `BR-CO-10`: Rounding & Cent Drift (Rundungsfehler)
ERP exporters frequently calculate `qty * net_price * 1.19` per line in IEEE-754 floating point, sum the unrounded floats, and round only at the invoice header. That creates a `0.01 EUR` mismatch that fails `BR-CO-10` and `BR-CO-15`.

- **`BR-CO-10`:** Header `TaxExclusiveAmount` / `LineTotalAmount` (`BT-106`) must equal the exact sum of all rounded line `LineTotalAmount` (`BT-131`) values.
- **`BR-CO-15`:** `GrandTotalAmount` (`BT-112`) must equal `TaxBasisTotalAmount` (`BT-109`) + `TaxTotalAmount` (`BT-110`).
- [ ] Round every line net total (`BT-131`) to 2 decimal places (`ROUND_HALF_UP`) **before** summing into `BT-106`.
- [ ] Compute VAT (`BT-117`) per tax category from the summed taxable base (`BT-116`), never by summing per-line VAT estimates.

```xml
<!-- Fails BR-CO-10: lines sum to 100.00 + 100.01 = 200.01, header reports 200.00 -->
<ram:SpecifiedTradeSettlementHeaderMonetarySummation>
  <ram:LineTotalAmount>200.00</ram:LineTotalAmount>
  <ram:TaxBasisTotalAmount>200.00</ram:TaxBasisTotalAmount>
  <ram:TaxTotalAmount currencyID="EUR">38.00</ram:TaxTotalAmount>
  <ram:GrandTotalAmount>238.00</ram:GrandTotalAmount>
</ram:SpecifiedTradeSettlementHeaderMonetarySummation>

<!-- Passes BR-CO-10 & BR-CO-15: derived strictly from rounded line sums -->
<ram:SpecifiedTradeSettlementHeaderMonetarySummation>
  <ram:LineTotalAmount>200.01</ram:LineTotalAmount>
  <ram:TaxBasisTotalAmount>200.01</ram:TaxBasisTotalAmount>
  <ram:TaxTotalAmount currencyID="EUR">38.00</ram:TaxTotalAmount>
  <ram:GrandTotalAmount>238.01</ram:GrandTotalAmount>
</ram:SpecifiedTradeSettlementHeaderMonetarySummation>
```

### `BR-DE-1`, `BR-DE-23` & `BR-CO-25`: Payment Means & Due Date
- [ ] Include `BG-16` (`SpecifiedTradeSettlementPaymentMeans`) with a valid UNTDID 4461 code (`58` for SEPA credit transfer, `30` for standard credit transfer, `59` for SEPA direct debit).
- [ ] When `BT-81` is `58` or `30`, provide `BT-84` (`PayeePartyCreditorFinancialAccount/IBANID`) to pass `BR-DE-23`.
- [ ] When `DuePayableAmount` (`BT-115`) > `0`, supply either `BT-9` (Due Date) or `BT-20` (Payment Terms text) to satisfy `BR-CO-25`.

### `BR-S-08` & `PEPPOL-EN16931-R008`: Tax Base & Empty XML Elements
- [ ] **`BR-S-08`:** Verify `ApplicableTradeTax/BasisAmount` (`BT-116`) for standard VAT (`S`) equals `sum(line BT-131 with category S) - header allowances + header charges`.
- [ ] **`PEPPOL-EN16931-R008`:** Never serialize empty tags (`<ram:Note/>` or `<cbc:StreetName></cbc:StreetName>`). Strip optional elements from the XML AST when their string value is empty.

---

## 3. Trojanisches ZUGFeRD: PDF vs. XML Mismatch Check

Under German tax guidance (BMF Schreiben Oct 15, 2024 / § 14 UStG), for hybrid ZUGFeRD / Factur-X invoices, **only the embedded structured XML is the legally binding invoice**. The rendered PDF page is a visual representation only.

"Trojanisches ZUGFeRD" occurs when a defective template or a tampered invoice displays one amount or IBAN in the PDF layer while embedding a different amount, IBAN, or VAT rate inside `factur-x.xml`.

**Verification checklist before booking or paying a ZUGFeRD PDF:**
- [ ] Extract the embedded XML locally (`pdfdetach -list invoice.pdf` and `pdfdetach -save 1 invoice.pdf` via `poppler-utils`).
- [ ] Confirm the attachment filename is valid (`factur-x.xml` for ZUGFeRD 2.1+ / Factur-X, `zugferd-invoice.xml` for 1.0/2.0).
- [ ] Diff **four critical fields** between the visible PDF and the XML nodes:
  1. Invoice ID: `<ram:ExchangedDocument><ram:ID>`
  2. Grand Total: `<ram:GrandTotalAmount>` (`BT-112`)
  3. Payable Amount: `<ram:DuePayableAmount>` (`BT-115`)
  4. Payee IBAN: `<ram:PayeePartyCreditorFinancialAccount><ram:IBANID>` (`BT-84`)

---

## 4. DATEV Unternehmen online & `EXTF CP1252` Quirks

Even KoSIT-valid XML or ZUGFeRD PDFs routinely fail inside **DATEV Unternehmen online** or **DATEV Kanzlei-Rechnungswesen** because of container and legacy encoding rules:

### ZUGFeRD PDF/A-3 Container Rules
- [ ] PDF conformance must be **PDF/A-3b** (not plain PDF 1.7 or PDF/A-1b, which forbids embedded XML files).
- [ ] The embedded XML stream must declare a valid `/AFRelationship` key (`/Alternative`, `/Data`, or `/Source`) in the PDF catalog `/AF` array.
- [ ] Do not run lossy PDF compression or "Print to PDF" on a ZUGFeRD document; both strip the embedded XML attachment silently.

### `DATEV EXTF` CSV Export (`CP1252` Encoding)
If your e-invoicing pipeline generates `EXTF_*.csv` booking batches alongside XML invoices:
- [ ] **Encoding must be `Windows-1252` (`CP1252`), not UTF-8.** Feeding UTF-8 into DATEV turns `GmbH & Co. KG / Müller` into `MÃ¼ller` or breaks header parsing on line 1 (`EXTF;700;21;Buchungsstapel;...`).
- [ ] Use `;` as delimiter, German decimal commas (`119,00` instead of `119.00`), and `CRLF` (`\r\n`) line endings.
- [ ] Check non-CP1252 characters (e.g., Eastern European diacritics from cross-border vendor names) before writing the file:
  ```bash
  iconv -f UTF-8 -t CP1252//TRANSLIT export_utf8.csv > EXTF_Buchungsstapel.csv
  ```

---

## 5. Art. 28 DSGVO (GDPR) Privacy Boundary

B2B invoices contain personal and commercially sensitive data: sole-proprietor full names, addresses, `USt-IdNr.`, IBANs, contract terms, and line-item pricing.

Uploading live customer invoices to third-party cloud SaaS validators triggers **Art. 28 DSGVO** (commissioned data processing) and requires a signed **AVV (Auftragsverarbeitungsvertrag / DPA)**.

**Zero-upload validation checklist:**
- [ ] Never test production invoices on cloud validators that transmit the file via `POST` without a signed AVV.
- [ ] Prefer local CLI validators (KoSIT Validator JAR offline) or pure client-side WebAssembly/JS validators running in browser memory.
- [ ] Verify zero egress before loading real customer data: open DevTools (`F12 -> Network`), toggle **Offline**, and confirm validation still completes with `0 B` transferred.

---

## Run a Zero-Upload Check Now

Validate `XRechnung` (UBL/CII), `ZUGFeRD` PDF/A-3 attachments, `BR-DE-15` / `BR-CO-15` rules, and PDF-vs-XML mismatches directly in your browser without sending data off your machine:

**[https://audit.intellifin.org/en16931](https://audit.intellifin.org/en16931/?utm_source=github&utm_medium=checklist)**

Contributions (new DATEV quirks, ERP-specific rounding fixes, or XPath test cases) are welcome via PR.
