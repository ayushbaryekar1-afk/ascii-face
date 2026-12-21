# ASCII Face Generator

Photo upload karo -> terminal me code type hota hai -> face ASCII me ban jata hai.
**Create Link** dabao -> ek link banta hai jo kisi ko bhi bhej sakte ho. Link kholne par wahi animation chalti hai.

## Files
- `index.html` : poora project (koi server, database ya build nahi chahiye)

## Deploy (GitHub Pages, free, 2 minute)
1. github.com par naya repo banao, naam: `ascii-face` (Public)
2. "Add file -> Upload files" se `index.html` daalo, Commit karo
3. Settings -> Pages -> Source: "Deploy from a branch", Branch: `main`, folder: `/ (root)` -> Save
4. 1-2 minute baad site live: `https://<tumhara-username>.github.io/ascii-face/`

Vercel ya Netlify par bhi chalega: folder drag-and-drop kar do.

## Link kaise kaam karta hai
- Photo kahin upload nahi hoti. Browser me ASCII banta hai.
- Sirf ASCII ka data compress hoke link ke `#v=...` hisse me aa jata hai (~1.5 KB).
- Isliye link ke liye database ya server ki zarurat nahi.

## Limits
- Link lamba hota hai (1500-2500 characters). WhatsApp, Telegram, Instagram DM me chalta hai.
- Link ka preview thumbnail generic dikhta hai (per-photo preview ke liye server chahiye).
- Link me photo ka color nahi jata, sirf Neon ya White style.
- Chrome, Edge, Safari 16.4+, Firefox 113+ chahiye.
