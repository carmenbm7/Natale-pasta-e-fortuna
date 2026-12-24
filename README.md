# Natale, Pasta e Fortuna

A mobile-first Italian Christmas Eve family website. No installation, server, external API, account, or paid service is required.

## Open it now

Extract the ZIP and open `index.html` in a browser. Keep all four site files together (`index.html`, `style.css`, `data.js`, `app.js`).

## Publish with GitHub Pages

1. Go to https://github.com/new and create a repository named `natale-pasta-e-fortuna`. For free GitHub Pages hosting, make it public.
2. Extract the ZIP. In the repository, choose **Add file > Upload files** and upload the extracted files directly to the repository root (not the ZIP or a containing folder). Commit to `main`.
3. In the repository, open **Settings > Pages**. Under Build and deployment, select **Deploy from a branch**, `main`, and `/(root)`, then Save.
4. Once GitHub displays the published site URL, share it with your family. It will normally be `https://YOUR-USERNAME.github.io/natale-pasta-e-fortuna/`.

A public repository and public Pages site expose the family names, including Eowyn's name. Share only if your family is comfortable with that. Dream text stays in the current page's memory, and profiles, recent numbers and game state are stored in the browser's local storage, not in GitHub. A draw snapshot URL includes only called numbers.

## Update an existing GitHub site

Extract this version and upload the files to the root of your existing repository, replacing the previous files. Commit to the existing `main` branch. Your Pages address and local saved profiles/cards remain unchanged.

## How to play

- **Fortuna & Tombola:** one tab with a 3D tumbling virtual numbered cube. Choose Fortuna for a free 1–90 draw (repeats allowed), Tombola for a draw without repeats, or Cartella for your personal card. The felt game table includes a 3D throw, progress bars and milestone celebrations. The cube is a visual animation of the randomly selected number, not a physical 90-sided die.
- **Numeri:** type or tap any number to see the classic Neapolitan phrase and original translations in English, Spanish, and Italian.
- **Sogni:** describe a dream in any of the three languages. The offline interpreter identifies words/phrases using the 90 classic entries and 203 curated secondary associations with multilingual synonyms. It explains the associations in three languages. It is not a generative AI model and cannot interpret every dream or understand context/negation. No matches are invented. Folklore only, not predictions. Some classic meanings contain adult humor.
- **Tombola:** choose one host to draw without repeats and read the meanings aloud. Everyone else selects their profile, opens My card, and taps announced numbers. Cards contain 15 distinct numbers, 5 in each row; Ambo/Terno/Quaterna/Cinquina require 2/3/4/5 in the same row, and Tombola requires all 15. Optionally share a snapshot link to highlight called numbers. There is no automatic live sync between devices. Start a new game on the host and clear player marks before a new round.
- **Home / La Famiglia:** immediately below the Buon Natale greeting, names and icons only, except Eowyn — THE BELLY. Includes Strider, with a stylised fluffy black-and-white border collie portrait. Selecting a family profile updates the personalised greeting beneath Buon Natale; Rikki gets two tilted adhesive-paper-style sticky notes. Tap the small star for the surprise.

## Traditional source

The traditional number associations are part of Neapolitan folklore. Reference: https://www.napolinpillole.it/smorfia-napoletana-numeri/ . The 90 conventional meanings are rendered with independently written translations; the additional dictionary is a selected set of traditional associations, not a reproduction of the site's entire dictionary. Spellings vary across Neapolitan sources.

## Checks

JavaScript syntax and simulated game logic checked, including 90 unique draws and 1,000 valid cards. Actual browser rendering has not been tested.

## Version 5
- Two projected 3D ten-sided gemstone dice, burgundy tens and emerald units, with gold lettering and tumbling animation. The underlying result remains uniformly selected from 1–90 (or the remaining numbers in host mode); the two dice visually encode that result.
- Original scalable illustrated family symbols and consistent navigation/game icons. No external assets needed.
- Personal greetings, Post-its, Strider and existing local saved game data preserved.

## Version 6
- Family portraits personalised: Laura with a cheese-covered pasta dish; Rikki as a chef with a roast turkey; Ezra with a four-leaf clover and bicycle; Jose with an espresso cup, saucer and tiny spoon; Loli with an open book and rose.
- No changes to gameplay, messages or local saved game data.

## Version 9
- Updated only Rikki and Strider portraits: roast turkey with a chef hat; smooth front-facing flat border collie with a tiny pink tongue. All other family icons and gameplay preserved.

## Version 10: La Smorfia di Famiglia

The 9 original family themes (91–99) are separate from the traditional 1–90 meanings. All have English, Spanish and Italian copy, with THE BELLY unchanged as the title. Burgundy number tiles and dark green collectible cards distinguish the family extension. A profile-specific collection tracks family numbers discovered by rolling, not by manual lookup. The default game edition is 1–99; select Classica for 1–90. The editions retain independent host draws and player cards; previous saved games migrate to Classica. Family cards have 10 columns, 15 numbers, and 5 numbers per row. Snapshot links include the edition; old links still load Classica. The dream matcher separately labels family associations as original, not traditional. Replace all five files together on GitHub Pages.

## Version 11: Strider dark-mode fix
The site declares its original light palette and Strider uses an embedded high-resolution PNG instead of inline SVG, keeping his original drawing and cream background together. This avoids many browser automatic darkening heuristics. System-wide colour inversion or browser overrides may still change all screen colours. All five files can be replaced together; saved game data is unchanged.

## Version 12: Integrated numbers
All 99 numbers share the same lookup grid and game-board styling, including player cards. The separate family collection panel is no longer displayed; existing discovery history remains saved internally. Family numbers reveal the special dark-green multilingual card only when opened or rolled. Dream matches use the normal result layout and link to the full number card. Both game editions and Strider dark-mode protection remain intact.

## Version 13: Merry Christmas!
Number 100 joins the ordinary grid and expanded game mode (1–100). A roll of 00 + 0 represents 100; the legendary Christmas card appears only after opening or rolling it. All three languages are included. The classic edition stays at 1–90. Existing 1–99 game data migrates into 1–100 without replacing cards or clearing draws; generate a new card if you want a chance to have 100 on it. Old 99-edition shared snapshots still work.
