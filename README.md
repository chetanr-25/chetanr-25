<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/metro-dark-mobile.svg" />
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/metro-light-mobile.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="./assets/metro-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/metro-light.svg" />
  <img alt="Metro map of Chetan Ramrakhya's TypeScript and Python work" src="./assets/metro-light.svg" width="100%" />
</picture>

Hi, I'm Chetan, a B.Tech CSE student. I enjoy building clean, user-focused projects, mostly for the web, and I'm learning Python and machine learning.

## AI-annotator

Turning a static math question slide and teacher audio into an annotated lesson video normally takes manual editing. I built a five-stage Python pipeline that transcribes narration with Faster-Whisper, detects slide text and free writing zones with EasyOCR, plans speech-synced annotations with Gemini, and renders vector-style strokes onto a 1080p MP4 via PyCairo and FFmpeg. I also added a Streamlit interface for uploading slides and audio, inspecting transcripts, editing annotation JSON, and downloading the finished video.

Python, Faster-Whisper, EasyOCR, Google Gemini API, OpenCV, PyCairo, FFmpeg, Streamlit, Docker.

[Code](https://github.com/chetanr-25/AI-annotator)

## HealthGuard AI

Expectant parents often have to track vitals, medications, prenatal appointments, and emergency information across separate apps and notes. I built a Next.js web workspace backed by Supabase and Clerk where users can log six vital signs, manage medication schedules and adherence, track appointments, and keep emergency checklists in one place. I also integrated Google Gemini for pregnancy education Q&A, smart medication suggestions, and a risk assessment breakdown.

Next.js, TypeScript, React, Tailwind CSS, Supabase, Clerk, Google Gemini API, Vercel.

[Code](https://github.com/chetanr-25/HealthGuard-main) · [Live demo](https://health-guard-main.vercel.app)

## FASAL

Planning crops and estimating fertilizer or pesticide schedules requires weighing local weather, soil conditions, and past harvests together. I built a mobile-first, bilingual Hindi and English web prototype where users enter a pincode, farm area, and recent crops to view crop suggestions with investment and return breakdowns. It uses mock weather, soil, and crop datasets alongside a farming Q&A chat panel.

React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Supabase.

[Code](https://github.com/chetanr-25/fasal-samarthya)

## Open source

I had a small pull request merged in [microsoft/vscode#288651](https://github.com/microsoft/vscode/pull/288651), removing a redundant helper in `src/vs/base/browser/domStylesheets.ts` so dynamic stylesheet rule access returns a consistent type.

## Right now

HealthGuard AI is open to Winter of Code Social contributors — browse open tasks on the [HealthGuard-main issues page](https://github.com/chetanr-25/HealthGuard-main/issues).

---

[LinkedIn](https://www.linkedin.com/in/chetan-r25/) · [Email](mailto:ramrakhyachetan04@gmail.com)
