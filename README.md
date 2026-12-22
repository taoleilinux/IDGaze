<div align="center">

# IDGaze

**Thai ID card OCR API. Photo in, structured JSON out.**

**English** | [简体中文](README.zh-CN.md)

[Website](https://idgaze.com) · [Try it online](https://idgaze.com/try) · [Docs](https://idgaze.com/docs) · [Pricing](https://idgaze.com/pricing)

</div>

---

## What it does

Send a photo of a Thai national ID card. Get back the fields as clean JSON: ID number, names in Thai and English, date of birth, address (split into parts), issue and expiry dates, religion, laser code and more. Front and back are both supported, and the side is detected for you.

## Why IDGaze

- **Fast.** About 0.40 s for the front, 0.15 s for the back.
- **Works on real photos.** Tilted, off-center or cropped cards are straightened and read. No special scanner needed.
- **Structured, not just text.** Addresses come split into house number, village, road, sub-district, district, province and postal code.
- **Checks built in.** Optional validation of the ID number check digit and the laser code.
- **Confidence scores.** Every field has its own score, so you can decide what to review by hand.
- **Pay only for success.** You are charged only when a card is read successfully. Failed calls are free.
- **We do not store your images or results.** Nothing is kept after the response is sent.
- **Simple integration.** One endpoint, one API key. Upload a file or send Base64.

## Accuracy

Measured on our own test set of **185 real Thai ID card fronts**, hand-labelled and compared field by field with the API output (28 response fields, 5,160 values).

| | |
|---|---|
| **Overall field accuracy** | **99.71%** (5,145 of 5,160 values correct) |
| **Whole-card accuracy** | **95.14%** (176 of 185 cards had all 28 fields correct) |
| **Fields at 100%** | 21 of 28 |
| **Lowest field** | 98.38% (card serial number) |

### Per-field accuracy

| Group | Field | Accuracy | Correct / Samples |
|---|---|---:|---:|
| ID | ID number (`id_number`) | **100%** | 185 / 185 |
| Name | Title (Thai) (`th_title`) | **100%** | 185 / 185 |
| Name | Name (Thai) (`th_name`) | 98.92% | 183 / 185 |
| Name | First name (Thai) (`th_fname`) | 98.92% | 183 / 185 |
| Name | Last name (Thai) (`th_lname`) | 98.92% | 183 / 185 |
| Name | Title (English) (`en_title`) | **100%** | 185 / 185 |
| Name | Name (English) (`en_name`) | 98.92% | 183 / 185 |
| Name | First name (English) (`en_fname`) | **100%** | 185 / 185 |
| Name | Last name (English) (`en_lname`) | 98.92% | 183 / 185 |
| Dates | Date of birth (Thai) (`th_dob`) | **100%** | 185 / 185 |
| Dates | Date of birth (English) (`en_dob`) | **100%** | 185 / 185 |
| Dates | Issue date (Thai) (`th_issue`) | **100%** | 185 / 185 |
| Dates | Issue date (English) (`en_issue`) | 98.92% | 183 / 185 |
| Dates | Expiry date (Thai) (`th_expiry`) | **100%** | 185 / 185 |
| Dates | Expiry date (English) (`en_expiry`) | **100%** | 185 / 185 |
| Address | Address (`address`) | **100%** | 185 / 185 |
| Address | House no. (`house_no`) | **100%** | 185 / 185 |
| Address | Moo (village no.) (`village_no`) | **100%** | 185 / 185 |
| Address | Village (`village`) | **100%** | 185 / 185 |
| Address | Alley (`alley`) | **100%** | 185 / 185 |
| Address | Soi (`lane`) | **100%** | 185 / 185 |
| Address | Road (`road`) | **100%** | 185 / 185 |
| Address | Sub-district (`sub_district`) | **100%** | 185 / 185 |
| Address | District (`district`) | **100%** | 185 / 185 |
| Address | Province (`province`) | **100%** | 185 / 185 |
| Address | Postal code (`postal_code`) | **100%** | 185 / 185 |
| Other | Religion (`religion`) | **100%** | 165 / 165 |
| Other | Card serial number (`serial_number`) | 98.38% | 182 / 185 |

> **How to read this.** A field counts as correct when it equals the hand label, and a field that is correctly empty also counts as correct. Village, alley, soi and road are blank on many cards (alley appeared on only 1 of the 185), so their rates say little about how well those fields are read when present. The test set is self-collected, small, and not third-party certified; it is not a public benchmark. Your photos will differ, so please try your own samples. See the [accuracy page](https://idgaze.com/accuracy) for the same figures.

### Speed

Average server-side processing time: **front ≈ 0.40 s, back ≈ 0.15 s** per card. This excludes network transfer.

## Pricing

| | |
|---|---|
| **Free every month** | 50 calls |
| **Registration month** | 100 free calls |
| **After that** | From ¥0.10 per call, down to ¥0.03 as volume grows |

Billed by natural month (UTC+8). No subscription and no minimum. See the [pricing page](https://idgaze.com/pricing) for the full tiers.

## Quick start

1. Create an account at [idgaze.com](https://idgaze.com) and get an API key.
2. Send a request:

```bash
curl -X POST https://api.idgaze.com/v1/ocr/thai-id \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "file=@thai_id_front.jpg"
```

Optional fields: `side` (`front` / `back`, auto-detected if omitted) and `id_check` (`true` to validate the ID number and laser code).

To send Base64 instead, post JSON with an `image_base64` field.

Images: JPEG, PNG or WebP, up to 20 MB, 300 to 8192 px per side.

Full reference and sample responses: **[idgaze.com/docs](https://idgaze.com/docs)**

## Try it without signing up

Open **[idgaze.com/try](https://idgaze.com/try)** to see sample results on example cards. Upload your own photo after a quick sign-in.

## Contact

Questions, custom needs or volume pricing: **IDGaze@163.com**

---

<div align="center">

**[idgaze.com](https://idgaze.com)**

</div>
