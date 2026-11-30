# amplify-autopost-cards

Public image cards for Amplify AI social posts. Buffer fetches post images from a public web address,
so the cards live here.

**Images only.** No text files with personal data, no code, no post drafts. A pre-push guard refuses any
file that is not `.png`, `.jpg` or `.jpeg` (this README is the one exception).

Do not rename or delete a card that a scheduled post uses: Buffer fetches the image again when it
publishes, and a missing image makes the post fail.
