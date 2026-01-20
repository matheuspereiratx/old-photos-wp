# Put names to faces

**Wordpress plugin** for owners of unlabelled photos.

## What is it?

Help for working out who is in an unlabelled family photo. It embeds the face search widget.

## How do I use it?

- [ ] Copy the folder into `wp-content/plugins/` and activate it.
- [ ] Settings, then FaceSeek widgets: enter your referral code.
- [ ] Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## How does it work in this stack?

A single-file plugin that adds two shortcodes, `[face_search_widget]` and `[ai_detector_widget]`, plus a settings page for your referral code. Output is escaped and the code is restricted to letters, digits, dash and underscore.

## Anything that can go wrong?

- Some caching or security plugins strip third-party scripts from shortcodes; whitelist faceseek.online.
- Block themes and page builders may need the shortcode inside a Shortcode block.

## Is it okay to run searches on anyone?

No. Ask relatives; they usually know. Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Is there more?

This repo works fully offline. For a hosted face-search API, see https://www.faceseek.online/resources#api.

## License

MIT
