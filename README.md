# structora-hub
Structora Hub – construction &amp; consultancy website, Tirupati. WhatsApp + call lead form. Pure HTML/CSS/JS.
Structora Hub
Your Dream Home – Our Responsibility
Lead-generation website for Structora Hub – Building Constructions & Consultancy, serving Tirupati, Renigunta, Chandragiri, Srikalahasti and nearby areas. Written in Telugu + English. Built to bring in WhatsApp chats, phone calls, site visits and free budget-estimation requests.
Features
Single-file site: pure HTML, CSS and JavaScript. No frameworks, no build step.
Photos and logo are embedded in index.html, so there is no images folder to manage.
Sections: Hero, Why Choose Us, Services, Construction Process, Project Showcase, Trust, Free Estimation Offer, Lead Form, Contact.
Two contacts (Harsha and Subbu Reddy), each with Call and WhatsApp buttons. Top bar, mobile bottom bar, floating buttons, contact cards and footer all have them.
Lead form with validation (Indian mobile: /^[6-9]\d{9}$/).
Contact preference: WhatsApp, Phone Call or Both. Each opens the right flow and always shows a fallback, so there is no dead end.
WhatsApp lead message is pre-filled, and the last lead is saved in the browser (localStorage key structora_last_lead).
Mobile first, with sticky bottom bar and floating buttons.
SEO: title, description, keywords, Open Graph, Twitter Card, canonical URL, LocalBusiness and GeneralContractor schema.
Accessible: semantic HTML, ARIA labels, keyboard navigation, focus states, reduced-motion support.
Files
File
Purpose
index.html
The complete website
og.jpg
Preview image shown when the link is shared on WhatsApp and social media
Run locally
Open index.html in any browser. No install needed.
Deploy (free)
GitHub Pages
Repo Settings → Pages.
Source: Deploy from a branch, branch main, folder / (root).
Save. The site is live in about a minute.
Cloudflare Pages
Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git.
Select this repo. Leave the build command empty and the output directory as /.
Deploy.
Vercel's free Hobby plan is for non-commercial use only. For a business site, use Cloudflare Pages or GitHub Pages, or Vercel Pro.
Customize
Phone numbers: search 7097797771 and 9493537783 in index.html and replace them. They appear in links (tel: and wa.me) and in the page schema.
Domain: after deploying, find-and-replace structora-hub.pages.dev with your real link. It is used in the canonical link, share tags and schema.
Text: edit the HTML directly. Telugu lines use the .te class.
Colors: change the variables at the top of the <style> block (--navy, --gold, --sand).
Contact
Name
Call
WhatsApp
Harsha
7097797771
Chat
Subbu Reddy
9493537783
Chat
Tirupati & surrounding areas only.
License
© Structora Hub. All rights reserved.
