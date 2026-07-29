# My Spanish Phrase Bank

A simple, private-by-default flashcard app for Spanish phrases and grammar structures.

## Features

- Add, edit, search and delete phrase cards
- Store natural translation, literal translation, grammar rule, example, tags and personal notes
- Quiz mode
- Export and import JSON backups
- No installation or database required

## Publish with GitHub Pages

1. Create a new public GitHub repository, for example `spanish-phrase-bank`.
2. Upload `index.html` to the root of the repository.
3. Open the repository's **Settings**.
4. Choose **Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then save.
7. GitHub will provide the website address after deployment.

## Important storage note

The app uses your browser's `localStorage`.

- Cards entered on your iPhone will not automatically appear on your laptop.
- Clearing browser data may delete the cards.
- Use **Export JSON** regularly and keep the backup somewhere safe.
- Use **Import JSON** to restore or move the cards to another device.

A later version could use Supabase, Firebase or another database to synchronise cards across devices.
