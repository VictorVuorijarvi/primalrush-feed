# Primal Rush feed

The game reads two files from here (GitHub Pages) each time its main menu opens:

- `news.json` – the News & updates panel. Same format as `Assets/BeastRush/Resources/News/news.json`.
  A banner can be a texture name built into the game or an `https://` link to an image in this repo.
- `winners.json` – each live event's confirmed winners (champion, runners-up, top 10, top 100). Their titles
  unlock in-game and the Hall of Fame shows them.

Both are edited in Unity under **BeastRush ▸ Events ▸ Winners & Feed**, which saves copies into `Tools/Feed` in
the project; upload the changed files here. Players pick them up the next time they open the game (GitHub Pages
can take a few minutes to update). If this site is unreachable, the game falls back to the copies built into it.
