
# 💎 Life Row Records: The "Fill in the Blanks" Guide

Welcome to your new site! I've set up the code so you just need to swap out specific parts to make it yours. Here is your step-by-step checklist.

---

## Step 1: Your Photos 📸
All your images should be uploaded somewhere (like Imgur, Dropbox, or your own server) so you have a "Direct Link" ending in `.jpg` or `.png`.

1.  **Artists**: Open `pages/Artists.tsx`. Look for `imageUrl: 'https://picsum...`. Replace that link with your artist's photo link.
2.  **Blog**: Open `pages/Blog.tsx`. The images are automatically generated for now using `picsum.photos`. To use your own, replace the `src` attribute inside the `<img>` tag with your URL.

---

## Step 2: Your Traktrain Player 🎹
1.  Go to your Traktrain dashboard and get your **Embed Player Code**. It usually looks like `<iframe src="... "></iframe>`.
2.  Open `pages/Home.tsx`.
3.  Scroll down to the `{/* Traktrain Embed Container */}` section.
4.  Delete the `<div>` I made (the one with the loading animation) and paste your `<iframe ...>` code directly there.
5.  Set the width to `100%` and height to `450` (or whatever fits best).

---

## Step 3: Your Text ✍️
1.  **Artist Bios**: In `pages/Artists.tsx`, change the text inside `bio: '...'` and `name: '...'`. Remember to keep the `//` at the end of names to keep the Adult Swim vibe!
2.  **Blog Posts**: In `pages/Blog.tsx`, you can change the `title`, `excerpt`, and `category`.
3.  **Contact Info**: In `pages/Contact.tsx`, swap out `vibe@lifero.xyz` with your actual email address.

---

## Step 4: The Email List 📧
1.  The popup is set to appear **2.5 seconds** after a visitor arrives.
2.  Currently, it just shows a "Thank You" message. To actually collect emails, you can connect this to a service like Mailchimp or Formspree.
3.  In `components/EmailPopup.tsx`, find the `handleSubmit` function. You can add a `fetch` call there to send the data to your email provider.

---

## Step 5: Connecting to GitHub & Netlify (Free Hosting)
This is the easiest way to get your site live for free.

1.  **GitHub**: Create a free account. Create a new "Repository" and upload all these files.
2.  **Netlify**: Create a free account. Click **"Add new site"** -> **"Import an existing project"**.
3.  **Authorize**: Connect your GitHub. Select your repository.
4.  **Deploy**: Netlify will handle the rest. Your site will be live at a link like `your-site-name.netlify.app`.

---

## Pro-Tip: Adding More Artists
To add a 5th, 6th, or 7th artist, just copy one of the "objects" inside the `mockArtists` array in `pages/Artists.tsx` (the text between `{` and `}`), add a comma after the last one, and paste it. Change the info, and the website will automatically add the new profile for you!
