<div align="center">

<img src="public/favicon.svg" alt="" width="112">

# GoodDeal

Put in your prices and get the best choice.

`React 16` `Material UI 4` `Firebase Hosting`

[Live site](https://psit-gooddeal.firebaseapp.com/) · [Demo video](https://www.youtube.com/watch?v=3QBNH6m6Ctc)

</div>

<img src="preview.png" alt="Two shops side by side: the online shop costs 590 baht but comes to 630, the corner shop costs 620 but comes to 540" width="100%">

It's hard to tell which shop is really cheaper after discounts, shipping and free gifts, and working it out by hand is slow and easy to get wrong. This page does the sums. Five of us built it in 2019.

## Quick start

You need Node.js and [Yarn 1](https://classic.yarnpkg.com/).

```sh
git clone https://github.com/pengpal/good-deal.git
cd good-deal
yarn install
NODE_OPTIONS=--openssl-legacy-provider yarn start
```

The project uses a 2019 version of Create React App, so newer Node versions need that `NODE_OPTIONS` setting. On Windows, set it as an environment variable first.

## How it works

Each shop is a card that keeps its own numbers in React state. Every change works out the total again:

```js
// discount in baht
total = cost - discount + shipping - premium

// discount in percent
total = (cost * (100 - discount)) / 100 + shipping - premium
```

`premium` is the value of a free gift. The page only keeps the list of cards, starts with two and stops at three.

```
src/
├── pages/App               list of cards, add and remove
└── components/
    ├── cardbyjub           one shop: fields and total
    ├── Addcard             the + card
    └── Appbar              title bar
```

## Team

[@pengpal](https://github.com/pengpal), [@momaynoy](https://github.com/momaynoy), [@JubjangDevper](https://github.com/JubjangDevper), [@chayanpx](https://github.com/chayanpx), [@lanzelotx](https://github.com/lanzelotx)

## License

[MIT](LICENSE)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/good-deal-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/good-deal-dark.svg" alt="Back to pengpal's profile"></a>
