# Setting up a brand

SameInk makes a brand from a logo the user already has. If they have none, say so: SameInk doesn't design logos.

1. **Confirm the name and the logo.** Ask which file is theirs if there is any doubt. An SVG gives the best result; a PNG works.
2. **Gather the words.** Use what the user said, or their own website if they point you to it: what the brand does, who it is for, its tagline and how it sounds. Leave out what you can't find. A tagline is one they really use.
3. **Call `create_brand`.** Without a public link to the logo, it returns an address to send the file to. If you can't send files, give the user the finish link instead, and they add the logo there.
4. **Show what came out.** Once it is made, read it with `get_brand` and give the user the colors and fonts found, the words you saved, and what is still missing. Colors and fonts are corrected by the user in SameInk.

If the brand exists and only its words are missing, use `update_brand_words`. When the user approves a text as sounding right, offer to keep it as an example with `update_brand_voice`.
