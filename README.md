AUBE — Student Robotics Network
AUBE is a nonprofit, student-run robotics network based in Delhi NCR, India. This repository contains the static website for introducing AUBE, showcasing its focus areas and student projects, sharing awards and recognition, and directing interested students to the membership interest form.

Website: https://aube-robotics.org/
Contact: aube.intiumfuturi@gmail.com
Region: Delhi NCR, India
Overview
The website includes:
- A landing page describing AUBE and its student-run structure.
- Sections for the network's focus areas, recent student projects, and awards.
- Calls to action linking to the AUBE interest form.
- Separate privacy policy and terms and conditions pages.
- Responsive navigation for smaller screens.
- Favicon assets for browser tabs and Apple touch icons.
- A blueprint-inspired visual design with a light grid background, technical typography, and a restrained navy-and-copper palette.
Project structure
.
├── index.html          # Main landing page
├── privacy.html        # Privacy policy
├── terms.html          # Terms and conditions
├── styles.css          # Shared layout, typography, and responsive styles
├── script.js           # Mobile navigation behaviour
├── favicon.ico         # Browser favicon
├── favicon-32.png      # 32 × 32 PNG favicon
├── favicon-180.png     # Apple touch icon
└── aube-logo.png       # Referenced by the HTML; add this image to the project
Asset note: The supplied index.html, privacy.html, and terms.html reference aube-logo.png, but that file was not included with the supplied project files. Add the AUBE logo image at the project root, or update the image paths in those HTML files.

Run locally
This is a static website and does not require a build step or package installation.
1. Keep the HTML, CSS, JavaScript, and image assets in the same directory, preserving the filenames used by the pages.
2. Add the missing aube-logo.png asset (or update its references).
3. Open index.html in a browser.
For a local HTTP server, you can use Python:
python -m http.server 8000
Then visit http://localhost:8000.
Main pages and navigation
index.html
The home page contains:
- About AUBE
- Focus areas: robotics, AI and machine learning, programming, electronics, project management, and problem solving
- Recent student projects
- Awards and recognition
- Join AUBE / interest-form links
privacy.html
Describes the information collected through the Google Forms interest form and direct email, how AUBE uses it, who can access it, retention, and how people can request correction or deletion.
terms.html
Covers website use, membership and participation expectations, project and workshop safety, external links, disclaimers, and governing law.
Technology
- HTML5 for page structure and content
- CSS3 for styling, layout, animation, and responsive behaviour
- Vanilla JavaScript for the mobile navigation toggle
- Google Fonts: IBM Plex Sans, IBM Plex Sans Condensed, and IBM Plex Mono
The site uses no frontend framework and has no build pipeline.
External services
- Google Forms: The join buttons link to the AUBE interest form hosted by Google Forms.
- Google Fonts: Font files are loaded from Google Fonts.
- Umami Analytics: index.html currently includes the Umami tracking script.
Before publishing
- Add the missing aube-logo.png file or change the logo image references.
- Check that the Google Forms URL points to the intended live application form.
- Confirm that all listed projects, awards, dates, and organisational descriptions are current and accurate.
- Test the site on mobile and desktop, including the mobile navigation and all footer links.
- Review the privacy-policy wording against the site's actual behaviour.
Privacy-policy implementation check
The current privacy policy says the website does not run analytics scripts or collect information automatically. However, index.html loads an Umami Analytics script. Confirm whether this analytics script is intended to remain. If it is, update the privacy policy to accurately describe the analytics data and relevant settings; if it is not, remove the script from index.html.
Accessibility and motion
The pages include a skip-to-content link, labelled navigation, descriptive image alternative text, visible keyboard focus styling, and a reduced-motion media query for animations and smooth scrolling. Continue to check new content for keyboard accessibility, meaningful alternative text, and sufficient contrast.
Contact
For questions about AUBE or the website, contact:

aube.intiumfuturi@gmail.com
