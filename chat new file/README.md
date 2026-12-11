# Greenfil Services Limited — Website

A responsive, five-page static website based on the supplied Greenfil desktop design PDFs and the existing homepage starter.

## Pages
- `index.html` — Home
- `about.html` — About Greenfil
- `services.html` — Products and services
- `projects.html` — Selected projects
- `enquiry.html` — Enquiry form and office information

## Run locally
1. Extract this folder.
2. Open the folder in VS Code.
3. Install/use the VS Code **Live Server** extension, then right-click `index.html` → **Open with Live Server**.

No build step or package installation is required. You can deploy the folder directly to Vercel or Netlify as a static site. For Vercel, choose **Other** as the framework preset and leave the build command empty; set the output directory to `.`.

## Functional details
- Responsive navigation with mobile menu.
- All five pages linked through shared navigation and footer.
- Product section anchor links.
- Enquiry form validation and WhatsApp message handoff (the visitor reviews and sends the message in WhatsApp).
- Click-to-call, email and WhatsApp links.
- FAQ accordion on the homepage.

## Contact and enquiry behaviour
- The supplied phone number (`09075802522`), email, office addresses and company details are treated as client-confirmed.
- Every page includes a **Chat on WhatsApp** link that opens a direct conversation with `09075802522`.
- The enquiry form opens that same WhatsApp conversation with the visitor's completed form details pre-filled. The visitor reviews the message and taps **Send** in WhatsApp; the owner can then reply in the chat.
- The enquiry form does not silently send messages or store submissions on a website server.
- The enquiry page includes a map-style visual and a Google Maps search link; it is not a live embedded map.

## Technical
Plain HTML, CSS and JavaScript. No external runtime dependencies. Google Fonts are loaded online; system fallbacks are provided.
