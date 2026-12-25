# Bangla AI Agent Ultra
বাংলা ভয়েস সহকারী ও অ্যাপ কন্ট্রোল PWA — no build step.

## Deploy (GitHub + Vercel)
1. GitHub-এ `bangla-ai-agent-ultra` নামে Public repository তৈরি করুন।
2. এই ফোল্ডারের সব ফাইল repository root-এ upload/push করুন।
3. Vercel → Add New → Project → Import Git Repository।
4. Framework Preset: Other; Build Command ফাঁকা; Output Directory `.`; Deploy।
5. Vercel-এর HTTPS URL Android Chrome-এ খুলুন।

## Android install
Chrome → HTTPS URL → ⋮ → Add to Home screen / Install app। Microphone permission Allow করুন।

## Gemini
Google AI Studio থেকে API key তৈরি করে Settings-এ পেস্ট → Key সেভ করুন → Key টেস্ট করুন। Key localStorage-এ থাকে; shared/public device-এ রাখবেন না। Public production app-এর জন্য secure server-side proxy ব্যবহার করা উচিত।

## Voice
Android Chrome-এর SpeechRecognition availability device/browser অনুযায়ী বদলায়। Output voice না পেলে Android Settings → Text-to-speech output → Google Speech Services → Install voice data থেকে বাংলা voice data ইনস্টল করুন।

## Logs / integrations
CSV export local. Google Sheets/Notion auto logging-এর জন্য OAuth ও server-side integration প্রয়োজন; এই static build-এ account connection নেই।
Zapier Catch Hook payload:
```json
{"date":"2026-12-25","time":"17:00:00","command":"YouTube এ গান চালাও","action":"YouTube search opened","notes":"voice command"}
```
Zapier workflow: Catch Hook → Google Calendar event → Google Tasks task → Sheets/Notion row → Gmail summary. Webhooks ও multi-step automation paid plan চাইতে পারে। Browser থেকে webhook secret প্রকাশ করা নিরাপদ নয়; server-side relay ব্যবহার করুন।
