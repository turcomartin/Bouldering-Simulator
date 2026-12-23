# Ascent: Bouldering Simulator

Practice reading climbing routes in your browser. You move one hand or one foot at a time, and the game shows you how tired, how pumped and how close to a fall you are.

It's a React and TypeScript app. The physics is a simple model made for this game, so treat it as practice for reading a sequence, not as a measure of real climbing.

## What you can do

- **Climb 7 boulder problems**, from V1 to V5, or switch to **Sport / Free Solo** for 10 longer routes (5.10a to 5.13b). The sport routes change each time you load the page.
- **Watch your body.** Core energy, the pump in each arm, chalk and balance change while you hang. Steep walls drain you faster. Jugs let you shake out.
- **Turn on Realism** if you want it harder. The direction you pull on each hold then matters more, and you slip sooner.
- **Build your own wall** in the editor. Pick a hold type, click to place it, click it again to remove it, and set the wall angle from slab (-10°) to roof (60°).
- **Let Gemini build a route** from a sentence, or from a photo of a real wall.

## Controls

| You want to | Do this |
| --- | --- |
| Move a hand or a foot | Drag it to a hold |
| Swing, or jump for a hold | Drag the body |
| Chalk up | Press `C` while you climb (it costs a little energy) |
| Finish a route | Put both hands on a finish hold |

## Run it

You need Node.js. You only need a Gemini API key for the two route generators.

1. Install the packages: `npm install`
2. For the generators, create a file called `.env.local` with `GEMINI_API_KEY=your-key`
3. Add this line to `index.html`, just before `</body>`. The project comes from Google AI Studio, and the repo's `index.html` has no script tag that starts the app:

   ```html
   <script type="module" src="/index.tsx"></script>
   ```

4. Start it with `npm run dev` and open http://localhost:3000

> [!WARNING]
> Vite puts your Gemini key inside the JavaScript that the browser downloads. Keep the app on your own machine, or move the calls to a server before you put it online.

## Good to know

- You need a mouse. Touch screens don't work yet.
- **Save Level** in the editor only shows a message for now. Your wall is gone when you reload the page.
- There are no automated tests.

## Where things are

| File | What it holds |
| --- | --- |
| `App.tsx` | Game loop, falls, routes and modes |
| `utils/gameUtils.ts` | Balance, grip and energy rules |
| `constants.ts` | Body size, hold types and the built-in routes |
| `components/` | The wall, the climber, the status panel and the editor |
| `services/geminiService.ts` | Calls to Gemini |
