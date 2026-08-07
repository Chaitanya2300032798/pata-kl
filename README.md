# PataAI — AI Location Intelligence for Last-Mile Delivery
> **Track 1 &bull; Location Intelligence for Last-Mile Logistics in India**

![PataAI Hero](https://images.unsplash.com/photo-1526778548025-fa2f459cd5c1?auto=format&fit=crop&w=1200&q=80)

---

## 1. Executive Summary & Problem

Indian delivery addresses are notoriously messy free text, containing:
* **Landmark-based directions**: e.g., *"opposite Ganesh Mandir"*, *"behind Sai Baba Temple"*, *"near HDFC ATM"*, *"nr Metro Pillar 42"*
* **Informal colony & sub-locality names**: without standardized postal nomenclature
* **Incorrect or conflicting PIN codes**: e.g., an address stating *"Mumbai"* but bearing PIN `560001` (Bengaluru)
* **Spelling variations & Indian abbreviations**: `opp`, `nr`, `rly stn`, `apts`, `soc`, `bldg`, `flr`
* **Hinglish & directional phrasing**: *"Gali No 4, Purani Basti, Peeche Wali Gali"* (rear alley)
* **Transliterated Indian languages & regional scripts**: Devanagari numerals (`०-९`), Marathi/Hindi (`घर नं १२, मारुती मंदिरा समोर`)
* **Incomplete house/street numbers**: requiring relative spatial grounding

### Why Generic Geocoders Fail
Generic geocoders either snap to the broad centroid of a 6-digit postal code (hundreds of meters or kilometers off) or silently guess an arbitrary coordinate without explainability. A delivery partner handling 60–100 drops a day loses valuable time: making phone calls, circling blocks, or marking parcels *"Customer Not Available"*.

### The PataAI Solution
**PataAI** resolves messy Indian addresses into structured, validated, accurately geocoded coordinates by grounding them against **real OpenStreetMap landmarks** and cross-verifying them with **official Indian PIN code reference records** without hallucinated certainty.

---

## 2. Multi-Stage AI & Deterministic Architecture

```mermaid
graph TD
    A[Messy Indian Address] --> B[Language Normalizer & Script Detector]
    B --> C[Address Parser Agent]
    C --> D[Pincode Ground Truth Validator]
    D --> E[OpenStreetMap Overpass POI Resolver]
    E --> F[Multi-Candidate Ranker]
    F --> G[Self-Verification & Guardrail Check]
    G --> H[Final Geocode + Confidence Score + Audit Trail]

    subgraph Data Sources & Ground Truth
        D --- DB[(All India Pincode Directory 2025)]
        E --- OSM[(OpenStreetMap Overpass API)]
        E --- Cache[(24hr Spatial TTL Cache)]
    end
```

---

## 3. Why PataAI is More than a Generic Geocoder

| Feature | Generic Global Geocoder | PataAI Last-Mile Intelligence |
| :--- | :--- | :--- |
| **Landmark Grounding** | Ignored or treated as noise | Extracted and matched against OpenStreetMap POIs (temples, ATMs, banks, metro pillars) |
| **PIN Code Cross-Validation** | Blindly trusted or ignored | Validated against 19,000+ postal records; detects geographic contradictions (e.g. Mumbai vs 560001) |
| **Vernacular / Hinglish** | Fails on regional scripts | Normalizes Devanagari digits (`०-९`), Marathi/Hindi directional terms, and common delivery shortcuts |
| **Confidence Scoring** | Opaque single score | Transparent 5-factor deterministic formula (Pincode 25%, Locality 25%, Landmark 25%, Geocoder 15%, Completeness 10%) |
| **Candidate Ambiguity** | Returns 1 silent guess | Generates & ranks Candidate A, Candidate B, Candidate C with explainable reasoning |
| **Explainability & Evidence** | Black box | "Why this location?" checklist with distance to landmark & source |
| **Auditability** | Replaces user input | Immutable audit log of every transformation side-by-side with original text |
| **DPDP Act Privacy** | Often logs raw PII | Transient processing in memory; zero permanent raw address persistence |

---

## 4. Key Capabilities & User Journey

1. **Resolver Page (Primary Demo Screen)**
   - Two-column responsive desktop layout.
   - 7 preloaded real-world Indian address scenarios (Landmark-Relative, PIN code conflict, Hinglish directional, Devanagari script, missing PIN code, commercial POI).
   - Interactive OpenStreetMap Leaflet map with recommended markers, alternate candidates, and nearby POIs.
   - Color-coded confidence score (80–100% Green, 60–79% Amber, 0–59% Red).
   - Strict warning: *"Manual verification recommended — evidence is insufficient."* when certainty cannot be proven.

2. **Batch Processing Engine**
   - Drag-and-drop CSV upload or 1-click sample manifest loader.
   - Bulk resolution with progress tracking and controlled concurrency.
   - Export resolved delivery waypoints to downloadable CSV.

3. **Analytics Dashboard**
   - Telemetry tracking confidence distribution, postal conflict rate, and stage-by-stage processing latency.
   - Common Indian address correction breakdowns.

4. **Architecture & System Design**
   - Detailed walkthrough of specialized cooperating agents vs one giant mega-prompt.
   - Cost & token economics analysis (₹0.004 / deterministic query).

5. **REST API & Developer Console**
   - Interactive OpenAPI-style test console for `POST /api/resolve` and `GET /api/health`.
   - Multilingual integration code snippets (cURL, Python, Node.js).

6. **ROI & Fleet Savings Calculator**
   - Interactive sliders for daily deliveries, RTO rate, and re-attempt costs.
   - Live projection of monthly/annual operational savings and driver call reductions.

---

## 5. Technology Stack

* **Frontend**: Next.js 14+ (App Router), React 18, TypeScript, Tailwind CSS, Lucide Icons.
* **Geospatial & Mapping**: Leaflet, React-Leaflet, OpenStreetMap Carto Tiles, Overpass API.
* **Data Sources**: All India Pincode Directory (19k+ records with centroid coordinates), OpenStreetMap live POI network.
* **AI Provider Abstraction**: Google Gemini 1.5 Flash, OpenAI-compatible endpoint, and 100% deterministic NLP solver for **Demo Mode**.
* **Validation & Security**: Zod runtime schema validation, DPDP log masking, transient memory processing.

---

## 6. Setup & Installation

### Prerequisites
* Node.js v18.0.0 or higher
* npm or yarn

### Quick Start
```bash
# 1. Clone repository
git clone https://github.com/your-org/pata-ai.git
cd pata

# 2. Install dependencies
npm install

# 3. Configure environment variables (Optional — works in DEMO MODE out-of-the-box)
cp .env.example .env.local

# 4. Start local development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 7. Environment Variables (`.env.local`)

```env
# AI Provider ('mock' | 'gemini' | 'openai')
AI_PROVIDER=mock

# Optional Google Gemini API Key
# GEMINI_API_KEY=your_gemini_key

# Privacy & Data Residency
DATA_RESIDENCY_REGION=in-south-1
DPDP_COMPLIANCE_MODE=strict
PERSIST_RAW_ADDRESSES=false
```

---

## 8. API Specification

### `POST /api/resolve`

#### Request Body
```json
{
  "address": "Flat 4B, Shanti Nagar, opposite Ganesh Mandir, near HDFC ATM, Andheri East Mumbai 400059",
  "expectedCity": "Mumbai",
  "expectedPincode": "400059",
  "searchRadius": 1200
}
```

#### Response Body (200 OK)
```json
{
  "id": "pata-177042000-xyz",
  "originalAddress": "Flat 4B, Shanti Nagar, opposite Ganesh Mandir, near HDFC ATM, Andheri East Mumbai 400059",
  "normalizedAddress": "Flat 4B, Shanti Nagar, opposite Ganesh Temple, near HDFC ATM, Andheri East Mumbai 400059",
  "parsed": {
    "flat": "Flat 4B",
    "street": "Shanti Nagar",
    "landmark": "Ganesh Temple, near HDFC ATM",
    "locality": "Andheri East",
    "city": "Mumbai",
    "state": "Maharashtra",
    "pincode": "400059"
  },
  "recommendedLocation": {
    "latitude": 19.1144,
    "longitude": 72.8715,
    "formattedAddress": "Flat 4B Shanti Nagar, Andheri East, Mumbai 400059"
  },
  "confidence": 91,
  "confidenceLevel": "high",
  "scoreBreakdown": {
    "pincodeScore": 25,
    "localityScore": 25,
    "landmarkScore": 25,
    "geocoderScore": 12,
    "completenessScore": 4,
    "total": 91
  },
  "landmarks": [
    {
      "name": "Ganesh Mandir (Shanti Nagar)",
      "category": "temple",
      "distanceMeters": 180,
      "bearing": "NE"
    }
  ],
  "timing": {
    "totalMs": 42.5
  }
}
```

---

## 9. Privacy, Security & DPDP Compliance

* **Data Residency**: Designed for deployment in India AWS `ap-south-1` (Mumbai) / GCP `asia-south1`.
* **Zero Raw Address Persistence**: Raw address strings are processed transiently in memory to compute delivery coordinates and are not stored in database tables.
* **Server Log Masking**: PII such as flat numbers, phone numbers, and recipient details are redacted from server logs.

---

## 10. Hackathon Pitch (8-Minute Presentation Guide)

1. **Problem (1.5 min)**: Show how generic geocoders fail on Indian addresses like *"opp Ganesh temple"* or pin Mumbai addresses to Bangalore because of a wrong PIN code.
2. **Live Resolver Demo (3 min)**: Resolve *"Flat 4B, Shanti Nagar, opp Ganesh Mandir..."* & show live OpenStreetMap POI grounding, 91% confidence score, and the "Why this location?" evidence panel.
3. **Pincode Conflict Demo (1 min)**: Demonstrate *"Navrangpura, Mumbai 560001"* & highlight how PataAI catches the conflict instead of silently guessing.
4. **Architecture & Economics (1.5 min)**: Present the 6 cooperating agents, sub-50ms latency, and ₹0.004/query deterministic cost.
5. **Business Impact (1 min)**: Walk through the fleet ROI calculator showing monthly savings and delivery partner phone call reductions.

---

&copy; 2026 PataAI Inc. Built for Last-Mile Logistics in India.
