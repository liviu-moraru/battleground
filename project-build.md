# Battleground — Build Plan

Companion to `project-brief.md`. Do one stage at a time, and finish its "Done when" check before starting the next.

## Stage 1: Page with a fake verdict

No API keys or accounts needed.

- [ ] Create `index.html`, `style.css` and `script.js`
- [ ] Two inputs (60 characters maximum each) and a Fight button
- [ ] Block empty input, and disable the button while a fight is running
- [ ] Loading state, using a short artificial delay
- [ ] Winner card from hard-coded data: `winner`, `reasoning`, close-fight flag
- [ ] Layout usable on a narrow screen

**Done when:** you type two fighters, press Fight, and see a loading state and then a winner card.

## Stage 2: Real verdict

Needs a Vercel account and an Anthropic API key with some credit.

- [ ] Set a spending limit on the Anthropic account
- [ ] Vercel function that calls Claude, with the API key in an environment variable
- [ ] Return structured JSON: winner, reasoning, close-fight flag, an image description per side
- [ ] Serious analyst tone; always pick a winner and say when it was close
- [ ] Check input length on the server too
- [ ] Show a clear error if the call fails
- [ ] Render names and reasoning with `textContent`

**Done when:** a real matchup returns a verdict, and a failed call shows an error instead of loading forever.

## Stage 3: Character art

Needs an OpenAI API key.

- [ ] Set a spending limit on the OpenAI account
- [ ] Vercel function that returns one image per request
- [ ] One image per side, including group inputs
- [ ] Show the verdict first, then each image as it arrives
- [ ] Placeholder and retry button if an image fails or is refused

**Done when:** both images appear, and a failed image still leaves the verdict readable.

## Stage 4: Protection and launch

- [ ] Rate limit: 5 requests per minute per IP, counted in a shared store or Vercel Firewall (not in function memory)
- [ ] Daily cap for the whole app, starting at 50 fights
- [ ] Make sure the image function can't be used to get around the cap
- [ ] Friendly message when a limit is reached
- [ ] Deploy and test on a phone

Note: a fight currently takes three requests (one verdict, two images), so this limit allows one full fight per minute, and a retry counts too.

**Done when:** the limits block extra requests on the deployed site. Then share the link.

## Stage 5: BattleDex

- [ ] Resize and compress images before saving (check the output type, since some browsers can't export WebP)
- [ ] One Save button stores the whole fight, with each fighter as a separate record
- [ ] List of past fights, with delete
- [ ] Handle a full localStorage with a clear message

**Done when:** a saved fight survives a page reload and can be deleted.

## Stage 6: Polish

- [ ] Winner card animation
- [ ] Phone and desktop layout pass
- [ ] Try odd inputs: identical fighters, gibberish, group matchups, real or copyrighted characters

**Done when:** you're happy to show it to someone who has never seen it.

## After the MVP

- Re-fight using saved characters
- Backend that syncs the BattleDex across devices
