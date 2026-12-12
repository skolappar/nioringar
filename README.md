# Nio ringar

Nio ringar is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://nioringar.skolappar.org** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/nioringar

> Nio ringar (jiǔliánhuán) är ett kinesiskt ringpussel från 1500-talet. Ta av alla ringar från stången – en regel, många drag. Barnet upptäcker binära tal och Gray-kod, med tips från Kotten. Från 3 till 9 ringar, fungerar offline.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Nio ringar (jiǔliánhuán) är ett kinesiskt ringpussel från 1500-talet. Ta av alla ringar från stången – en regel, många drag. Barnet upptäcker binära tal och Gray-kod, med tips från Kotten. Från 3 till 9 ringar, fungerar offline.

![Nio ringar](https://www.skolappar.org/images/928aea3fcdf533f8d24f4bd9df8791ba.png)

**Spela:** https://nioringar.skolappar.org · **På Skolappar:** [skolappar.org/app/nioringar](https://www.skolappar.org/app/nioringar) · öppen källkod (MIT)

## Läroplanen

Nio ringar är gjord efter svensk läroplan (Lgr22) men är ännu inte kopplad till ett visst centralt innehåll på Skolappar.

## Om Skolappar

Nio ringar är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Nio ringar körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Regler (så som appen spelar dem)

- Ring 1 är ringen längst till höger. Den får alltid tas av eller sättas på.
- Ring *k* > 1 får tas av eller sättas på bara när ring *k*−1 sitter på och alla ringar till höger om
  den (1 … *k*−2) är av.
- Mål: alla ringar av. Efter det: ”tvärtom”, alla på igen.
- 3–9 ringar. Minsta antal drag från alla på: 5, 10, 21, 42, 85, 170, 341.
- ”Lär dig reglerna”: tre steg (1, 2 och 3 ringar), en regel i taget.
- Ingen motståndare. Frågetecknet ger Kottens tips: nästa ring i den kortaste lösningen (grön).

Matematiken: ringarna är en binärt reflekterad Gray-kod *g*. Det binära talet *b* (b = g XOR g>>1 XOR
g>>2 …) är exakt antalet drag kvar till alla av, och tillståndens graf är en enda lång väg.

## Testkrok

```js
__nr.start(n, 'av'|'pa')  // nytt pussel med n ringar (3–9)
__nr.larDig(i)            // lektionssteg i (0–2)
__nr.tap(k)               // tryck på ring k (1 = längst till höger); false om den sitter fast
__nr.hint()               // Kottens tips: vilken ring som är nästa
__nr.solve()              // spelar den kortaste lösningen härifrån, returnerar antal drag
__nr.next()               // knappen ”Nästa” efter en lösning
__nr.state()              // { n, rings, goal, moves, min, left, solved, lesson, hint, text, errs }
```

## AI

Texten, reglerna och Kottens tips skrevs med AI när spelet byggdes och ligger färdiga i appen. Inget
skickas till någon AI när barnet spelar, inget barns data lämnar enheten och barnet kan därför aldrig
få ett oväntat svar.

## Drift

Statisk sida. `Dockerfile` + `deploy/nginx.conf` (nginx på port 8080) som de andra apparna.
Adress när den publiceras: https://nioringar.skolappar.org/

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
