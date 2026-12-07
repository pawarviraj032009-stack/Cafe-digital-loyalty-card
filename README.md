# Cafe digital loyalty card

A simple stamp card that works on any phone. No app, no server.

## Put it online with GitHub Pages
1. Create a new repository on GitHub (e.g. `cafe-card`), set to Public.
2. Upload `index.html` (Add file > Upload files) and commit.
3. Go to Settings > Pages. Under "Build and deployment" choose Branch: `main`, folder `/ (root)`, then Save.
4. After a minute your card is live at `https://YOUR-USERNAME.github.io/cafe-card/`.

## Change cafe name, stamps, reward or PIN
Open `index.html` on GitHub, click the pencil icon, and edit the line under "EDIT THESE 4 SETTINGS":

    {"cafe":"viraj cafe","total":10,"reward":"a free coffee","pin":"1234"}

Commit the change. Customers get the new settings the next time they open the card.

## QR code
Open your live link on a phone, tap "Staff only", enter the PIN, open "Make QR code for the counter", paste the link, and save the QR image to print.

## Good to know
- Stamps are saved in each customer's own phone browser. Clearing browser data or changing phones loses the card.
- The PIN is written in the page code, so it only stops casual cheating. For stronger control you need a server and a database.
