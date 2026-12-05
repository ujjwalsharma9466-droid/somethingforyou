🌹 For My Manzz (Manasvi) — Interactive Apology Website 💌

An interactive, sunlit rose-garden apology web experience crafted specifically for Manasvi (Shona / Bebu / My Manzz), complete with an interactive rose-and-heart backdrop, your exact heartfelt letter, tap-to-reveal promise polaroids, a blooming rose bouquet builder, playful forgiveness buttons, and automatic background music.

✨ Features Included

Enchanted Invitation Gate: Opens with a beating heart wax-seal medallion that releases a shower of rose petals upon tapping.

Interactive Rose & Heart Garden: A sculpted rose-crystal heart surrounded by an orbiting ring of layered roses that can be dragged and spun in any direction, plus falling rose petals and tap-anywhere sparkle bursts.

Handwritten Stationery Letter: Displays your exact heartfelt note with a smooth typewriter reveal (and a "Show Full Note" option to read immediately).

Tap-to-Unlock Promise Polaroids: Four personal vows hidden behind blurred polaroid cards that unblur when tapped.

Interactive Rose Bouquet Builder: Lets her add fresh roses to her bouquet—each tap also adds a new blooming rose into the orbiting garden.

Warm Hug & Rose Shower Controls: Top floating buttons trigger a screen-wide warm rose glow (with gentle mobile vibration) and fresh petal showers.

Playful Forgiveness Finale: Gentle, respectful reactions if she taps "Still Angry 😤" and a celebratory heartfelt modal when she taps "Yes, I Forgive You Bebu 💖🌹".

Automatic Background Music: Plays your song seamlessly in the background with no distracting player UI or switches.

🎵 How to Add Your Song (Deewane - Navaan Sandhu)

Because index.html is a standalone webpage, you just need to link your local .mp3 file so it plays automatically when the page opens:

Place index.html and your audio file (Deewane - Navaan Sandhu (DJJOhAL.Com).mp3) in the same folder.

Rename the audio file to something simple without spaces, such as song.mp3 (recommended for web hosting).

Open index.html in any text editor and find lines 148–150:

<audio id="bg-song" preload="auto" autoplay loop playsinline class="hidden">
  <source src="https://files.catbox.moe/placeholder.mp3" type="audio/mpeg">
</audio>


Replace https://files.catbox.moe/placeholder.mp3 with song.mp3:

<audio id="bg-song" preload="auto" autoplay loop playsinline class="hidden">
  <source src="song.mp3" type="audio/mpeg">
</audio>


Note on Mobile Browsers: Modern browsers (Safari/Chrome on iOS & Android) automatically start audio the very instant the user touches the screen—so the moment she taps the "Open 💖" seal on the welcome card, the song will begin playing smoothly.

🚀 How to Share It With Her

To send her a clean, clickable link on WhatsApp or Instagram:

GitHub Pages (Free & Permanent):

Create a free repository on GitHub, upload index.html and song.mp3, go to Settings → Pages, and enable deployment from the main branch.

Netlify Drop / Vercel (Instant Drag-and-Drop):

Put index.html and song.mp3 inside one folder and drag that folder onto Netlify Drop to get an instant live link in seconds.

Made with love, patience, and hope for a peaceful comeback. 🤍🌹
