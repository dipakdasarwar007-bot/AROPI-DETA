# आरोपी फोटो शोध V2

या आवृत्तीत:
- Room permanent database
- नाव/केस नंबर/OCR text search
- फोटो add
- Delete
- Remarks
- OCR साठी ML Kit dependency तयार आहे

### वापरणे
ZIP extract करा → Android Studio → folder Open → Gradle Sync → Run.

### पुढील टप्पा
या V2 मध्ये OCR library जोडलेली आहे; प्रत्यक्ष फोटोमधून OCR text काढण्यासाठी image processing flow पुढील UI मध्ये जोडता येईल.
Face matching साठी स्वतंत्र face-embedding/model pipeline आवश्यक आहे; चुकीची ओळख टाळण्यासाठी तो human-review सह वापरणे योग्य आहे.
