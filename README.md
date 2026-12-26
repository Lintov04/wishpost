# Wishpost

[Create a wish](https://lintov04.github.io/wishpost/) for Christmas, New Year or Onam. Choose a suggested message in English, German or Malayalam, or write your own in any language.

## One link for several people

1. Choose an occasion and fill in **From**. Use **Add recipients** to paste names separated by commas or line breaks. A couple can share a card if you join their names with `&`.
2. Select a recipient in **Editing**. Add their place and family members under **Add place & family**. For two children, enter `Alex, Sam`. You can separate siblings and parents the same way.
3. Leave **Use this message for everyone** checked to share one message with personalised greetings. Uncheck it to write a different message for each person.
4. Try the preview. Then select **Share one link** and copy the address. Send the same complete link to everyone on the list.

Everyone enters their own name. With the family quiz enabled, the recipient also gets a question if there is a suitable detail. The Christmas version includes Santa’s sleigh, falling snow, music, a playful response to an incorrect name or answer and an opening envelope. Music starts on interaction. The music button mutes both the song and sound effects.

When two entries have the same name, the quiz uses a partner, place, child, sibling or parent to tell them apart, even if the optional quiz is off. If no answer distinguishes them, the editor asks for different details or distinct names. Recipients who share a first name can also type the full name entered for them.

For just one card, fill in **To** directly. The name game can be skipped or turned off.

## Sharing and privacy

**Anyone who has the link can read every entry in it**, including quiz answers. Use nicknames and avoid private details, particularly about children. The game is for fun. It does not verify identity.

Short links use Supabase. Wishpost encrypts the greeting in your browser and puts the key in the link after `#s=`. Anyone with the full link can open all the details. WhatsApp receives the link when you choose **Send via WhatsApp**. Pick a chat and review the message before sending.

Uncheck **Create a short link** to use an unencrypted regular link that carries the complete wish without database storage. Older links still work. Browser history and chat applications can retain links.

The site shares a limit of 40 new short links per calendar minute. A short link can store up to 64 KiB of encoded data. The service stops new saves at a 128 MiB storage budget including a per-record allowance. Opening a wish uses bandwidth separately. If saving fails, the editor offers a regular link.

Each link captures the current wishes. Later edits do not change sent links, and individual links cannot be revoked here. If an app cuts off a long link, try smaller groups. Test the copied link before sending it.

Share the link for the animated experience. A PNG saves a still image of one selected greeting and can show family names and a place. Christmas recipients can switch the suggested greeting between English, Malayalam, Arabic, German and Hindi. Personal messages stay in the language the sender used.

## Hosting

All artwork, fonts, sound and code are embedded in `index.html`. Keep `FONT-LICENSES.txt` alongside it. GitHub Pages serves the root of `main` directly. No build step is needed. Use the published address to make shareable links. Keep the site address stable so previously shared links continue to work.

The original single-card format uses `#w=`. Shared lists use `#z=` for compressed data or `#g=` for plain encoded data. Compressed links need a browser that supports DecompressionStream. The page makes no requests for third-party assets.
