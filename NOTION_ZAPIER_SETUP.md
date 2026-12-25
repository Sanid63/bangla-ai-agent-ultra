# Notion + Zapier setup (ম্যানুয়াল)
## Notion database
1. Notion-এ New page → Table database তৈরি করুন।
2. নাম দিন `Bangla AI Agent Logs`।
3. Properties: Date (Date), Time (Text), Command (Title বা Text), Action (Text), Notes (Text)।
4. আরেকটি page তৈরি করে নাম দিন `Bangla AI Agent Command Hub`।
5. এই কমান্ডগুলো পেজে রাখুন:
   - “YouTube e gaan chalao”
   - “WhatsApp kholo”
   - “Facebook kholo”
   - “TikTok kholo”
   - “Google Maps e Dhaka search koro”
   - “হিসাব করো ২৫০ গুণ ৪”
   - “কল করো ০১XXXXXXXXX”
   - “নোট লিখে রাখো কাল বাজার করতে হবে”
6. Setup: HTTPS URL Chrome-এ খুলুন → Microphone Allow → ⋮ → Add to Home screen → Settings-এ Gemini key save/test → Voice test।
## Zapier Catch Hook
1. Zapier → Create Zap → Webhooks by Zapier → Catch Hook।
2. Copy generated hook URL. URL-টি private রাখুন; browser HTML-এ embed করবেন না।
3. Test payload:
```json
{"date":"2026-12-25","time":"17:00:00","command":"YouTube এ গান চালাও","action":"YouTube search opened","notes":"voice command"}
```
4. পরের actions: Google Calendar event (শুধু reminder/event হলে), Google Tasks task (যদি task হয়), Google Sheets বা Notion database row, Gmail daily summary।
5. Webhooks ও multi-step Zapier workflow paid plan চাইতে পারে। Direct Google/Notion OAuth integration বা self-hosted backend বিকল্প।
