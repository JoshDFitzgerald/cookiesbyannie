# Cookies by Annie

Annie's cookie shop site. The whole site is `index.html`, with no build step. Open it in a browser to preview it.

## Things to edit

In the `<script>` in `index.html`:

- `ORDER_URL`: where orders are sent, such as a Formspree form link. Blank means demo mode, and nothing is sent. Photos people add aren't included yet
- `EMAIL`, `INSTAGRAM`, `TIKTOK`: blank for now, so the site shows placeholders
- `TIERS`: prices per cookie
- `YEAR_ROUND` and `HOLIDAYS`: occasions, with their colors and designs

## Before taking orders

- Connect `ORDER_URL` and send a test order
- Fill in the contact details above
- Add Annie's Arizona cottage food registration number, ingredients and the state's home kitchen notice
- Swap the drawings for photos

## Publishing

GitHub Pages: Settings > Pages > Deploy from a branch > `main`, `/ (root)`. Every push to `main` updates the site.
