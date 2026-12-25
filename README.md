# Wishpost

A small, static greeting card maker. Choose Christmas, New Year or Onam. Write a message in any language, or start with English, German or Malayalam suggestions. Add a place and family members if you like. Preview the recipient's experience before sharing.

## Use

1. Enter a recipient and sender. You can make one wish per person or household.
2. Choose whether to include a name game. With a place, partner, child, sibling or parent, the game also asks one question. It is always skippable.
3. Choose **Share wish**. On a published site you can copy the link, share it through your device if supported, or save the card as a PNG. A recipient can make a new card from a blank form.
4. To make several cards, choose **Make another wish**. This keeps only your name, occasion and language preference.

## Publishing on GitHub Pages

Upload the extracted files to the root of a fresh public repository. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. Use the published Pages address to create links. Keep that address and the version 1 link reader stable so old links keep working.

There is no build step. The entire app, fonts, artwork and audio are in index.html. You can open it in a browser to test locally and save images, but a local preview link works only on the same device with the same file or server. Share public URLs only from a published copy.

## Privacy

The app starts blank. It does not submit form entries to a database. The text and optional details are encoded in the part of the address after #. This is not encryption. A person with the link can read, copy or alter all its details. The quiz does not verify identity. Use nicknames when appropriate and avoid sensitive or identifying details about children. Share privately. A PNG contains the rendered greeting, which can include family names and place. Remove details from the form if you do not want them on the card.

Each URL is a snapshot. Later changes to the form do not update a sent URL. There is no per-link recall. Browser history and chat applications may retain shared links. Normal web host request logging can still apply.

## Assets

Font notices are included in FONT-LICENSES.txt and in the page. The site uses embedded Santa artwork, an instrumental arrangement of Jingle Bells, two instrumental loops and canvas illustrations. No third-party scripts or remote asset requests are needed.
