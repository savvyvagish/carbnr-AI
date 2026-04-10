# 🌿 Carbnr AI

Hey Judges! 👋 First off, thanks for taking the time to review our project. 

This is **Carbnr AI** — a fast, highly-visual auditing tool designed to tackle a problem hiding in plain sight: **the environmental impact of the internet.**

Most people don't realize that the internet accounts for roughly **~3.7% of global greenhouse gas emissions** (that's similar to the entire airline industry!). Every megabyte transferred requires servers, networks, and end-user devices to pull electricity. We wanted to build something that makes this abstract concept tangible, emotional, and actionable for developers and businesses.

## What it does

Carbnr AI lets you plug in any Website URL and instantly see its ecological footprint.

Behind the scenes:
1. **Google PageSpeed API** slices open the website architecture to grab page weight, render speed, and network requests.
2. We run that data through standardized carbon-footprint algorithms to generate a **Sustainability Grade** and map it to physical-world equivalents (e.g., "This site costs 142 km of EV driving per year").
3. **Gemini 3.1 Flash API** acts as the eco-consultant. It consumes the raw metrics and generates 3 hyper-actionable, severity-ranked developer suggestions to slim down the site's footprint.
4. **Compare Mode**: You can audit your website against a competitor side-by-side to see who is greener!

## The Design Philosophy

We wanted this to feel premium — like a native Apple application — not just another hackathon prototype. 
*   **Zero Jitter**: Custom physics-based `ease-out` animations map to score variables.
*   **Zero Bloat**: The core system is almost entirely a standalone, hyper-optimized UI layer. 
*   **Tangent Free**: Rather than writing obscure metrics, we deliberately translated emissions into terms stakeholders actually care about (number of smartphones charged, cups of tea boiled, trees needed to offset).

## 🚀 How to Run Locally

Because we prioritized a lightning-fast, zero-friction delivery, there is no heavy `npm install` or massive build step required to view the UI.

1. Clone this repository.
2. Create a file named `env.js` in the root folder.
3. Paste in your API Key like this:
   ```javascript
   window.ENV = {
     GOOGLE_API_KEY: 'YOUR_API_KEY_HERE'
   };
   ```
4. Double click `index.html` to open it right in Chrome/Edge/Safari. 

*(Note: We didn't upload our `env.js` file for obvious security reasons, but the app has a fallback `env.example.js` showing you exactly what to do!)*

---

**Thank you for your time, and enjoy the audit!** Let's build a faster, greener web.
