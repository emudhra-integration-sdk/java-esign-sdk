# eSign Java SDK - Integration Guide

A Java SDK for eMudhra's Aadhaar-based and PAN-based eSign service. Implements **two-phase remote digital signing** where PDFs are pre-signed locally, sent to eMudhra's eSign gateway for user authentication, and then the returned signature is injected back into the PDF.

## Table of Contents

- [What's New in 5.14](#whats-new-in-514)
- [What's New in 5.13](#whats-new-in-513)
- [What's New in 5.12](#whats-new-in-512)
- [What's New in 5.11](#whats-new-in-511)
- [What's New in 5.10](#whats-new-in-510)
- [What's New in 5.9](#whats-new-in-59)
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Signing Flows](#signing-flows)
  - [Aadhaar Signing (V2 API)](#aadhaar-signing-v2-api)
  - [PAN Signing (V3 API)](#pan-signing-v3-api)
  - [Encrypted Aadhaar Flow](#encrypted-aadhaar-flow)
- [Customising the Aadhaar Page (custUI)](#customising-the-aadhaar-page-custui)
- [Signature Appearance Types](#signature-appearance-types)
- [Page Selection and Coordinates](#page-selection-and-coordinates)
- [Multi-Document Signing](#multi-document-signing)
- [Hash-Based Signing](#hash-based-signing)
- [eMandate XML Signing](#emandate-xml-signing) — **NEW**
- [Aadhaar Appearance Patching](#aadhaar-appearance-patching)
- [Customising the Aadhaar Appearance](#customising-the-aadhaar-appearance--latest) — **LATEST**
- [Signer Certificate Details](#signer-certificate-details--latest) — **LATEST**
- [Verifying a Signature](#verifying-a-signature--latest) — **LATEST**
- [Signature Content Position](#signature-content-position)
- [API Reference](#api-reference)
  - [Constructors](#constructors)
  - [Methods](#methods)
  - [eSignInputBuilder](#esigninputbuilder)
  - [eSignServiceReturn](#esignservicereturn)
  - [ReturnDocument](#returndocument)
  - [Enums](#enums)
- [Error Codes](#error-codes)
- [Logging](#logging)
- [Building from Source](#building-from-source)

---

## What's New in 5.14

| Change | Where |
|---|---|
| **Long appearance text is no longer cut off** — when the text does not fit the signature box at 4 pt, the font now keeps shrinking to the largest size that fits (down to 1 pt), as versions before 5.7 did. Before, the font stopped at 4 pt and the lines that did not fit were dropped, so long remarks ended mid-sentence, most often with `setTickRequired(true)`, which keeps the top 30% of the box free for the validity header. Text with Windows line breaks (`\r\n`) no longer draws a stray character at the end of each line | [Auto-fit font sizing](#auto-fit-font-sizing) |

Upgrading from 5.13 requires no code changes. Text that fits at 4 pt or larger is drawn exactly
as before.

---

## What's New in 5.13

| Change | Where |
|---|---|
| **Content search lands on the found text in Hindi and ligature PDFs** — the signature box now sits on the searched text when the page has glyphs that stand for more or fewer than one character: Hindi/Devanagari conjuncts (प्र is one glyph but three characters), ligatures such as *fi*, *ti*, *ff* in PDFs made by Word or printed from a browser, and glyphs with no text. Before, the box drifted further down the page after each such glyph (for example onto a later signature row), and some searches failed with `IndexOutOfBoundsException` | [ContentSearch Mode](#contentsearch-mode) |

Upgrading from 5.12 requires no code changes. PDFs without such glyphs get exactly the same
coordinates as before.

---

## What's New in 5.12

| Change | Where |
|---|---|
| **Patched Aadhaar signatures stay valid in Acrobat 26.003** — the post-signing patch no longer rewrites the signed signature field (Acrobat 26.003.22075 reports that as *"INVALID — the document has been altered or corrupted"*). The signer block is now added as a separate locked annotation over the box, so Acrobat reports *"Signature is VALID … subsequent changes"* | [Aadhaar Appearance Patching](#aadhaar-appearance-patching) |

Upgrading from 5.11 requires no code changes. Documents patched by 5.11 and earlier show as
invalid in Acrobat 26.003.22075 and later; they cannot be repaired and must be signed again.

---

## What's New in 5.11

| Change | Where |
|---|---|
| **eMandate XML signing** — `eSign.InputType.EMANDATE` with `eSignInputBuilder.setDocXml()` signs an NPCI pain.009.001.04 mandate; `ReturnDocument.getSignedXML()` returns it with the `SplmtryData/Envlp/Cnts/esign` block, byte-for-byte the same as the .NET SDK's output. Unusable mandates are rejected before the user authenticates (`ESS-116`) | [eMandate XML Signing](#emandate-xml-signing) |
| **Border on the patched appearance** — `AadhaarSignatureAppearance.setBorderRequired(true)` keeps the signature box, which the post-signing patch used to drop | [Customising the Aadhaar Appearance](#customising-the-aadhaar-appearance--latest) |

Upgrading from 5.10 requires no code changes; both are additions. Temp files from 5.10 are
still readable, so a rolling deployment mid-transaction is safe for PDF and hash signing.

---

## What's New in 5.10

| Change | Where |
|---|---|
| **Co-signing fix** — a new signature no longer restyles the signature blocks of earlier signers. Each block keeps the name and Aadhaar of the certificate that signed it | [Aadhaar Appearance Patching](#aadhaar-appearance-patching) |

Documents already co-signed under 5.5 to 5.9 cannot be repaired — the earlier block was
overwritten in a past revision — and must be signed again.

---

## What's New in 5.9

| Change | Where |
|---|---|
| **Signature verification** — verify the returned PKCS#7 against the hash that was sent, read the signer certificate, and check revocation over OCSP with a CRL fallback | [Verifying a Signature](#verifying-a-signature--latest) |
| **Signature text no longer clipped** — long lines word-wrap before the font shrinks, and the viewer's validity tick no longer overprints the first line | [Auto-fit font sizing](#auto-fit-font-sizing) |
| **Fractional page coordinates** — `PageLevel` coordinates accept PDF points such as `613.91`, which the renderer already understood but the parser rejected | [PageLevel Mode](#pagelevel-mode) |
| **`getEncryptedPath()` works without a viewer licence** — the key derives from the ASPID alone, so every constructor sets it | [`getEncryptedPath()`](#getencryptedpath---encrypt-a-file-path) |
| **Lower pre-sign memory** — the pre-signed PDF is streamed to the temp file as raw bytes instead of four layers of Base64 | internal; no API change |

Upgrading from 5.8 requires no code changes. Temp files written by older versions
are still readable, so a rolling deployment mid-transaction is safe.

---

## Overview

The signing process works in two phases:

```
Phase 1: getGatewayParameter()
  Your App --> SDK (pre-sign PDF, compute hash) --> eSign Gateway --> Returns redirect URL

Phase 2: User Authentication + getSigedDocument()
  User --> eMudhra Portal (OTP/Fingerprint/IRIS/Face) --> Your Callback URL --> SDK (inject signature + patch appearance)
```

1. **Phase 1** - Your application sends the PDF to the SDK. The SDK creates a signature placeholder, computes a SHA-256 hash, builds an XML request, signs it with your PFX certificate, and POSTs to the eSign gateway. You get back a gateway parameter to redirect the user.

2. **Phase 2** - The user authenticates on eMudhra's portal. eMudhra sends the PKCS7 signature back to your callback URL. You pass it to the SDK, which injects the signature into the pre-signed PDF and returns the signed document as Base64.

> **New in this release:** The SDK now includes optional Aadhaar appearance patching. When enabled via `setShowAadhaarOnSignature(true)` on the builder, the visual appearance of every signature field is automatically updated after signing to display the signer's name and masked Aadhaar number (e.g. `**** **** 1234`) extracted from the gateway-returned `UserX509Certificate`. The patch auto-fits the font size so text always stays within the signature box. By default this feature is off and the standard iText appearance is preserved.

---

## Prerequisites

- **Java 8** or higher
- **eSignASPLibrary5_14.jar** (the SDK JAR from `dist/`)
- **All dependency JARs** from the `lib/` folder:
  - batik-all-1.13.jar
  - commons-io-2.4.jar
  - xmlsec-2.3.0.jar
  - woodstox-core-5.2.1.jar
  - stax2-api-4.2.jar
  - slf4j-api-1.7.32.jar
  - slf4j-simple-1.7.32.jar
  - org.w3c.dom.svg-1.1.0.jar
  - xmlgraphics-commons-2.4.jar
- **PFX certificate file** (.pfx) provided by eMudhra for XML signing
- **ASP ID** (Application Service Provider ID) from eMudhra
- **eSign URLs** (v1 and v2 gateway endpoints) from eMudhra

---

## Quick Start

Minimal end-to-end Aadhaar signing example:

```java
import com.emudhra.esign.*;
import java.io.File;
import java.nio.file.Files;
import java.util.ArrayList;

// 1. Initialize the SDK
eSign esignObj = new eSign(
    "YOUR_ASP_ID",
    "https://esigngateway.emudhra.com/eSignRequest",   // eSign URL v1
    "https://esigngateway.emudhra.com/v2/eSignRequest", // eSign URL v2
    "/path/to/certificate.pfx",
    "pfxPassword",
    "pfxAlias",
    21000  // SignatureContents size
);

// 2. Prepare the PDF as Base64
byte[] pdfBytes = Files.readAllBytes(new File("/path/to/document.pdf").toPath());
String pdfBase64 = java.util.Base64.getEncoder().encodeToString(pdfBytes);

// 3. Build the signing input
eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Contract Agreement")
    .setDocURL("https://yourapp.com/docs/contract.pdf")
    .setSignedBy("John Doe")
    .setLocation("Bangalore")
    .setReason("Agreement Signing")
    .setAppearanceType(eSign.AppearanceType.StandardSignature)
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .setBorderRequired(true)
    .build();

ArrayList<eSignInput> inputs = new ArrayList<>();
inputs.add(input);

// 4. Phase 1: Get the gateway parameter (Aadhaar uses V2)
eSignServiceReturn result = esignObj.getGatewayParameter(
    inputs,
    "",                                  // signerID (not used for Aadhaar/V2; for PAN/V3 it autofills username on authenticator page)
    "TXN-" + System.currentTimeMillis(), // transaction ID (< 50 chars)
    "https://yourapp.com/esign/callback", // response URL (eMudhra POSTs back here)
    "https://yourapp.com/esign/redirect", // redirect URL
    "/tmp/esign",                   // temp folder for pre-signed files
    eSign.eSignAPIVersion.V2,       // V2 for Aadhaar signing
    eSign.AuthMode.OTP              // authentication mode
);

if (result.getStatus() == 1) {
    String gatewayParam = result.getGatewayParameter();
    String tempFilePath = result.getPreSignedTempFile();
    // Store tempFilePath in session - you'll need it in Phase 2

    // 5. Redirect user to eMudhra's authentication page
    // Form POST: txnref=gatewayParam to https://authenticate.sandbox.emudhra.com/AadhaareSign.jsp
}

// 6. Phase 2: In your callback handler, after eMudhra POSTs back
//    eMudhra sends: txnref (transaction ref) and XML (response XML)
String eSignResponseXML = request.getParameter("XML");

eSignServiceReturn signResult = esignObj.getSigedDocument(
    eSignResponseXML,
    tempFilePath  // the pre-signed temp file path from Phase 1
);

if (signResult.getStatus() == 1) {
    for (ReturnDocument doc : signResult.getReturnDocuments()) {
        String signedPdfBase64 = doc.getSignedDocument();
        // Decode and save: byte[] signedPdf = Base64.decode(signedPdfBase64);
    }
}
```

---

## Signing Flows

### Aadhaar Signing (V2 API)

Uses Aadhaar-based authentication. The user is redirected to eMudhra's eSign gateway where they enter their Aadhaar number and authenticate using OTP, Fingerprint, or IRIS.

> **Document limit:** Only **one document** is permitted per transaction for Aadhaar-based signing (V2). This is a gateway-level restriction. After the user clicks **"Perform eSign"**, eMudhra POSTs the signed response back to your `responseUrl` and the user is redirected to your `redirectUrl`.

#### Gateway Authentication Screens

**OTP Authentication** — The user enters their Aadhaar number, receives an OTP on their linked mobile, and clicks "Perform eSign":

<img src="images/AadhaarAuthenticator_OTP.png" alt="Aadhaar OTP Authentication" width="700">

**Fingerprint Authentication** — The user enters their Aadhaar number and selects a biometric device to capture their fingerprint:

<img src="images/AadhaarAuthenticator_Fingerprint.png" alt="Aadhaar Fingerprint Authentication" width="700">

**IRIS Authentication** — The user enters their Aadhaar number and selects an IRIS scanner device:

<img src="images/AadhaarAuthenticator_IRIS.png" alt="Aadhaar IRIS Authentication" width="700">

**Step 1: Initialize**

```java
eSign esignObj = new eSign(
    "YOUR_ASP_ID",
    "https://esigngateway.emudhra.com/eSignRequest",
    "https://esigngateway.emudhra.com/v2/eSignRequest",
    "/path/to/certificate.pfx", "pfxPassword", "pfxAlias", 21000
);
```

**Step 2: Build input and get gateway parameter**

```java
// Build eSignInput (see Signature Appearance Types section for details)
ArrayList<eSignInput> inputs = new ArrayList<>();
inputs.add(input);

eSignServiceReturn result = esignObj.getGatewayParameter(
    inputs, "", transactionID,                         // signerID not used for Aadhaar/V2 (used in PAN/V3 to autofill username)
    "https://yourapp.com/esign/aadhaar-callback",      // responseUrl (eMudhra POSTs back here)
    "https://yourapp.com/esign/redirect",              // redirectUrl
    "/tmp/esign",
    eSign.eSignAPIVersion.V2,                          // V2 for Aadhaar signing
    eSign.AuthMode.OTP
);

// Store for Phase 2
String gatewayParam = result.getGatewayParameter();
String tempFile = result.getPreSignedTempFile();
```

**Step 3: Redirect user to eMudhra**

Submit an HTML form POST to eMudhra's Aadhaar eSign page:

```html
<form method="POST" action="https://authenticate.sandbox.emudhra.com/AadhaareSign.jsp">
    <input type="hidden" name="txnref" value="${gatewayParam}" />
    <input type="submit" value="Sign with Aadhaar" />
</form>
```

**Step 4: Handle callback**

eMudhra POSTs to your `responseUrl` with form parameters `txnref` and `XML`:

```java
// In your callback endpoint handler
String responseXML = request.getParameter("XML");

eSignServiceReturn signResult = esignObj.getSigedDocument(responseXML, tempFile);

if (signResult.getStatus() == 1) {
    for (ReturnDocument doc : signResult.getReturnDocuments()) {
        String signedPdfBase64 = doc.getSignedDocument();
        // Save or process the signed PDF
    }
}
```

---

### PAN Signing (V3 API)

Uses PAN-based authentication. The user is redirected to eMudhra's eSign gateway where they can authenticate using their Username, Mobile number, or PAN. The user enters their credentials and OTP (SMS OTP or T-OTP), then clicks **"Perform eSign"**. After authentication, eMudhra redirects the user back to your `redirectUrl` with the result as a query parameter. If `signerID` is passed in `getGatewayParameter()`, it will be used to autofill the username on the eSign authenticator page.

#### Gateway Authentication Screen

**PAN-based Authentication** — The user can authenticate using Username, Mobile, or PAN along with PIN and OTP:

<img src="images/PANBasedSigningAuthenticator.png" alt="PAN Based Signing Authentication" width="700">

**Steps 1-2: Same as Aadhaar, but use V3**

```java
eSignServiceReturn result = esignObj.getGatewayParameter(
    inputs, signerID, transactionID,                 // signerID autofills username on eSign authenticator page
    "",                                              // responseUrl (not used for PAN)
    "https://yourapp.com/esign/pan-callback",        // redirectUrl (eMudhra redirects here)
    "/tmp/esign",
    eSign.eSignAPIVersion.V3,                        // V3 for PAN signing
    eSign.AuthMode.OTP
);
```

**Step 3: Redirect user to eMudhra**

```html
<form method="POST" action="https://authenticate.sandbox.emudhra.com/index.jsp">
    <input type="hidden" name="txnref" value="${gatewayParam}" />
    <input type="submit" value="Sign with PAN" />
</form>
```

**Step 4: Handle redirect callback**

eMudhra redirects the user to your `redirectUrl` with query parameter `txnref` (Base64 encoded):

```java
// In your redirect callback handler
String txnrefBase64 = request.getParameter("txnref");
String decoded = new String(java.util.Base64.getDecoder().decode(txnrefBase64));
// decoded format: "transactionID|responseCode"
String[] parts = decoded.split("\\|");
String txn = parts[0];
String resCode = parts[1];
```

**Step 5: Get status and signed document**

```java
eSignServiceReturn statusResult = esignObj.getStatus(txn);

if (statusResult.getStatus() == 1) {
    String responseXML = statusResult.getResponseXML();
    String tempFile = "/tmp/esign/" + txn + ".sig";

    eSignServiceReturn signResult = esignObj.getSigedDocument(responseXML, tempFile);

    if (signResult.getStatus() == 1) {
        for (ReturnDocument doc : signResult.getReturnDocuments()) {
            String signedPdfBase64 = doc.getSignedDocument();
        }
    }
}
```

---

## Encrypted Aadhaar Flow

The **Encrypted Aadhaar Flow** is a variation of the standard Aadhaar signing flow where the signer's 12-digit Aadhaar number is encrypted by the SDK (using the UIDAI public key) and sent to the gateway pre-filled — the user does **not** need to type their Aadhaar on the gateway page.

### When to use

Use this flow when your application already has the user's verified Aadhaar number (for example, from a prior KYC step) and you want to pass it directly to the gateway, so the user only needs to authenticate with OTP/Fingerprint/IRIS rather than also entering their Aadhaar number.

### How it differs from standard Aadhaar flow

| | Standard Aadhaar Flow | Encrypted Aadhaar Flow |
|---|---|---|
| User enters Aadhaar on gateway? | Yes | No — pre-filled by SDK |
| API call in Phase 1? | Yes — SDK calls eSign gateway | **No** — SDK builds wrapper XML locally |
| `gatewayParameter` content | Response code from gateway | URL-encoded `<eSignXML>` wrapper |
| Documents per transaction | **1 only** | **1 only** |
| API version | V2 | V2 |

### Prerequisites

- **UIDAI public key certificate** (`.cer` file or its Base64 encoding) — provided by eMudhra or obtained from UIDAI. This is the RSA public key used to encrypt the Aadhaar number.
- The **signer's 12-digit Aadhaar number** must be available in your application at the time of calling `getGatewayParameter`.

### Output — Gateway Parameter Format

Instead of making an API call, `getGatewayParameter` returns the `gatewayParameter` as a **URL-encoded XML wrapper**:

```xml
<eSignXML>
  <EncryptedAadhaar txn="your-transaction-id">
    Base64(RSA/ECB/PKCS1-encrypted Aadhaar bytes)
  </EncryptedAadhaar>
  <Base64eSignXML>
    Base64(PFX-signed eSign request XML)
  </Base64eSignXML>
</eSignXML>
```

This wrapper is URL-encoded and set as `result.getGatewayParameter()`. It must be sent to the gateway as a form field named **`XML`** — not `txnref` as used in the standard Aadhaar/PAN flows.

### Phase 1: Build input and get gateway parameter

```java
import com.emudhra.esign.*;
import java.io.File;
import java.nio.file.Files;
import java.util.ArrayList;

// 1. Initialize the SDK (same as always)
eSign esignObj = new eSign(
    "YOUR_ASP_ID",
    "https://esigngateway.emudhra.com/eSignRequest",
    "https://esigngateway.emudhra.com/v2/eSignRequest",
    "/path/to/certificate.pfx", "pfxPassword", "pfxAlias", 21000
);

// 2. Configure the encrypted Aadhaar details
EncryptedAadhaarConfig aadhaarConfig = new EncryptedAadhaarConfig();
aadhaarConfig.setAadhaarNumber("123456789012");        // 12-digit Aadhaar, digits only
aadhaarConfig.setCerFilePath("/path/to/uidai-public.cer"); // path to UIDAI public key CER

// Alternatively, supply the CER as Base64 (e.g. loaded from a database or config):
// aadhaarConfig.setCerBase64(base64EncodedCerBytes);

// 3. Build the signing input
String pdfBase64 = java.util.Base64.getEncoder().encodeToString(
    Files.readAllBytes(new File("/path/to/document.pdf").toPath())
);

eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Loan Agreement")
    .setDocURL("https://yourapp.com/docs/agreement.pdf")
    .setSignedBy("Ravi Kumar")
    .setLocation("Bangalore")
    .setReason("Agreement Signing")
    .setAppearanceType(eSign.AppearanceType.StandardSignature)
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .setEncryptedAadhaarFlowEnabled(true)   // explicitly opt in to encrypted Aadhaar flow
    .setEncryptedAadhaarConfig(aadhaarConfig)
    .build();

ArrayList<eSignInput> inputs = new ArrayList<>();
inputs.add(input);  // only 1 document allowed per transaction in this flow

// 4. Call getGatewayParameter — no HTTP call is made; SDK builds wrapper XML locally
eSignServiceReturn result = esignObj.getGatewayParameter(
    inputs,
    "",                                     // signerID (not used in V2/Aadhaar)
    "TXN-" + System.currentTimeMillis(),    // unique transaction ID (< 50 chars)
    "https://yourapp.com/esign/callback",   // responseUrl (eMudhra POSTs here after signing)
    "https://yourapp.com/esign/redirect",   // redirectUrl
    "/tmp/esign",                           // temp folder
    eSign.eSignAPIVersion.V2,              // must be V2 for Aadhaar
    eSign.AuthMode.OTP
);

if (result.getStatus() == 1) {
    String gatewayParam = result.getGatewayParameter(); // URL-encoded <eSignXML> wrapper
    String tempFilePath = result.getPreSignedTempFile(); // save in session for Phase 2
}
```

### Phase 2: Send to gateway

The `gatewayParameter` returned from the SDK must be sent to the eMudhra gateway as a form field named **`XML`**. There are two ways to do this:

---

**Option A — HTML Form POST (recommended)**

The browser submits the form directly to the gateway URL. The user is taken to the authentication page with Aadhaar pre-filled:

```html
<form id="esignForm" name="esignForm"
      action="https://authenticate.sandbox.emudhra.com/AadhaareSign.jsp"
      method="POST">
    <input type="hidden" id="XML" name="XML" value="${gatewayParam}" />
    <input type="submit" value="Sign with Aadhaar" />
</form>
```

Auto-submit via JavaScript:
```html
<script>document.getElementById("esignForm").submit();</script>
```

---

**Option B — URL redirect (GET)**

Append the `gatewayParameter` as the `XML` query parameter in the redirect URL:

```
https://authenticate.sandbox.emudhra.com/AadhaareSign.jsp?XML=<gatewayParam>
```

Java example:
```java
String redirectUrl = "https://authenticate.sandbox.emudhra.com/AadhaareSign.jsp"
    + "?XML=" + result.getGatewayParameter(); // already URL-encoded by the SDK
response.sendRedirect(redirectUrl);
```

> **Note:** The `gatewayParameter` is already URL-encoded by the SDK, so no additional encoding is needed for Option B.

To brand this page — header and button colour, your logo, the signer's last four
Aadhaar digits — add a `custUI` parameter beside `XML`. See
[Customising the Aadhaar Page (custUI)](#customising-the-aadhaar-page-custui).

---

The user will see the authentication page with Aadhaar pre-filled and only needs to complete OTP / Fingerprint / IRIS authentication.

### Phase 2: Handle callback and get signed document

The callback handling is **identical** to the standard Aadhaar flow. eMudhra POSTs the signed response to your `responseUrl`:

```java
// In your callback endpoint handler
String responseXML = request.getParameter("XML");

eSignServiceReturn signResult = esignObj.getSigedDocument(
    responseXML,
    tempFilePath   // retrieved from session (stored in Phase 1)
);

if (signResult.getStatus() == 1) {
    ReturnDocument doc = signResult.getReturnDocuments().get(0);
    if (doc.getStatus() == 1) {
        String signedPdfBase64 = doc.getSignedDocument();
        byte[] signedPdf = org.emcastle.util.encoders.Base64.decode(signedPdfBase64);
        // save or stream the signed PDF
    }
} else {
    String errorCode    = signResult.getErrorCode();
    String errorMessage = signResult.getErrorMessage();
}
```

### Validation and error codes

The SDK validates your inputs before building the wrapper XML:

| Error Code | Condition | Fix |
|---|---|---|
| `ESS-130` | Aadhaar number is not exactly 12 digits, contains spaces or non-digit characters | Pass a 12-digit string with digits only |
| `ESS-131` | CER file cannot be read, is not a valid X.509 certificate, or the key is not RSA | Verify the CER file path/content; ensure it is the UIDAI RSA public key |
| `ESS-132` | Encryption failed at runtime (e.g., key size mismatch, unsupported provider) | Check the CER file is the correct UIDAI public key |

### Important notes

- Only **one document** is permitted per transaction for all Aadhaar-based signing (both standard and encrypted). This is a gateway-level restriction for V2/Aadhaar.
- Must use **V2 API** (`eSign.eSignAPIVersion.V2`). The encrypted Aadhaar flow is not supported with V3/PAN.
- Both `setEncryptedAadhaarFlowEnabled(true)` **and** `setEncryptedAadhaarConfig(...)` must be set. Setting only the config without enabling the flag leaves the SDK in the standard flow.
- The Aadhaar number is encrypted using **RSA/ECB/PKCS1Padding** with the UIDAI-provided X.509 certificate's public key — the same algorithm used by the UIDAI decryption service.
- The `getPreSignedTempFile()` path must still be persisted in your session and passed to `getSigedDocument()` in Phase 2, exactly as in the standard flow.

---

## Customising the Aadhaar Page (custUI)

`custUI` controls the eMudhra Aadhaar authentication page — the page the signer lands
on after you post the `gatewayParameter`. It brands the page, and it can also restrict
*which* Aadhaar is allowed to complete the signing. You send a small JSON object,
Base64 encoded, alongside the `XML` field.

> **This is a gateway parameter, not an SDK feature.** The SDK neither builds nor
> validates it, and there is no builder method for it. You add it yourself to the same
> form post or redirect that carries `XML`. It applies to the Aadhaar (V2) page.

### The JSON

```json
{
  "userAadhaarLast4Digit": "1234",
  "buttonColour": "#f76618",
  "headerColour": "#0171c9",
  "logoURL": "https://cdn.example.com/brand/logo.png"
}
```

| Key | Purpose | Accepted | Default when rejected |
|---|---|---|---|
| `userAadhaarLast4Digit` | Binds the session to one Aadhaar: the gateway checks the number the signer enters against these digits and **stops the signing on mismatch** | Exactly 4 characters, all digits | blank — no check is applied |
| `buttonColour` | Primary button colour | 3- or 6-digit hex, e.g. `#f76618`, `f76618`, `#f00` | `#f76618` |
| `headerColour` | Page header colour | same as above | `#0171c9` |
| `logoURL` | Your logo, fetched by the signer's browser | Must begin `http://` or `https://` | logo not shown |

Every field is optional. Send only the ones you want to change. The three colour and
logo fields are cosmetic; `userAadhaarLast4Digit` is not — see below.

### Binding the session to one Aadhaar

`userAadhaarLast4Digit` is the only field that changes *behaviour* rather than appearance.
Send four valid digits and the gateway compares them against the Aadhaar the signer types
on the page; if the two do not match, **the signing is stopped**. Use it whenever you
already know which Aadhaar holder is meant to sign — it stops a link intended for one
signer being completed by somebody else.

Omit the field and the page accepts any Aadhaar, exactly as before.

> **A malformed value turns the check off, silently.** The digits are validated before
> use, and anything that is not exactly four digits is replaced with a blank — which
> means no comparison is performed, signing proceeds unrestricted, and nothing is
> reported. If you depend on this as a control, assert that your value is four digits
> in your own code before you encode it; do not assume the gateway will tell you.

### Sending it

Base64-encode the JSON, then add it as a second parameter next to `XML`.

```java
String custUiJson = "{"
        + "\"userAadhaarLast4Digit\":\"1234\","
        + "\"buttonColour\":\"#f76618\","
        + "\"headerColour\":\"#0171c9\","
        + "\"logoURL\":\"https://cdn.example.com/brand/logo.png\""
        + "}";

String custUI = Base64.getEncoder()
        .encodeToString(custUiJson.getBytes(StandardCharsets.UTF_8));
```

**Option A — form POST** (the browser handles encoding):

```html
<form id="esignForm" action="https://authenticate.sandbox.emudhra.com/AadhaareSign.jsp"
      method="POST">
    <input type="hidden" name="XML"    value="${gatewayParam}" />
    <input type="hidden" name="custUI" value="${custUI}" />
</form>
```

**Option B — URL redirect.** Base64 contains `+`, `/` and `=`, which are not safe in a
query string, so URL-encode `custUI` yourself. (`XML` is already encoded by the SDK;
`custUI` is not, because the SDK never sees it.)

```java
String redirectUrl = gatewayUrl
        + "?XML=" + result.getGatewayParameter()
        + "&custUI=" + URLEncoder.encode(custUI, "UTF-8");
```

### Things that will catch you out

- **Send the `#` on 3-digit hex.** A `#` is added automatically only when the value is
  *exactly six characters*, so `f76618` becomes `#f76618` — but `f00` is left as-is,
  fails validation, and silently reverts to the default. `#f00` works. Sending the `#`
  every time is the safe habit.
- **The colour keys are British spelling** — `buttonColour` and `headerColour`, while
  `logoURL` and `userAadhaarLast4Digit` are not. A misspelled key is simply ignored.
- **Bad input never fails loudly.** An invalid colour, a malformed logo URL, or JSON
  that will not parse at all are absorbed: the page falls back to the orange button,
  blue header and no logo, and signing proceeds. If your branding "did not apply",
  there is no error to find — check the encoding and the key spelling first. The same
  leniency is what makes a malformed `userAadhaarLast4Digit` dangerous: it does not
  reject the request, it just stops enforcing the Aadhaar match.
- **`logoURL` is only checked for its scheme.** Anything starting `http://` or
  `https://` is accepted, so a typo or an unreachable host still passes validation and
  renders as a broken image. The signer's browser fetches it directly, so it must be
  publicly reachable and served over HTTPS to avoid mixed-content warnings.
- **`userAadhaarLast4Digit` must be exactly four digits.** Five characters, a space, or
  a masked form like `**1234` is dropped — and dropping it disables the Aadhaar match,
  so the restriction you thought you had applied is simply not there.

---

## Signature Appearance Types

The SDK supports 6 different signature appearance styles.

### 1. StandardSignature

Displays signer name, reason, location, and timestamp.

```java
eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Document Info")
    .setDocURL("https://example.com/doc.pdf")
    .setAppearanceType(eSign.AppearanceType.StandardSignature)
    .setSignedBy("John Doe")
    .setLocation("Bangalore")
    .setReason("Approval")
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .setBorderRequired(true)
    .build();
```

### 2. SignatureImage

Uses a custom image (e.g., a scanned handwritten signature) as the signature appearance.

```java
byte[] imageBytes = Files.readAllBytes(new File("/path/to/signature.png").toPath());
String imageBase64 = java.util.Base64.getEncoder().encodeToString(imageBytes);

eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Document Info")
    .setDocURL("https://example.com/doc.pdf")
    .setAppearanceType(eSign.AppearanceType.SignatureImage)
    .setSignatureImage(imageBase64)
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .build();
```

### 3. OneLiner

A single line of custom text as the signature appearance.

```java
eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Document Info")
    .setDocURL("https://example.com/doc.pdf")
    .setAppearanceType(eSign.AppearanceType.OneLiner)
    .setOneLiner("Digitally signed by John Doe on 2025-01-15")
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .build();
```

### 4. advanceSignature

Advanced layout with a background image/SVG and text on both sides.

```java
AdvanceSignature advSig = new AdvanceSignature();
advSig.setImageType(Enums.ImageType.SVG);  // or Enums.ImageType.Other for PNG/JPG
advSig.setImagebase64(svgOrImageBase64);
advSig.setLeftSideText("Left side text");
advSig.setRightSideText("Right side text");

eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Document Info")
    .setDocURL("https://example.com/doc.pdf")
    .setAppearanceType(eSign.AppearanceType.advanceSignature)
    .setAdvanceSignature(advSig)
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .build();
```

### 5. ColoredGraphic

Signature with colored left and right borders (RGB values).

```java
ColoredGraphicInputs cgInputs = new ColoredGraphicInputs();
cgInputs.setLeftBorder(new int[]{222, 35, 2});    // RGB - default red
cgInputs.setRightBorder(new int[]{148, 0, 211});  // RGB - default purple

eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Document Info")
    .setDocURL("https://example.com/doc.pdf")
    .setAppearanceType(eSign.AppearanceType.ColoredGraphic)
    .setColoredGraphicInputs(cgInputs)
    .setSignedBy("John Doe")
    .setLocation("Bangalore")
    .setReason("Approval")
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .setBorderRequired(true)  // always true for ColoredGraphic
    .build();
```

> **Note:** `setBorderRequired(true)` is automatically enforced when `AppearanceType` is `ColoredGraphic`.

### 6. BackgroundImage

Uses an image as the background of the signature appearance.

```java
byte[] bgImageBytes = Files.readAllBytes(new File("/path/to/background.png").toPath());
String bgImageBase64 = java.util.Base64.getEncoder().encodeToString(bgImageBytes);

eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Document Info")
    .setDocURL("https://example.com/doc.pdf")
    .setAppearanceType(eSign.AppearanceType.BackgroundImage)
    .setSignatureImage(bgImageBase64)
    .setSignedBy("John Doe")
    .setLocation("Bangalore")
    .setReason("Approval")
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .build();
```

---

## Page Selection and Coordinates

### Page Selection (`PageTobeSigned`)

Controls which pages receive the signature.

| Value | Description |
|-------|-------------|
| `All` | Sign all pages |
| `First` | Sign the first page only |
| `Last` | Sign the last page only |
| `Even` | Sign all even-numbered pages |
| `Odd` | Sign all odd-numbered pages |
| `Specify` | Sign specific pages listed in `setPageNumbers()` |
| `PageLevel` | Sign specific pages with per-page coordinates via `setPageLevelCoordinates()` |

### Named Coordinates (`Coordinates`)

Predefined positions on an A4-sized page. Use with `setCoordinates()`.

| Coordinate | PDF Rectangle (x1, y1, x2, y2) | Position |
|---|---|---|
| `TopLeft` | 25, 725, 145, 785 | Top-left corner |
| `TopMiddle` | 225, 725, 345, 785 | Top-center |
| `TopRight` | 425, 725, 545, 785 | Top-right corner |
| `CenterLeft` | 25, 425, 145, 485 | Middle-left |
| `CenterMiddle` | 225, 425, 345, 485 | Center |
| `CenterRight` | 425, 425, 545, 485 | Middle-right |
| `BottomLeft` | 25, 100, 145, 160 | Bottom-left corner |
| `BottomMiddle` | 225, 100, 345, 160 | Bottom-center |
| `BottomRight` | 425, 100, 545, 160 | Bottom-right corner |

```java
.setPageTobeSigned(eSign.PageTobeSigned.Last)
.setCoordinates(eSign.Coordinates.BottomRight)
```

### Specify Mode

Sign specific pages (comma-separated) at the position defined by `setCoordinates()`:

```java
.setPageTobeSigned(eSign.PageTobeSigned.Specify)
.setPageNumbers("1,3,5")
.setCoordinates(eSign.Coordinates.BottomRight)
```

### PageLevel Mode

Define custom coordinates per page. Format: `pageNum-x1,y1,x2,y2` separated by semicolons.
Coordinates are PDF points and may be fractional (`1-100.5,100,300.25,200`); the page number
must be a whole number:

```java
.setPageTobeSigned(eSign.PageTobeSigned.PageLevel)
.setPageLevelCoordinates("1-100,100,300,200;3-50,50,250,150;")
```

Use `isRightOrigin(true)` if your coordinate system uses the right edge as origin:

```java
.setPageTobeSigned(eSign.PageTobeSigned.PageLevel)
.setPageLevelCoordinates("1-100,100,50,200;2-100,100,50,200;")
.isRightOrigin(true)
```

### ContentSearch Mode

Place the signature relative to specific text found in the PDF:

```java
ContentSearch cs = new ContentSearch();
cs.setSearchText("Signature of Applicant");
cs.setHeight(60);   // signature box height
cs.setWidth(120);    // signature box width
cs.setOffset("10|5"); // "x|y" offset in points from the found text
cs.setPosition(ContentSearch.Position.OBR); // Outer Bottom Right of found text

eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Document Info")
    .setDocURL("https://example.com/doc.pdf")
    .setAppearanceType(eSign.AppearanceType.StandardSignature)
    .setSignedBy("John Doe")
    .setContentSearch(cs)
    .setCoSign(true)
    .build();
```

**ContentSearch.Position values:**

| Position | Description |
|----------|-------------|
| `OTL` | Outer Top Left |
| `OTM` | Outer Top Middle |
| `OTR` | Outer Top Right |
| `OBL` | Outer Bottom Left |
| `OBM` | Outer Bottom Middle |
| `OBR` | Outer Bottom Right |
| `ITL` | Inner Top Left |
| `ITM` | Inner Top Middle |
| `ITR` | Inner Top Right |
| `IML` | Inner Middle Left |
| `IMC` | Inner Middle Center |
| `IMR` | Inner Middle Right |
| `IBL` | Inner Bottom Left |
| `IBM` | Inner Bottom Middle |
| `IBR` | Inner Bottom Right |

---

## Multi-Document Signing

> **Aadhaar (V2) supports only 1 document per transaction.** Multi-document signing applies to **PAN-based (V3)** signing only.

Sign up to **5 documents** in a single V3/PAN request:

```java
eSignInput input1 = eSignInputBuilder.init()
    .setDocBase64(pdf1Base64)
    .setDocInfo("Contract")
    .setDocURL("https://example.com/contract.pdf")
    .setAppearanceType(eSign.AppearanceType.StandardSignature)
    .setSignedBy("John Doe")
    .setLocation("Bangalore")
    .setReason("Signing")
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setCoSign(true)
    .build();

eSignInput input2 = eSignInputBuilder.init()
    .setDocBase64(pdf2Base64)
    .setDocInfo("Annexure")
    .setDocURL("https://example.com/annexure.pdf")
    .setAppearanceType(eSign.AppearanceType.OneLiner)
    .setOneLiner("Signed by John Doe")
    .setPageTobeSigned(eSign.PageTobeSigned.First)
    .setCoordinates(eSign.Coordinates.TopRight)
    .setCoSign(true)
    .build();

ArrayList<eSignInput> inputs = new ArrayList<>();
inputs.add(input1);
inputs.add(input2);

eSignServiceReturn result = esignObj.getGatewayParameter(
    inputs, signerID, transactionID,
    "", redirectUrl, tempFolder,
    eSign.eSignAPIVersion.V3, eSign.AuthMode.OTP  // V3 for PAN (supports multiple documents)
);

// After callback, each document's result is in the returnDocuments list
if (signResult.getStatus() == 1) {
    for (ReturnDocument doc : signResult.getReturnDocuments()) {
        int docId = doc.getDocId();
        String signedBase64 = doc.getSignedDocument();
    }
}
```

> **Limits:** V3/PAN — minimum 1, maximum 5 documents per request (error `ESS-100` if violated). V2/Aadhaar — exactly 1 document per request (gateway restriction).

---

## Hash-Based Signing

If you already have the document hash (SHA-256) and don't want to send the full PDF:

```java
eSignInput input = eSignInputBuilder.init()
    .setInputType(eSign.InputType.HASH)
    .setDocHash("a1b2c3d4e5f6...")  // SHA-256 hex hash
    .setDocInfo("Document Info")
    .setDocURL("https://example.com/doc.pdf")
    .build();

// Or use the constructor shorthand:
eSignInput input = new eSignInput("Document Info", "a1b2c3d4e5f6...", "https://example.com/doc.pdf");
```

> **Note:** Only SHA-256 hashes are accepted.

---

## eMandate XML Signing

Signs an NPCI eMandate initiation request (`pain.009.001.04`) and returns it with the
eSign block NPCI expects. The output is byte-for-byte what the .NET SDK's eMandate signing
produces for the same mandate and gateway response.

```java
eSignInput input = eSignInputBuilder.init()
    .setInputType(eSign.InputType.EMANDATE)
    .setDocXml(mandateXml)                        // the pain.009 XML as text, not Base64
    .setDocInfo("MANDATE-MSG-0001")               // e.g. GrpHdr/MsgId
    .setDocURL("https://yourapp.com/mandate.xml") // required by V3 (ESP-203 without it)
    .build();

// Phase 1 and phase 2 are the same as for a PDF:
eSignServiceReturn r = esignObj.getSigedDocument(responseXML, preSignedTempFile);
ReturnDocument doc = r.getReturnDocuments().get(0);
String signedMandate = doc.getSignedXML();  // the signed pain.009
String pkcs7 = doc.getSignedData();         // the gateway's PKCS#7, also inside the XML
```

What the SDK does:

1. **Phase 1** canonicalises the mandate (C14N 1.0 without comments, whitespace-only text
   dropped), sends SHA-256 of those bytes as the document hash, and keeps them in the temp
   file. `responseSigType` is `PKCS7` for eMandate documents, never `PKCS7pdf`.
2. **Phase 2** inserts `Mndt/Dbtr/CtctDtls/Nm` = `00000000` + the Aadhaar last 4 digits
   (certificate title, OID 2.5.4.12) as the first child of `CtctDtls`, and appends to `Mndt`:

```xml
<SplmtryData><Envlp><Cnts><esign>
    <SignedContent>Base64 of the canonical mandate (exactly what was signed)</SignedContent>
    <X509Certificate>signer certificate, Base64</X509Certificate>
    <Signature>gateway PKCS#7 (detached, messageDigest = SHA-256 of SignedContent)</Signature>
</esign></Cnts></Envlp></SplmtryData>
```

The result has no XML declaration and no indentation. To verify it, decode `SignedContent`,
hash it, and pass the hash and `Signature` to
[`verifyEsignResponseHash()`](#verifying-a-signature--latest).

Requirements, checked in phase 1 so the user's OTP is not wasted (`ESS-116` on the document in
`getReturnDocuments()`; the call itself reports `ESS-108`):

- root namespace `urn:iso:std:iso:20022:tech:xsd:pain.009.001.04` (pain.010/011 are not supported)
- a `Mndt/Dbtr/CtctDtls` element **without** an `Nm` child — the SDK adds it
- no `SplmtryData` (not already signed)

> **Note:** `CtctDtls/Nm` is added after signing, so it is outside the signature. The signer
> certificate must carry the Aadhaar last 4 digits: Aadhaar (V2, or V3 via the Aadhaar page)
> works; PAN certificates fail in phase 2 with `ESS-117`.

---

## Aadhaar Appearance Patching

After the gateway returns the PKCS7 signature, the SDK can optionally patch the visual appearance of every signature field to display the signer's real name and masked Aadhaar number — both extracted automatically from the `UserX509Certificate` in the gateway response.

### Enabling the feature

Set `setShowAadhaarOnSignature(true)` on the builder before Phase 1:

```java
eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Agreement")
    .setSignedBy("John Doe")
    .setAppearanceType(eSign.AppearanceType.StandardSignature)
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setShowAadhaarOnSignature(true)   // <-- opt in
    .build();
```

No changes are needed in Phase 2 (`getSigedDocument`). The flag is stored in the pre-sign temp file and applied automatically when the signature is finalized.

### How the block is applied (5.12)

The signed signature field itself is never modified after signing — Acrobat 26.003 and
later treat a changed signed field as *"document altered"* and mark the signature invalid.
Instead:

- **Phase 1** leaves the text layer of the signature field empty (a border set with
  `setBorderRequired(true)` is still drawn).
- **Phase 2** appends one incremental update containing a locked, print-only `/Stamp`
  annotation (`/NM eSignDetails-<field>-<n>`) over the signature box, carrying the block
  below on an opaque white background.

Adding an annotation is a permitted change for an approval signature, so Acrobat reports
*"Signature is VALID … there have been subsequent changes to the document"*. A plain
*"not modified since this signature was applied"* is only possible when nothing is
written after signing — i.e. without patching.

### What the patched appearance shows

```
Digitally Signed by
Name : Ramesh Kumar
Aadhaar No : **** **** 6789
Reason: Agreement Signing          (if Reason was set)
Date : 18-May-2026 14:35:22
```

### Auto-fit font sizing

The font size is computed dynamically so all lines fit within the signature box:

- **Height constraint** — `fontSize = boxHeight / numberOfLines`
- **Width constraint** — each line is measured with the metrics of the face actually being drawn; the font is scaled down if any line would exceed the box width
- **Clamped** to a minimum of 4 pt and maximum of 10 pt for readability

- **Word wrapping** — a line too wide for the box is wrapped at word boundaries before the font
  is reduced, so one long line no longer shrinks the whole block to an unreadable size. A single
  word wider than the box is broken by characters. If the wrapped lines are still too tall, the
  font steps down to 4 pt, and below 4 pt only when the text does not fit at 4 pt (down to 1 pt),
  rather than lines being dropped.
- **Legacy-tick layout** — when the appearance uses the older layer set, the top 30% of the box
  is left free for the PDF viewer's own validity header, so it no longer overprints the first line.

This ensures the text never overflows the signature box regardless of box dimensions or text length. Set `setFontSize(...)` on a custom appearance to fix the size and bypass auto-fit entirely — an explicit size is treated as the *maximum*, and is still reduced if the text cannot otherwise fit.

### Default behaviour (when not set / set to false)

The iText signature appearance configured during Phase 1 (signed-by name, reason, location, date) is preserved unchanged. No certificate extraction or appearance rewriting occurs.

---

## Customising the Aadhaar Appearance — LATEST

**Added in 5.8.** The block above is the default. To control its content and
layout, pass an `AadhaarSignatureAppearance` to the new three-argument
`getSigedDocument` overload:

```java
AadhaarSignatureAppearance ap = new AadhaarSignatureAppearance();
ap.setContentLines(Arrays.asList(
        "E-Signed By: {name}",
        "Date: {date}",
        "Reason: {reason}",
        "Location: {location}"));
ap.setDateFormat("dd/MM/yyyy HH:mm:ss z");
ap.setTimeZone("IST");
ap.setItalic(true);

eSignServiceReturn result = esignObj.getSigedDocument(responseXML, preSignedTempFile, ap);
```

Passing an appearance is enough to trigger patching on its own — `setShowAadhaarOnSignature(true)` is **not** required in Phase 1. Passing `null`, or calling the two-argument overload, keeps the default appearance exactly as before.

### Two ways to define content

**Template mode** — `setContentLines(...)`. The lines you supply *are* the appearance. `headerText`, every `*Label`, `lineOrder`, and all `show*` flags except `showAadhaar` are ignored.

**Structured mode** — used when `contentLines` is unset. The block is assembled from `headerText`, the `show*` toggles, the `*Label` values, and `lineOrder`.

### Placeholders (template mode)

| Placeholder | Resolves to |
|---|---|
| `{name}` | the certificate CN — or `signerName` when one is supplied |
| `{certName}` | the certificate CN always, even when `signerName` is set |
| `{aadhaar}` | masked number, e.g. `**** **** 1234`; empty when `showAadhaar` is `false` |
| `{aadhaarDigits}` | the four digits alone; same toggle |
| `{reason}` | PDF `/Reason` |
| `{location}` | PDF `/Location` |
| `{date}` | signing time, formatted per `dateFormat` and `timeZone` |

**Empty-line suppression:** a line whose placeholders *all* resolve to empty is dropped, so optional values never leave a dangling label behind. A line with at least one filled placeholder is kept, and a line containing no placeholders is always kept.

### Settings

| Setter | Default | Effect |
|---|---|---|
| `setContentLines(List<String>)` | null | Template lines; when set, overrides labels, header, order and `show*` |
| `setSignerName(String)` | null | Overrides `{name}`; unset means the certificate CN is used |
| `setShowAadhaar(boolean)` | `true` | Enables/disables the Aadhaar number in both modes |
| `setHeaderText(String)` | `"Digitally Signed by"` | First line; `null` or `""` omits it |
| `setShowName` / `setShowReason` / `setShowLocation` / `setShowDate` | `true` / `true` / `false` / `true` | Structured-mode toggles |
| `setNameLabel` / `setAadhaarLabel` / `setReasonLabel` / `setLocationLabel` / `setDateLabel` | `"Name : "`, `"Aadhaar No : "`, `"Reason : "`, `"Location : "`, `"Date : "` | Structured-mode labels |
| `setLineOrder(List<Field>)` | `HEADER, NAME, AADHAAR, REASON, LOCATION, DATE` | Structured-mode order; omitted fields are not drawn |
| `setAdditionalLines(List<String>)` | null | Literal lines appended in both modes |
| `setDateFormat(String)` | `"dd-MMM-yyyy HH:mm:ss"` | `SimpleDateFormat` pattern |
| `setTimeZone(String)` | `"IST"` | Zone for `{date}` |
| `setItalic(boolean)` / `setBold(boolean)` | `false` | Selects among the base-14 Helvetica faces; nothing is embedded |
| `setFontSize(float)` | `0` | `0` auto-fits; any other value is used as-is |
| `setLeading(float)` | `0` | `0` uses the font size |
| `setFontColorHex(String)` | null | `"RRGGBB"` or `"#RRGGBB"`; invalid values fall back to black |
| `setContentPosition(eSign.Coordinates)` | `TopLeft` | Anchor within the signature rectangle |
| `setMarginLeft` / `Right` / `Top` / `Bottom` | `4`, `4`, `3`, `3` | Padding inside the rectangle, in points |
| `setBorderRequired(boolean)` | `false` | Draws a thin black box around the signature rectangle |

**Border:** the signer block is an opaque overlay on top of the signature box.
`ap.setBorderRequired(true)` draws the same box on the overlay, in addition to the one
`eSignInputBuilder.setBorderRequired(true)` draws on the signature field.

The name is always resolved as `signerName` → certificate CN. There is no setter for the Aadhaar name or number: both come from the gateway certificate (CN, and the Title OID `2.5.4.12`).

### Scenarios and expected output

All examples assume a certificate with `CN=Bavaji` and Aadhaar `1234`, a PDF whose `/Reason` is `Digital Signature` and `/Location` is `India`, signed at `04-Aug-2026 14:10:26 IST`.

**1. No appearance passed — unchanged default**

```java
esignObj.getSigedDocument(responseXML, tempFile);
```
```
Digitally Signed by
Name : Bavaji
Aadhaar No : **** **** 1234
Reason: Digital Signature
Date : 04-Aug-2026 14:10:26
```

**2. Default appearance object**

```java
new AadhaarSignatureAppearance()
```
```
Digitally Signed by
Name : Bavaji
Aadhaar No : **** **** 1234
Reason : Digital Signature
Date : 04-Aug-2026 14:10:26
```
Two deliberate differences from scenario 1: the reason label is `"Reason : "` for consistency with the others, and the date renders in IST rather than the JVM default zone.

**3. Template with the name from the certificate**

```java
ap.setContentLines(Arrays.asList(
        "E-Signed By: {name}", "Date: {date}", "Reason: {reason}", "Location: {location}"));
ap.setDateFormat("dd/MM/yyyy HH:mm:ss z");
ap.setItalic(true);
```
```
E-Signed By: Bavaji
Date: 04/08/2026 14:10:26 IST
Reason: Digital Signature
Location: India
```

**4. Aadhaar number enabled in a template**

```java
ap.setContentLines(Arrays.asList("E-Signed By: {name}", "Aadhaar No: {aadhaar}"));
```
```
E-Signed By: Bavaji
Aadhaar No: **** **** 1234
```

**5. Aadhaar number disabled — the whole line disappears**

```java
ap.setContentLines(Arrays.asList("E-Signed By: {name}", "Aadhaar No: {aadhaar}"));
ap.setShowAadhaar(false);
```
```
E-Signed By: Bavaji
```

**6. Digits-only placeholder**

```java
ap.setContentLines(Arrays.asList("XXXX-XXXX-{aadhaarDigits}"));
```
```
XXXX-XXXX-1234
```

**7. Optional value absent — line dropped, no dangling label**

Same template as scenario 3, but the PDF carries no `/Reason`:
```
E-Signed By: Bavaji
Date: 04/08/2026 14:10:26 IST
Location: India
```

**8. ASP-supplied signer name overrides the certificate**

```java
ap.setSignerName("Bavaji Jakkamsetti");
ap.setContentLines(Arrays.asList("Signer: {name}", "Cert: {certName}"));
```
```
Signer: Bavaji Jakkamsetti
Cert: Bavaji
```

**9. Literal line with no placeholders — always kept**

```java
ap.setContentLines(Arrays.asList("DCMS Organization eSign", "Reason: {reason}"));
```
With no `/Reason` present:
```
DCMS Organization eSign
```

**10. Partially filled line — kept**

```java
ap.setContentLines(Arrays.asList("{name} / {reason}"));
```
With no `/Reason` present:
```
Bavaji / 
```

**11. Structured mode — custom header and labels**

```java
ap.setHeaderText("eSigned by");
ap.setNameLabel("Signed By : ");
ap.setShowAadhaar(false);
ap.setShowDate(false);
ap.setShowReason(false);
```
```
eSigned by
Signed By : Bavaji
```

**12. Structured mode — reordered, with Location on**

```java
ap.setShowLocation(true);
ap.setLineOrder(Arrays.asList(Field.NAME, Field.DATE, Field.REASON, Field.LOCATION));
```
```
Name : Bavaji
Date : 04-Aug-2026 14:10:26
Reason : Digital Signature
Location : India
```
`AADHAAR` is absent from the list, so no Aadhaar line is drawn — omitting a field from `lineOrder` replaces its `show*` flag.

**13. Header suppressed**

```java
ap.setHeaderText(null);   // or ""
```
```
Name : Bavaji
Aadhaar No : **** **** 1234
Reason : Digital Signature
Date : 04-Aug-2026 14:10:26
```

**14. Additional literal lines, appended in either mode**

```java
ap.setAdditionalLines(Arrays.asList("DCMS Organization eSign", "", null));
```
Appended after the block; blank and null entries are skipped.

**15. Explicit font size, colour and position**

```java
ap.setFontSize(7f);
ap.setLeading(9f);
ap.setFontColorHex("#0000FF");
ap.setContentPosition(eSign.Coordinates.BottomLeft);
```
Same text as the chosen mode, drawn at 7 pt with 9 pt line spacing in blue, anchored bottom-left. Auto-fit is skipped because `fontSize` is non-zero — an oversized value can overflow the rectangle.

**16. Absent Aadhaar in the certificate**

If the certificate carries no Title OID, `{aadhaar}` and `{aadhaarDigits}` resolve empty and the Aadhaar line is dropped in both modes — no `null` or `XXXX` is ever printed.

### Limitations

- **Latin-1 only.** The block is drawn with a non-embedded base-14 Helvetica face in WinAnsi encoding, so a name in a regional script will not render. An embedded Unicode font is not yet supported.
- **`z` in `dateFormat`** emits the zone abbreviation and is locale-sensitive. For a guaranteed literal, drop `z` and append the text through `additionalLines` or a label.
- The signature **rectangle size** comes from Phase 1 (`pageLevelCoordinates` / `coordinates`). `contentPosition` only anchors the text inside whatever rectangle exists.
- Patching adds the block as an annotation on top of the signature field; the field's own appearance is left as signed. Tick placement is controlled by the PDF viewer and cannot be positioned by the SDK.

---

## Signer Certificate Details — LATEST

**Added in 5.8.** After Phase 2, the parsed signer certificate is available on the service return. It is populated whenever the gateway response carried a `UserX509Certificate`, regardless of whether an appearance was passed.

```java
eSignServiceReturn result = esignObj.getSigedDocument(responseXML, tempFile);

SignerCertificateInfo cert = result.getSignerCertificateInfo();
if (cert != null) {
    System.out.println(cert.getSubjectCommonName());   // Aadhaar name held in the certificate
    System.out.println(cert.getAadhaarNumber());       // Title OID 2.5.4.12
    System.out.println(cert.getIssuerCommonName());
    System.out.println(cert.getNotAfter());
}
```

| Getter | Return Type | Description |
|--------|-------------|-------------|
| `getSubjectCommonName()` | String | Signer CN — the Aadhaar name in the certificate |
| `getAadhaarNumber()` | String | Aadhaar digits from the Title OID `2.5.4.12`; null when absent |
| `getSubjectDN()` | String | Full subject distinguished name |
| `getIssuerCommonName()` | String | Issuing CA common name |
| `getIssuerDN()` | String | Full issuer distinguished name |
| `getSerialNumber()` | String | Certificate serial number, uppercase hex |
| `getNotBefore()` | Date | Validity start |
| `getNotAfter()` | Date | Validity end |
| `getSignatureAlgorithm()` | String | e.g. `SHA256withRSA` |
| `getPublicKeyAlgorithm()` | String | e.g. `RSA`, `EC` |
| `getKeySize()` | int | Key size in bits; `0` when neither RSA nor EC |
| `getSha256Thumbprint()` | String | SHA-256 fingerprint of the DER certificate, uppercase hex |
| `getCertificateBase64()` | String | The certificate as returned by the gateway |

Returns `null` when the response carried no certificate or it could not be parsed — a certificate parse failure never fails an otherwise successful signing, so always null-check before use.

---

## Verifying a Signature — LATEST

**Added in 5.9.** `verifyEsignResponseHash()` checks the PKCS#7 the gateway returned
against the hash you sent, inspects the signer certificate, and optionally asks the CA
whether that certificate has been revoked. It is a read-only check — it does not touch
the PDF and needs no temp file, so it works for hash-mode signing over JSON or any other
payload just as well as for PDF signing.

```java
eSignVerificationResult v = esignObj.verifyEsignResponseHash(
        sha256Hex,      // the hash that was sent for signing
        esignRespXml,   // the gateway's EsignResp XML, or a bare Base64 PKCS#7
        true);          // check revocation (OCSP, then CRL)

if (v.isValid()) {
    System.out.println("Signed by  " + v.getSignerSubject());
    System.out.println("At         " + v.getSigningTime());
    System.out.println("Revocation " + v.getRevocationStatus());
} else {
    System.out.println("Not valid: " + v.getErrorMessage());
}
```

### Parameters

| Parameter | Description |
|---|---|
| `sha256Hex` | The SHA-256 hex that was sent for signing. In hash mode this is your own digest; for a PDF signing it is `ReturnDocument.getDocumentHash()`. |
| `esignRespXml` | The gateway's `EsignResp` XML — the same string you pass to `getSigedDocument()`. A bare Base64 or PEM PKCS#7 is also accepted (anything not starting with `<` is treated as PKCS#7), so `ReturnDocument.getSignedData()` or a single `DocSignature` value works too. |
| `checkRevocation` | `true` queries OCSP and falls back to CRL. This adds a network round trip — the eMudhra UAT responder takes roughly 20 seconds. `false` skips it and leaves the status `NOT_CHECKED`. |

The method **never throws**. Every failure — malformed XML, a non-success `status`, an empty
`DocSignature`, a network problem — comes back as `isValid() == false` with the reason in
`getErrorMessage()`.

### What `isValid()` means

```
signatureValid && hashMatched && certificateTimeValid
    && revocationStatus != REVOKED && errorMessage == null
```

A revocation status of `NOT_CHECKED` or `UNKNOWN` does **not** make the result invalid. If your
policy demands a positive revocation answer, test `getRevocationStatus() == GOOD` yourself.

> **Certificate validity is checked at signing time, not now.** eSign OTP certificates are
> issued for roughly 30 minutes, so by the time anyone verifies, the certificate has almost
> always expired. The SDK therefore evaluates the validity window against the CMS signing time
> when the PKCS#7 carries one, and against the current time otherwise.
> `getValidityCheckedAt()` tells you which instant was used.

### Result fields

**Signature**

| Getter | Type | Description |
|---|---|---|
| `isValid()` | boolean | The single success flag — see above |
| `isSignatureValid()` | boolean | The CMS signature verifies against the signer's public key |
| `isHashMatched()` | boolean | The signed `messageDigest` equals `sha256Hex` |
| `getExpectedDigestHex()` | String | The hash you passed in |
| `getMessageDigestHex()` | String | The digest actually signed |
| `getDigestAlgorithm()` | String | e.g. `SHA-256` |
| `getSigningTime()` | Date | CMS signing-time attribute; null when absent |
| `getErrorMessage()` | String | Why the result is not valid; null on success |

**Signer certificate**

| Getter | Type | Description |
|---|---|---|
| `getSignerCertificate()` | X509Certificate | The certificate inside the PKCS#7 |
| `getIssuerCertificate()` | X509Certificate | Issuer, from the PKCS#7 or downloaded via the AIA extension |
| `getSignerSubject()` / `getIssuerSubject()` | String | Distinguished names |
| `getSerialNumberHex()` | String | Serial number, hex |
| `getCertNotBefore()` / `getCertNotAfter()` | Date | Validity window |
| `isCertificateTimeValid()` | boolean | Whether the certificate was inside that window at `getValidityCheckedAt()` |
| `getValidityCheckedAt()` | Date | The instant used — signing time when present, otherwise now |

**Revocation**

| Getter | Type | Description |
|---|---|---|
| `getRevocationStatus()` | enum | `GOOD`, `REVOKED`, `UNKNOWN`, `NOT_CHECKED` |
| `getRevocationMethod()` | String | `"OCSP"` or `"CRL"`; null when not checked |
| `getRevocationSource()` | String | The responder or CRL URL that answered |
| `getRevocationCheckedAt()` | Date | When the check ran |
| `getRevocationTime()` | Date | When the certificate was revoked, if it was |
| `getRevocationMessage()` | String | Note explaining an `UNKNOWN` result |

**Gateway response** (populated only when the input was `EsignResp` XML)

| Getter | Type | Description |
|---|---|---|
| `getTransactionId()` | String | `EsignResp/@txn` |
| `getResponseTimestamp()` | String | `EsignResp/@ts` |
| `getResponseStatus()` | String | `EsignResp/@status` — `"1"` is success |
| `getDocId()` | String | Which `DocSignature` was verified |
| `getResponseSignatureValid()` | Boolean | Whether the gateway's enveloped XML signature verifies; `null` when absent or not evaluable |
| `getResponseSignatureNote()` | String | Explains the above |
| `getUserCertificateMatches()` | Boolean | Whether `UserX509Certificate` equals the PKCS#7 signer certificate; `null` when not compared |

`getResponseSignatureValid()` is **advisory** and deliberately not part of `isValid()`. It proves
the XML is byte-for-byte what the gateway signed — which fails if you re-serialise or
pretty-print the response before passing it in. Keep the raw string if you want this check to
mean anything. A `UserX509Certificate` that disagrees with the PKCS#7 signer, by contrast, *does*
set an error and fails the result.

### Complete example

A standalone verifier — no signing, no PDF, no SDK instance state beyond the constructor.
Useful as an audit tool over signatures you stored earlier.

```java
import com.emudhra.esign.eSign;
import com.emudhra.esign.eSignVerificationResult;
import com.emudhra.esign.eSignVerifier;

import java.nio.file.Files;
import java.nio.file.Paths;

public class VerifyStoredSignature {

    public static void main(String[] args) throws Exception {
        String aspId      = "YOUR_ASP_ID";
        String eSignV3Url = "https://gateway.emudhra.com/eSign/V3";
        String eSignV2Url = "https://gateway.emudhra.com/eSign/V2";
        String pfxPath    = "C:/certs/asp.pfx";
        String pfxPass    = "changeit";
        String pfxAlias   = "aspalias";

        // The two things you stored at signing time.
        String sha256Hex     = "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08";
        String esignRespXml  = new String(Files.readAllBytes(Paths.get("response.xml")), "UTF-8");

        eSign sdk = new eSign(aspId, eSignV3Url, eSignV2Url, pfxPath, pfxPass, pfxAlias);

        // Optional: the eMudhra UAT OCSP responder is slow, so cap the wait.
        eSignVerifier.setHttpTimeouts(5000, 20000);

        eSignVerificationResult v = sdk.verifyEsignResponseHash(sha256Hex, esignRespXml, true);

        System.out.println("Valid              : " + v.isValid());
        System.out.println("Signature verifies : " + v.isSignatureValid());
        System.out.println("Hash matches       : " + v.isHashMatched());
        System.out.println("Signer             : " + v.getSignerSubject());
        System.out.println("Issuer             : " + v.getIssuerSubject());
        System.out.println("Serial             : " + v.getSerialNumberHex());
        System.out.println("Signed at          : " + v.getSigningTime());
        System.out.println("Cert valid window  : " + v.getCertNotBefore() + " .. " + v.getCertNotAfter());
        System.out.println("Cert valid then    : " + v.isCertificateTimeValid()
                                                   + " (checked at " + v.getValidityCheckedAt() + ")");
        System.out.println("Revocation         : " + v.getRevocationStatus()
                                                   + " via " + v.getRevocationMethod()
                                                   + " (" + v.getRevocationSource() + ")");
        System.out.println("Transaction        : " + v.getTransactionId() + " doc " + v.getDocId());
        System.out.println("Response XML sig   : " + v.getResponseSignatureValid()
                                                   + " - " + v.getResponseSignatureNote());

        if (!v.isValid()) {
            System.out.println("REJECTED: " + v.getErrorMessage());
        }
        // Or just print everything at once:
        System.out.println(v);
    }
}
```

Typical output for a good signature verified long after the OTP certificate expired:

```
Valid              : true
Signature verifies : true
Hash matches       : true
Signer             : CN=Bavaji J,ST=Karnataka,...
Signed at          : Mon Sep 08 11:42:17 IST 2026
Cert valid window  : Mon Sep 08 11:40:02 IST 2026 .. Mon Sep 08 12:10:02 IST 2026
Cert valid then    : true (checked at Mon Sep 08 11:42:17 IST 2026)
Revocation         : GOOD via OCSP (http://ocsp.emudhra.com)
```

Note the certificate had already expired by wall-clock time — `isCertificateTimeValid()` is
`true` because it was evaluated at the signing time, not now.

### Verifying without the response XML

If you kept only the PKCS#7 (for example `ReturnDocument.getSignedData()` from a hash-mode
signing), pass it directly. The gateway-response fields stay `null`, everything else works
the same:

```java
eSignVerificationResult v = sdk.verifyEsignResponseHash(myOwnSha256Hex, pkcs7Base64, false);

if (v.isValid()) {
    System.out.println("Signed by " + v.getSignerSubject() + " at " + v.getSigningTime());
}
```

### Deciding what to do with the result

`isValid()` is the pass/fail your business logic should key on. Add a stricter revocation
rule only if your policy needs one:

```java
eSignVerificationResult v = sdk.verifyEsignResponseHash(hash, respXml, true);

if (!v.isValid()) {
    throw new IllegalStateException("Signature rejected: " + v.getErrorMessage());
}

// Stricter than isValid(): demand a positive revocation answer, not merely "not revoked".
if (v.getRevocationStatus() != eSignVerificationResult.RevocationStatus.GOOD) {
    throw new IllegalStateException("Revocation status is "
            + v.getRevocationStatus() + ": " + v.getRevocationMessage());
}

// Optional: prove the response XML was not altered in transit.
if (Boolean.FALSE.equals(v.getResponseSignatureValid())) {
    throw new IllegalStateException("Response XML signature failed: " + v.getResponseSignatureNote());
}
```

### Multi-document responses

When the response carries several `DocSignature` elements, the SDK picks the one whose signed
digest equals `sha256Hex`, so you do not have to pass a document id. Call the method once per
hash.

### Network timeouts

OCSP, CRL and CA-issuer downloads default to a 15-second connect and 45-second read timeout.
Adjust them globally — the setting is static and applies to every verification in the JVM:

```java
eSignVerifier.setHttpTimeouts(5000, 20000);   // connect ms, read ms
```

---

## Signature Content Position

`setTextContentPosition(eSign.Coordinates)` controls where text is anchored inside the signature box. It works for `StandardSignature`, `OneLiner`, and the Aadhaar patch appearance. It has no effect on image-based types (`SignatureImage`, `advanceSignature`, `ColoredGraphic`, `BackgroundImage`).

### Position values

| Value | Anchor |
|---|---|
| `TopLeft` *(default)* | top-left corner |
| `TopMiddle` | top, horizontally centred |
| `TopRight` | top-right corner |
| `CenterLeft` | vertically centred, left-aligned |
| `CenterMiddle` | vertically and horizontally centred |
| `CenterRight` | vertically centred, right-aligned |
| `BottomLeft` | bottom-left corner |
| `BottomMiddle` | bottom, horizontally centred |
| `BottomRight` | bottom-right corner |

### Usage

```java
eSignInput input = eSignInputBuilder.init()
    .setDocBase64(pdfBase64)
    .setDocInfo("Agreement")
    .setSignedBy("John Doe")
    .setAppearanceType(eSign.AppearanceType.StandardSignature)
    .setPageTobeSigned(eSign.PageTobeSigned.Last)
    .setCoordinates(eSign.Coordinates.BottomRight)
    .setTextContentPosition(eSign.Coordinates.BottomLeft)  // text starts at bottom-left of box
    .build();
```

The setting is stored in the pre-sign temp file and applied automatically in Phase 2 — no Phase 2 code changes are needed.

### Interaction with Aadhaar patching

When `setShowAadhaarOnSignature(true)` is also set, `textContentPosition` controls where the patched Aadhaar text (name, masked number, date) is placed within each signature field.

---

## API Reference

### Constructors

All constructors throw `NoSuchAlgorithmException`.

**1. Basic (6 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias)
```

**2. With SignatureContents (7 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias, SignatureContents)
```

**3. With Proxy (10 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias,
          proxyreq, proxyIp, proxyPort, SignatureContents)
```

**4. With Proxy + Session Timeout (11 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias,
          proxyreq, proxyIp, proxyPort, sessionTimeout, SignatureContents)
```

**5. With Proxy + Log Type (12 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias,
          proxyreq, proxyIp, proxyPort, sessionTimeout, logType, SignatureContents)
```

**6. With PDF Viewer Licence (8 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias,
          pdfViewerLicence, SignatureContents)
```

**7. With Proxy + PDF Viewer Licence (11 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias,
          proxyreq, proxyIp, proxyPort, pdfViewerLicence, SignatureContents)
```

**8. With Proxy + Session Timeout + PDF Viewer Licence (12 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias,
          proxyreq, proxyIp, proxyPort, sessionTimeout, pdfViewerLicence, SignatureContents)
```

**9. With Proxy + Log Type + PDF Viewer Licence (13 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias,
          proxyreq, proxyIp, proxyPort, sessionTimeout, logType, pdfViewerLicence, SignatureContents)
```

**10. Full Control (15 params)**
```java
new eSign(ASPID, eSignURL, eSignURLV2, pfxpath, password, pfxAlias,
          proxyreq, proxyIp, proxyPort, sessionTimeout, logType,
          ProxyUserID, ProxyUserPassword, pdfViewerLicence, SignatureContents)
```

**Constructor Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `ASPID` | String | Application Service Provider ID from eMudhra |
| `eSignURL` | String | eSign gateway URL (v1) |
| `eSignURLV2` | String | eSign gateway URL (v2) |
| `pfxpath` | String | Path to PFX certificate file |
| `password` | String | PFX certificate password |
| `pfxAlias` | String | PFX certificate alias |
| `proxyreq` | boolean | Whether proxy is required |
| `proxyIp` | String | Proxy server IP address |
| `proxyPort` | int | Proxy server port |
| `sessionTimeout` | int | Session timeout in seconds |
| `logType` | eSignSettings.LogType | Logging level (AllLog, NoDebugLog, NoLog) |
| `ProxyUserID` | String | Proxy authentication username |
| `ProxyUserPassword` | String | Proxy authentication password |
| `pdfViewerLicence` | String | Optional emPDFViewer kit licence file. Pass `null` — path encryption no longer depends on it |
| `SignatureContents` | int | Reserved space for signature in bytes (0 = default 21000) |

---

### Methods

#### `getGatewayParameter()` - Phase 1: Pre-sign and get redirect URL

```java
// Recommended: with API version and auth mode
eSignServiceReturn getGatewayParameter(
    ArrayList<eSignInput> inputs,
    String signerID,
    String transactionID,
    String responseUrl,
    String redirectUrl,
    String tempFolder,
    eSign.eSignAPIVersion eSignType,
    eSign.AuthMode authMode
)
```

```java
// With max wait period (in minutes, default 1440)
eSignServiceReturn getGatewayParameter(
    ArrayList<eSignInput> inputs,
    String signerID,
    String transactionID,
    String responseUrl,
    String redirectUrl,
    String tempFolder,
    eSign.eSignAPIVersion eSignType,
    eSign.AuthMode authMode,
    int maxWaitPeriod
)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `inputs` | ArrayList\<eSignInput\> | List of documents to sign (1-5) |
| `signerID` | String | Signer identifier (V3/PAN only; autofills the username on the eSign authenticator page; pass empty string for V2/Aadhaar) |
| `transactionID` | String | Unique transaction ID (< 50 chars, auto-generated if empty) |
| `responseUrl` | String | URL where eMudhra POSTs the response (Aadhaar/V2 flow) |
| `redirectUrl` | String | URL where eMudhra redirects the user (PAN/V3 flow) |
| `tempFolder` | String | Folder path for storing pre-signed temp files |
| `eSignType` | eSign.eSignAPIVersion | V2 or V3 |
| `authMode` | eSign.AuthMode | OTP, FingerPrint, IRIS, or FaceRecognition |
| `maxWaitPeriod` | int | Max wait in minutes (default 1440, must be >= 1) |

**Returns:** `eSignServiceReturn` with `getGatewayParameter()` (redirect data) and `getPreSignedTempFile()` (temp file path for Phase 2).

---

#### `getSigedDocument()` - Phase 2: Inject signature into pre-signed PDF

```java
eSignServiceReturn getSigedDocument(String eSignResponse, String preSignedTempFile)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `eSignResponse` | String | Response XML from eMudhra callback |
| `preSignedTempFile` | String | Path to pre-signed temp file from Phase 1 |

**Returns:** `eSignServiceReturn` with `getReturnDocuments()` containing signed PDFs as Base64.

---

#### `getStatus()` - Check transaction status (used in PAN/V3 flow)

```java
eSignServiceReturn getStatus(String transactionId)
```

**Returns:** `eSignServiceReturn` with `getResponseXML()` containing the response XML when status is 1.

---

#### `isValidPdf()` - Validate a PDF document

```java
eSignServiceReturn isValidPdf(String docBase64)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `docBase64` | String | Base64-encoded PDF document |

---

#### `getEncryptedPath()` - Encrypt a file path

```java
eSignServiceReturn getEncryptedPath(String path)
```

**Returns:** `eSignServiceReturn` with `getEnCryptedPath()` containing the encrypted path string.

---

#### `verifyEsignResponseHash()` - Verify a returned signature

```java
eSignVerificationResult verifyEsignResponseHash(
    String sha256Hex,
    String esignRespXml,
    boolean checkRevocation
)
```

Verifies the PKCS#7 returned by the gateway against the hash that was sent, reports the signer
certificate, and optionally checks revocation over OCSP with a CRL fallback. Never throws —
inspect `isValid()` and `getErrorMessage()`. See
[Verifying a Signature](#verifying-a-signature--latest) for the full field list.

**Returns:** `eSignVerificationResult`.

---

#### `performBankKYC()` - Perform Bank KYC verification

```java
eSignServiceReturn performBankKYC(
    String transactionID,
    String IFSCCode,
    String bankName,
    String accountNumber,
    UserInfo userInfo,
    String BankKYCURL
)
```

Build a `UserInfo` object using the builder:

```java
UserInfo userInfo = UserInfoBuilder.init()
    .setName("John Doe")
    .setMobile("9876543210")
    .setEmail("john@example.com")
    .setAddress("123 Main St")
    .setStateProvince("Karnataka")
    .setCountry("India")
    .setPostalCode("560001")
    .setDateOfBirth("1990-01-15")
    .setGender("M")
    .setPan("ABCDE1234F")
    .setAadhaar("123456789012")
    .build();

eSignServiceReturn result = esignObj.performBankKYC(
    "TXN123", "SBIN0001234", "State Bank of India",
    "1234567890", userInfo, "https://kycurl.emudhra.com/bankkyc"
);
```

---

### eSignInputBuilder

Builder for creating `eSignInput` objects. Start with `eSignInputBuilder.init()` and chain setters.

| Method | Type | Description |
|--------|------|-------------|
| `setDocBase64(String)` | String | Base64-encoded PDF document |
| `setDocHash(String)` | String | SHA-256 hash (for HASH input type) |
| `setDocXml(String)` | String | eMandate XML, plain text (for EMANDATE input type) — see [eMandate XML Signing](#emandate-xml-signing) |
| `setDocInfo(String)` | String | Document description/info |
| `setDocURL(String)` | String | Document URL |
| `setSignedBy(String)` | String | Signer name displayed in appearance |
| `setLocation(String)` | String | Signing location |
| `setReason(String)` | String | Reason for signing |
| `setAppearanceText(String)` | String | Custom appearance text |
| `setAppearanceType(AppearanceType)` | AppearanceType | Signature appearance style |
| `setCoSign(boolean)` | boolean | Allow co-signing (default: true) |
| `setPageTobeSigned(PageTobeSigned)` | PageTobeSigned | Which pages to sign |
| `setCoordinates(Coordinates)` | Coordinates | Named position on page |
| `setPageNumbers(String)` | String | Comma-separated page numbers (for Specify mode) |
| `setPageLevelCoordinates(String)` | String | Per-page coordinates (for PageLevel mode) |
| `setContentSearch(ContentSearch)` | ContentSearch | Text-relative placement config |
| `setInputType(InputType)` | InputType | PDF, HASH or EMANDATE (default: PDF) |
| `isRightOrigin(boolean)` | boolean | Use right edge as coordinate origin |
| `setSignatureFontSize(int)` | int | Font size for signature text |
| `setSignatureImage(String)` | String | Base64-encoded signature image |
| `setOneLiner(String)` | String | Text for OneLiner appearance type |
| `setAdvanceSignature(AdvanceSignature)` | AdvanceSignature | Config for advanceSignature type |
| `setColoredGraphicInputs(ColoredGraphicInputs)` | ColoredGraphicInputs | Config for ColoredGraphic type |
| `setCustomStyle(CustomStyle)` | CustomStyle | Custom font color styling |
| `setBorderRequired(boolean)` | boolean | Show signature border |
| `setTickRequired(boolean)` | boolean | Show tick mark on signature |
| `setPdfPassword(String)` | String | Password for encrypted PDFs |
| `setShowAadhaarOnSignature(boolean)` | boolean | When `true`, patches the signature appearance after signing to display the signer name and masked Aadhaar number extracted from the gateway certificate. Font size is auto-fitted to the signature box. Default: `false`. |
| `setTextContentPosition(Coordinates)` | Coordinates | Position of text content within the signature box. Accepts any `eSign.Coordinates` value (`TopLeft`, `TopMiddle`, `TopRight`, `CenterLeft`, `CenterMiddle`, `CenterRight`, `BottomLeft`, `BottomMiddle`, `BottomRight`). Default: `TopLeft`. Applies to `StandardSignature`, `OneLiner`, and the Aadhaar patch appearance. Has no effect on `SignatureImage`, `advanceSignature`, `ColoredGraphic`, or `BackgroundImage`. |
| `setEncryptedAadhaarFlowEnabled(boolean)` | boolean | Opt in to the Encrypted Aadhaar flow. Must be `true` for the encrypted flow to activate. Default: `false`. See [Encrypted Aadhaar Flow](#encrypted-aadhaar-flow). |
| `setEncryptedAadhaarConfig(EncryptedAadhaarConfig)` | EncryptedAadhaarConfig | Aadhaar number and UIDAI public-key certificate for the Encrypted Aadhaar flow. Has no effect unless `setEncryptedAadhaarFlowEnabled(true)` is also set. |
| `build()` | eSignInput | Build the final input object |

---

### EncryptedAadhaarConfig

Configuration object for the [Encrypted Aadhaar Flow](#encrypted-aadhaar-flow). Create an instance, set the required fields, and pass it to `eSignInputBuilder.setEncryptedAadhaarConfig()`.

```java
EncryptedAadhaarConfig cfg = new EncryptedAadhaarConfig();
cfg.setAadhaarNumber("123456789012");
cfg.setCerFilePath("/path/to/uidai-public.cer");
// OR
cfg.setCerBase64(base64EncodedCerBytes);
```

| Method | Type | Description |
|--------|------|-------------|
| `setAadhaarNumber(String)` | String | 12-digit Aadhaar number. Digits only — no spaces, hyphens, or other separators. |
| `setCerFilePath(String)` | String | Absolute or relative path to the UIDAI public-key CER file. Use this **or** `setCerBase64()`, not both. |
| `setCerBase64(String)` | String | Base64 encoding of the raw CER file bytes (DER or PEM format). Use this **or** `setCerFilePath()`, not both. |
| `getAadhaarNumber()` | String | Returns the configured Aadhaar number. |
| `getCerFilePath()` | String | Returns the CER file path, or `null` if base64 was set. |
| `getCerBase64()` | String | Returns the Base64 CER string, or `null` if a file path was set. |

---

### eSignServiceReturn

Returned by all SDK methods.

| Getter | Return Type | Description |
|--------|-------------|-------------|
| `getStatus()` | int | 1 = success, 0 = failure |
| `getTransactionID()` | String | Transaction identifier |
| `getGatewayParameter()` | String | Gateway redirect data (Phase 1) |
| `getPreSignedTempFile()` | String | Path to pre-signed temp file (Phase 1) |
| `getReturnDocuments()` | ArrayList\<ReturnDocument\> | Signed documents (Phase 2) |
| `getReturnValues()` | ArrayList\<ReturnDocument\> | Alias for getReturnDocuments() |
| `getRequestXML()` | String | Outgoing XML request |
| `getResponseXML()` | String | Incoming XML response |
| `getResponseCode()` | String | Response code from gateway |
| `getErrorCode()` | String | Error code (ESS-XXX) on failure |
| `getErrorMessage()` | String | Human-readable error message |
| `getEnCryptedPath()` | String | Encrypted path (from getEncryptedPath()) |
| `getSignerCertificateInfo()` | SignerCertificateInfo | **LATEST (5.8)** — parsed signer certificate (Phase 2); null when absent or unparsable |

---

### ReturnDocument

Per-document result contained in `eSignServiceReturn.getReturnDocuments()`.

| Getter | Return Type | Description |
|--------|-------------|-------------|
| `getSignedDocument()` | String | Base64-encoded signed PDF |
| `getSignedData()` | String | Raw signed data |
| `getSignedXML()` | String | Signed eMandate XML (EMANDATE input type only; null otherwise) |
| `getDocumentHash()` | String | Document SHA-256 hash |
| `getDocId()` | int | Document ID (1-based index) |
| `getDocInfo()` | String | Document info string |
| `getDocURL()` | String | Document URL |
| `getPreSignedDocument()` | String | Pre-signed document data |
| `getInputType()` | eSign.InputType | PDF, HASH or EMANDATE |
| `getStatus()` | int | 1 = success, 0 = failure |
| `getErrorCode()` | String | Per-document error code |
| `getErrorMessage()` | String | Per-document error message |

---

### Enums

#### `eSign.eSignAPIVersion`

| Value | Description |
|-------|-------------|
| `V2` | API version 2.1 (Aadhaar-based signing) |
| `V3` | API version 3.0 (PAN-based signing, uses ECDSA; supports optional signerID) |

#### `eSign.AuthMode`

| Value | Internal Code | Description |
|-------|---------------|-------------|
| `OTP` | 1 | OTP-based authentication |
| `FingerPrint` | 2 | Fingerprint biometric |
| `IRIS` | 3 | Iris scan biometric |
| `FaceRecognition` | 4 | Face recognition biometric |

#### `eSign.AppearanceType`

| Value | Description |
|-------|-------------|
| `StandardSignature` | Name, reason, location, and timestamp |
| `SignatureImage` | Custom image as signature |
| `OneLiner` | Single line of text |
| `advanceSignature` | Image with left/right side text |
| `ColoredGraphic` | Colored borders with signature info |
| `BackgroundImage` | Image as signature background |

#### `eSign.PageTobeSigned`

| Value | Description |
|-------|-------------|
| `All` | All pages |
| `First` | First page only |
| `Last` | Last page only |
| `Even` | Even-numbered pages |
| `Odd` | Odd-numbered pages |
| `Specify` | Specific pages (use `setPageNumbers()`) |
| `PageLevel` | Per-page custom coordinates (use `setPageLevelCoordinates()`) |

#### `eSign.Coordinates`

| Value | Description |
|-------|-------------|
| `TopLeft` | Top-left corner (25, 725, 145, 785) |
| `TopMiddle` | Top-center (225, 725, 345, 785) |
| `TopRight` | Top-right corner (425, 725, 545, 785) |
| `CenterLeft` | Middle-left (25, 425, 145, 485) |
| `CenterMiddle` | Center (225, 425, 345, 485) |
| `CenterRight` | Middle-right (425, 425, 545, 485) |
| `BottomLeft` | Bottom-left corner (25, 100, 145, 160) |
| `BottomMiddle` | Bottom-center (225, 100, 345, 160) |
| `BottomRight` | Bottom-right corner (425, 100, 545, 160) |

#### `eSign.InputType`

| Value | Description |
|-------|-------------|
| `PDF` | Full PDF document (default) |
| `HASH` | Pre-computed SHA-256 hash only |
| `EMANDATE` | NPCI eMandate XML (pain.009.001.04); result in `ReturnDocument.getSignedXML()` |

#### `eSign.AppreanceRunDirection`

| Value | Description |
|-------|-------------|
| `RUN_DIRECTION_LTR` | Left-to-right text direction |
| `RUN_DIRECTION_RTL` | Right-to-left text direction |

#### `ContentSearch.Position`

| Value | Description |
|-------|-------------|
| `OTL` | Outer Top Left of search text |
| `OTM` | Outer Top Middle |
| `OTR` | Outer Top Right |
| `OBL` | Outer Bottom Left |
| `OBM` | Outer Bottom Middle |
| `OBR` | Outer Bottom Right |
| `ITL` | Inner Top Left |
| `ITM` | Inner Top Middle |
| `ITR` | Inner Top Right |
| `IML` | Inner Middle Left |
| `IMC` | Inner Middle Center |
| `IMR` | Inner Middle Right |
| `IBL` | Inner Bottom Left |
| `IBM` | Inner Bottom Middle |
| `IBR` | Inner Bottom Right |

#### `eSignSettings.LogType`

| Value | Description |
|-------|-------------|
| `AllLog` | All logs: INFO + WARNING + SEVERE (default) |
| `NoDebugLog` | Only WARNING + SEVERE |
| `NoLog` | Logging disabled |

#### `Enums.ImageType`

| Value | Description |
|-------|-------------|
| `SVG` | SVG image format |
| `Other` | Any other image format (PNG, JPG, etc.) |

---

## Error Codes

| Code | Description |
|------|-------------|
| `ESS-100` | Invalid document count. Minimum 1, maximum 5 documents per request. |
| `ESS-103` | Temp folder path is empty, or unable to call eSign URL. |
| `ESS-104` | Empty response from eSign URL, or unable to parse response XML. |
| `ESS-105` | Signature element not found in response, or transaction ID is required. |
| `ESS-108` | Unable to generate signature appearance, temp file not found, unable to read temp file, or only SHA-256 hash is allowed. |
| `ESS-109` | Invalid value for max wait time period (must be >= 1 minute). |
| `ESS-112` | Unable to append signature to document. |
| `ESS-113` | Unable to get document from temp path. |
| `ESS-114` | Transaction ID must be less than 50 characters. |
| `ESS-116` | eMandate XML cannot be signed: empty, not well-formed, not pain.009.001.04, no `Mndt/Dbtr/CtctDtls`, `CtctDtls/Nm` already present, or already signed. Found by `getGatewayParameter()` before the user authenticates; the call reports `ESS-108` as for any document error, and the `ESS-116` code and reason are on the document in `getReturnDocuments()`. |
| `ESS-117` | Unable to build the signed eMandate XML, e.g. the signer certificate has no title (Aadhaar last 4 digits) — PAN-based certificates do not. |
| `ESS-120` | Unable to find content (ContentSearch text not found), or invalid coordinate. |
| `ESS-121` | Invalid ContentSearch parameters: height, width, offset, or position. |
| `ESS-122` | Invalid font size. |
| `ESS-126` | Signature image cannot be empty (required for SignatureImage appearance). |
| `ESS-130` | Invalid Aadhaar number (Encrypted Aadhaar flow). Must be exactly 12 digits with no spaces or separators. |
| `ESS-131` | Invalid certificate (Encrypted Aadhaar flow). CER file not found, not a valid X.509 certificate, or the public key is not RSA. |
| `ESS-132` | Aadhaar encryption failed at runtime (Encrypted Aadhaar flow). Check logs for details. |
| `ESS-999` | Generic/unexpected error. Check `getErrorMessage()` for details. |

---

## Logging

The SDK logs to `{working_directory}/logs/eSign.log` by default.

**Log file properties:**
- **Max size:** 10 MB per file
- **Rotation:** Up to 100 backup files (eSign.log.0, eSign.log.1, ...)
- **Format:** `YYYY-MM-DD HH:mm:ss [LEVEL] [ClassName] Message`
- **Timezone:** IST (Asia/Kolkata)

**Controlling log level:**

```java
// All logs (default)
new eSign(ASPID, url, urlV2, pfx, pass, alias, false, "", 0, 0,
          eSignSettings.LogType.AllLog, 21000);

// Only warnings and errors (production)
new eSign(ASPID, url, urlV2, pfx, pass, alias, false, "", 0, 0,
          eSignSettings.LogType.NoDebugLog, 21000);

// Disable logging completely
new eSign(ASPID, url, urlV2, pfx, pass, alias, false, "", 0, 0,
          eSignSettings.LogType.NoLog, 21000);
```

| LogType | Levels Logged | Recommended For |
|---------|---------------|-----------------|
| `AllLog` | INFO + WARNING + SEVERE | Development, debugging |
| `NoDebugLog` | WARNING + SEVERE | Production |
| `NoLog` | None | Performance-critical environments |

---

## Building from Source

This is an Apache Ant project targeting Java 8.

### Prerequisites

| Tool | Version | Notes |
|---|---|---|
| JDK | 8 or higher | Must be JDK, not just JRE. Verify with `javac -version` |
| Apache Ant | 1.9 or higher | Download from https://ant.apache.org. Verify with `ant -version` |

> **Note:** All dependency JARs are already included in the `lib/` folder of the repository. No manual dependency download is required.

### Build Steps

**1. Clone the repository**
```bash
git clone https://github.com/emudhra-integration-sdk/java-esign-sdk.git
cd java-esign-sdk
```

**2. Build the JAR**
```bash
ant clean jar
```

**3. Verify the output**

The built JAR will be at:
```
dist/eSignASPLibrary5_14.jar
```

### Common Build Errors

**`Unable to find JAR` or `\lib\batik-all-1.13.jar does not exist`**

This means the dependency paths in `nbproject/project.properties` are not pointing to the `lib/` folder correctly. Verify the following entries exist and use relative paths:

```properties
file.reference.batik-all-1.13.jar=lib\\batik-all-1.13.jar
file.reference.commons-io-2.4.jar=lib\\commons-io-2.4.jar
file.reference.org.w3c.dom.svg-1.1.0.jar=lib\\org.w3c.dom.svg-1.1.0.jar
file.reference.xmlgraphics-commons-2.4.jar=lib\\xmlgraphics-commons-2.4.jar
```

If you see absolute paths like `D:\env\eSign\lib\...` in that file, replace them with the relative `lib\\` paths shown above.

**`ant: command not found`**

Apache Ant is not installed or not on your PATH. Download it from https://ant.apache.org, extract it, and add the `bin/` directory to your system PATH.

**`javac: command not found` or `No compiler is provided`**

A JRE is installed instead of a JDK. Install JDK 8 or higher and ensure `JAVA_HOME` points to the JDK directory.

### Using the JAR

Once built, add `dist/eSignASPLibrary5_14.jar` and all JARs from the `lib/` folder to your project's classpath.
