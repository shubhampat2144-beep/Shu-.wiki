Welcome to the Shu- wiki!

Create a complete, functional website for sharing Marathi poems with the following specifications:

**Core Functionality:**
- **Posting Poems:** Only the website owner (authenticated user) can create, edit, and delete posts. Each post is a Marathi poem with a title, the poem text, and optional metadata like date, theme, or author bio. Use secure authentication (e.g., username/password or OAuth) to restrict posting to the owner only.
- **Public Access:** Anyone can visit the site without registration to view poems. No login required for reading.
- **Interactions:** Visitors can like poems (with a counter), share them via social media buttons (e.g., Twitter, Facebook, WhatsApp), and leave comments. Comments should be moderated by the owner to prevent spam.
- **Navigation:** A homepage listing all poems (paginated), with search/filter by title, theme, or date. Individual poem pages for full view and interactions.

**Technical Requirements:**
- **Frontend:** Responsive design using HTML5, CSS3 (with a clean, elegant theme inspired by poetry sites like Medium or Substack—e.g., serif fonts for readability, subtle animations). Ensure full Unicode support for Marathi script (Devanagari).
- **Backend:** Use a simple server-side language like Node.js with Express, or PHP with MySQL for data storage. Include a database to store poems, likes, comments, and user data.
- **Authentication:** Implement JWT or session-based auth for the owner. For visitors, no auth needed.
- **Security:** Basic protections against XSS, SQL injection, and spam (e.g., CAPTCHA on comments). HTTPS mandatory.
- **Hosting:** Suggest deployment on free tiers like Vercel, Netlify, or Heroku for simplicity.

**Design and UX:**
- **Theme:** Minimalist and poetic—white background with black text, optional dark mode toggle. Use images sparingly (e.g., subtle backgrounds or poem illustrations if provided).
- **Mobile-Friendly:** Fully responsive for phones and tablets.
- **Accessibility:** Alt text for images, keyboard navigation, and screen reader support.

**Additional Features:**
- **Analytics:** Basic tracking (e.g., Google Analytics) to see visitor stats.
- **SEO:** Meta tags for each poem page to improve search visibility for Marathi poetry.
- **Customization:** Allow the owner to update site title, bio, and footer via an admin panel.
- **Export/Backup:** Option to export poems as PDF or text files.

Provide the full code (HTML, CSS, JS, and backend scripts), step-by-step setup instructions, and any necessary dependencies. If using a CMS, suggest WordPress with plugins like Restrict Content Pro for auth and WP Social Sharing for interactions. Ensure the site is ready to deploy and test locally.
