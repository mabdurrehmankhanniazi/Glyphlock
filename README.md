# Glyphlock

Encrypt and decrypt text with public keys, in one offline HTML file.

Glyphlock is a single web page for sending private text to someone. You make a key pair and share the public key. Anyone can use it to encrypt a message that only your private key and passphrase can open. There are no libraries, no network connections and no storage, so you can save `index.html`, open it from your computer and use it with the internet off.

Keys and messages can be shown as Chinese characters or as Base64, whichever is easier to copy, print or write down.

> **Status:** Glyphlock has not been independently audited. It uses the browser's built-in cryptography and no custom maths, but for high-stakes secrets use a well-reviewed tool such as GnuPG, age or Signal.

## Use it

Open `index.html` in an up-to-date browser (Chrome, Firefox or Safari). It must be opened from a local file or an `https://` address, because browsers only offer encryption on secure pages.

**Keys**
1. Type a passphrase. Six random, unrelated words work well.
2. Press **Create keys**.
3. Copy both keys. Share the public key. Keep the private key somewhere safe.

Nothing is saved, so the keys are gone when you leave the page. A lost passphrase cannot be recovered.

**Encode**
1. Paste the recipient's public key.
2. Type or paste your text.
3. Press **Encode**, then copy the result and send it.

**Decode**
1. Paste the encrypted text and your private key.
2. Type your passphrase.
3. Press **Decode**.

The **Show keys and messages as** menu switches between Chinese characters and Base64. Either format is accepted when you paste. Each key and message starts with a label line (`PUBLIC KEY`, `PRIVATE KEY` or `MESSAGE`) so they are hard to mix up. The label is optional when pasting.

## What it does and does not do

**It does**
- Encrypt text so that only the holder of the matching private key and passphrase can read it.
- Lock the private key with your passphrase, so a copy of the key alone is not enough.
- Run entirely in your browser. Nothing is sent, stored or logged.

**It does not**
- Prove who wrote a message. There are no signatures, so confirm the sender another way.
- Work with PGP, OpenPGP or GPG keys and messages.
- Hide how long a message is. Text is compressed before it is encrypted when that makes it smaller, and the encrypted size is visible.
- Protect old messages if your private key and passphrase are both stolen later.
- Protect you from a compromised device or browser.

A weak passphrase is the main risk. Anyone who gets a copy of your private key can try guesses offline, and only the passphrase slows them down.

## Security design

**Cryptography** (the browser's own WebCrypto, no custom maths)

| Purpose | Algorithm |
| --- | --- |
| Key exchange | ECDH on P-384, with a new one-time key pair for every message |
| Message key | HKDF-SHA-256, bound to the format name, the one-time public key and the recipient's public key |
| Message encryption | AES-256-GCM |
| Private key lock | PBKDF2-SHA-256 with 600,000 rounds and a random 16-byte salt, then AES-256-GCM |
| Compression | Built-in deflate, only when smaller and proven to round-trip |

**Page protections**
- A strict Content Security Policy allows only this file's own script and style, matched by hash. The page cannot load anything or connect anywhere.
- Trusted Types is required for scripts, and page text is only set with `.value` or `.textContent`, never as HTML.
- A newly made key pair must open a test message before it is shown.
- Every decode failure gives the same message, so it reveals nothing about why it failed.
- The unlocked private key is imported as non-extractable, so the page cannot read it back out.
- Decompression stops at 100,000 bytes, which blocks decompression bombs.
- The Decode passphrase is cleared when you leave the tab or the page is hidden, and decoded text is cleared when you leave the Decode tab.
- The browser asks before you leave the page while a new key is uncopied.
- New passphrases are checked for strength and common patterns. Decode never applies this check, so any key can always be unlocked.

JavaScript cannot guarantee that secrets are wiped from memory.

**Hosting**
If you host the page (for example on GitHub Pages), people must trust the host and the connection. The hash-based policy stops injected code but cannot detect a tampered file. For the strongest assurance, download the file and open it locally.

Some protections, such as framing limits, need HTTP headers. A static host that cannot send them cannot offer those.

## Formats

Sizes are in bytes.

```
Public key   97     0x04 || X || Y            (uncompressed P-384 point)

Private key  190    5 || salt (16) || IV (12) || AES-GCM(public key (97) || d (48)) + tag (16)
                    additional data: [5, 1]

Message             header || one-time public key (97) || IV (12) || AES-GCM(text) + tag (16)
                    header: 5 = stored as is, 6 = deflated
                    additional data: [header, 2]
                    key: HKDF-SHA-256(shared secret, no salt, "glyphlock" || one-time public key || recipient public key)
```

**Text forms**
- **Chinese characters:** 14 bits per character, from U+4E00 to U+8DFF. Every 7 bytes become 4 characters. Padding is a single `1` byte followed by zeros, up to a multiple of 7 bytes.
- **Base64:** URL-safe alphabet without padding, shown in groups of four with six groups per line. Standard Base64 is also accepted when pasting.

Limits: up to 100,000 bytes of text per message, and up to 200,000 characters of pasted input.

## Develop

There is no build step. Edit `index.html` and open it. The file is laid out as head and security policy, CSS, HTML, then JavaScript. The script has six sections: constants, helpers, text codec, compression, crypto, and the page wiring. Sections 1 to 5 contain no page code.

The security policy pins the script and style by hash, so after you change either one the page will stop working until the hash is updated. The browser console prints the expected hash in the error message. You can also compute both hashes:

```sh
python3 - <<'EOF'
import re, hashlib, base64
s = open('index.html', encoding='utf-8').read()
for tag in ('script', 'style'):
    text = re.search(r'<%s>(.*?)</%s>' % (tag, tag), s, re.S).group(1)
    print(tag, base64.b64encode(hashlib.sha256(text.encode()).digest()).decode())
EOF
```

Paste each value into the matching `script-src` or `style-src` entry in the `Content-Security-Policy` meta tag.

Changing the format name in the script (`LABEL`) changes every message key, so keys and messages made before the change will no longer open.

## Report a security problem

Please do not open a public issue for a vulnerability. Use the repository's **Security** tab to report it privately, if that is enabled, or contact the maintainer directly.

## Open source

Glyphlock is open source.
