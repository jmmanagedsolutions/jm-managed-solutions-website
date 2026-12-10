# J&M Managed Solutions website refresh

## Contents
- Separate pages: Home, About, Managed IT, Business Networking, Hospitality, Air Fibre & Estates, Residential, Contact.
- Shared responsive stylesheet and JavaScript.
- Subtle animated network background on hero sections.
- Subtle page transition on internal navigation.
- Mobile navigation.
- Contact form with corrected line breaks in the pre-filled email.

## Important contact form note
The form currently opens the visitor's email app with a correctly formatted draft. It does **not** send automatically. Direct email delivery needs an email provider and a server-side endpoint (for example, a Cloudflare Worker with a provider API key stored as a secret). Do not put API keys in browser JavaScript.

## Deploy
Upload the contents of this ZIP to the root of the existing GitHub repository, preserving the `assets` folder. Cloudflare should deploy after the connected GitHub branch receives the commit. Test the Cloudflare preview before changing production settings.
