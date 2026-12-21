# Chalk & Spike

## Deployment

1. Unzip the archive. Upload its contents to the root of a static web host, keeping the `assets/` directory intact. The host should serve `index.html` at `/`. The site has no build step or server dependencies.
2. Add `chalkandspike.com` as the host’s custom domain. Use the DNS records your host supplies and enable HTTPS. Preserve any existing mail records.
3. Open `https://chalkandspike.com/` and check the artwork and email link. Scroll down for the Campaign Reader panel, whose button opens `https://campaignreader.com/`, the Tell Arn Bestiary panel, whose button opens its DriveThruRPG page, and the template and cover art credits. The email link opens the visitor’s mail app. Mailbox delivery is managed separately.

Open `index.html` locally for a preview. Edit the page text in `index.html` and the palette in `assets/css/site.css`.

## Credits

- **Template.** [Story by HTML5 UP](https://html5up.net/story), by AJ (@ajlkn), under [Creative Commons Attribution 3.0 Unported](https://creativecommons.org/licenses/by/3.0/). This adaptation keeps Story’s banner and stylesheet, replaces the demo content, and adds custom typography, colors, and layout adjustments. The original license is included in `LICENSE-Story.txt`.
- **Artwork.** Albrecht Dürer, [*Saint George Slaying the Dragon*](https://www.metmuseum.org/art/collection/search/388149), ca. 1504, woodcut. The Metropolitan Museum of Art, The George Khuner Collection, Gift of Mrs. George Khuner, 1975. Accession 1975.653.94. The Met identifies the work as public domain and releases its digital image under [Open Access (CC0)](https://www.metmuseum.org/hubs/open-access). The [Met source image](https://images.metmuseum.org/CRDImages/dp/original/DP816412.jpg) was resized and encoded as WebP.
- **Campaign Reader screenshot.** `assets/images/campaign-reader.webp` is the hero capture from the Campaign Reader website (`01-hero.webp`). It shows text and a map from [*The Lions of Tell Arn, Part I*](https://www.drivethrurpg.com/en/product/510134/the-lions-of-tell-arn-part-i) by Nikoline, released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- **Bestiary cover.** `assets/images/tell-arn-bestiary.webp` is the cover of *A Tell Arn Bestiary*, resized and encoded as WebP. It adapts [*Gluttony (Vulture)*](https://commons.wikimedia.org/wiki/File:Gluttony_(Vulture).jpg) by Polina Sokolova, under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), and [Plate XVII (Leo)](https://commons.wikimedia.org/wiki/File:Alexander_Jamieson_Celestial_Atlas-Plate_17.jpg) from Alexander Jamieson’s *A Celestial Atlas* (1822), public domain.
- **Wordmark.** The supplied `weblogo.svg` is used as `assets/images/wordmark.svg` with its transparent padding trimmed. [Fraunces license](assets/fonts/OFL-Fraunces.txt)
- **Supporting text.** [Source Serif 4](https://adobe-fonts.github.io/source-serif/) by Frank Grießhammer. The bundled webfont covers Latin characters. [SIL Open Font License 1.1](assets/fonts/OFL-Source-Serif-4.txt)
