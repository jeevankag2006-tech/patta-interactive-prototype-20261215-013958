PATTA — WORKORA UI/UX TASK 7
============================
Files:
  figma-plugin/manifest.json + code.js : local Figma Design development plugin.
  Patta_Interactive.html : standalone interactive browser prototype, exact kit artwork.
  Patta_Walkthrough.mp4 : 64-second automated browser walkthrough (not a Figma Present recording).
  Patta_Preview.png : browser preview.
  Automated_Browser_Test.txt : 17 actual automated browser checks; no fabricated human testing.

FIGMA SETUP (desktop Figma on macOS/Windows)
1. Extract this ZIP into a permanent folder. Open the Figma Design draft:
   https://www.figma.com/design/H9mIY1ERD7EJ27kMzQc2hK
2. In the Figma desktop app, open Plugins > Development > Import plugin from manifest.
   Select figma-plugin/manifest.json. If Figma requires a locally registered plugin ID,
   create a new development plugin and replace its generated code.js with this code.js.
3. Run Patta — Workora Task 7 Builder from Plugins > Development. It makes a NEW page.
   Select “01 • Onboarding 1”, switch to Prototype and set a flow starting point if
   not already set. Click Present. Verify the connections and visual layout yourself.
4. Use Share prototype to set Anyone with the link can view and copy the prototype URL.
   A design draft URL is not the final prototype link. This builder was syntax checked
   but could not be executed in Figma because the connected account hit a tool-call limit.
5. Record the native Figma Present flow for 1–3 minutes (Mac: Shift+Command+5).
6. Put the actual prototype link into figma-link.txt and the recording into a Google
   Drive folder; set Anyone with the link can view. Check in an incognito window.

INTERACTION PLAN (from task kit)
1. Onboarding 1/2: drag left -> next, Push from right, 320 ms.
2. Next / Skip / Get started -> next or Home, Push, 300–320 ms.
3. All plant cards: hover -> mint and green border, Smart Animate, 200 ms.
4. Peace lily whole card -> detail, Push, 300 ms.
5. Sort -> overlay, Dissolve 200 ms, click outside to close.
6. Detail Back -> Home, Push, 300 ms.
7. Remind me switch -> On/Off, Smart Animate, 200 ms.
8. Log watering -> matching sheet state slides up and dim fades, Smart Animate, 300 ms.
9. Amount chips -> exclusive variant selection, Smart Animate, 200 ms.
10. Save -> Watered confirmation, Dissolve 300 ms.
11. After 1.5 seconds -> updated detail, Dissolve 300 ms.

NOTE: Browser implementation passed automated verification; Figma builder needs native
verification. The kit requires real usability tests with three people, which have not
been performed. The sample version 1 results are not new testing evidence.
