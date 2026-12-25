# GoodDeal

A web page for comparing what the same item really costs at different shops, after discounts, shipping and freebies. Five of us built it in 2019.

[Try it](https://psit-gooddeal.firebaseapp.com/) or [watch the demo video](https://www.youtube.com/watch?v=3QBNH6m6Ctc).

<img src="img/1576522078513.jpg" alt="Two shop cards side by side with an add button" width="640">

## How it works

Each shop gets a card. Fill it in and the total updates as you type.

| Field | What to enter |
| --- | --- |
| Name | The shop |
| Cost | Price of the item |
| Discount | Amount off, in baht or percent |
| Shipping | Delivery fee |
| Premium | Value of any free gift, which is taken off the total |

The page starts with two cards and shows up to three. It adds up the totals, and you pick the shop.

## Run it

You need Node.js and [Yarn 1](https://classic.yarnpkg.com/).

```sh
git clone https://github.com/pengpal/good-deal.git
cd good-deal
yarn install
NODE_OPTIONS=--openssl-legacy-provider yarn start
```

The project uses a 2019 version of Create React App, so newer Node versions need that `NODE_OPTIONS` setting. On Windows, set it as an environment variable first.

## Built with

React, Material UI and Firebase Hosting.

## Team

[@pengpal](https://github.com/pengpal), [@momaynoy](https://github.com/momaynoy), [@DevJubjang](https://github.com/DevJubjang), [@chayanpx](https://github.com/chayanpx), [@lanzelotx](https://github.com/lanzelotx)

## License

[MIT](LICENSE)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/good-deal-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/good-deal-dark.svg" alt="Back to pengpal's profile"></a>
