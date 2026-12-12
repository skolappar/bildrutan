# Bildrutan – komposition och bildspråk

Bildrutan – komposition och bildspråk is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://bildrutan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/bildrutan

> Komposition i bild åk 7–9: tredjedelslinjer, symmetri och horisontens läge. Du är fotograf och bygger en bildserie med 15 bilder.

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

Komposition i bild åk 7–9: tredjedelslinjer, symmetri och horisontens läge. Du är fotograf och bygger en bildserie med 15 bilder.

![Bildrutan – komposition och bildspråk](public/kort.png)

**Spela:** https://bildrutan.skolappar.org · **På Skolappar:** [skolappar.org/app/bildrutan](https://www.skolappar.org/app/bildrutan) · öppen källkod (MIT)

## Om appen

Bildrutan tränar komposition och bildspråk i bild åk 7–9. Eleven är fotograf: i en bildruta ritas himmel, mark, sol och Kotten, och eleven drar Kotten i sidled och horisonten upp och ned. Ett rutnät visar tredjedelslinjerna.

Nivå 1 handlar om tredjedelslinjerna: vänster och höger tredjedel, mitten där bilden blir symmetrisk, och motivet långt ut i kanten med luft i blickriktningen. Nivå 2 handlar om horisonten: låg horisont med stor himmel, hög horisont med mycket mark, horisonten i mitten och de två ytterligheterna. Nivå 3 kombinerar båda och prövar balans mot ett träd som står till vänster i bilden.

Tryck på Ta bild så bedöms kompositionen mot uppgiften. Rätt bild ger en stjärna och en förklaring som skrivs och läses upp; bilden sparas i elevens bildserie, som visas med femton bilder på slutskärmen. Fel kostar ingen stjärna: första felet ger en ledtråd och efter två försök visar ett streckat märke var motivet eller horisonten ska vara.

15 uppgifter, 15 stjärnor, cirka fem minuter. Allt ritas i koden, inga foton och inga figurer från andra. Uppgifterna läses upp med förinspelad röst och står också skrivna, så appen fungerar med ljudet avstängt.

## Läroplanen

Bildrutan följer Lgr22 och tränar det här centrala innehållet:

- **Bild, åk 7–9 – Tekniker, verktyg och material:** Former, färger och bildkompositioner samt deras betydelsebärande egenskaper och hur dessa kan användas i bildskapande arbete. (BL.7-9.2.1)

## Om Skolappar

Bildrutan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Bildrutan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
