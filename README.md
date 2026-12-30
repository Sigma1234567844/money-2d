[README (1).md](https://github.com/user-attachments/files/37008259/README.1.md)
# World Money Trader

An offline, single-player browser game about making money through trading, swaps, and owning businesses.

## Open and edit

- On Windows, double-click **index.html** to open the game in Chrome, Edge, or another modern browser.
- To edit it, open the same file in VS Code with **File > Open File**, save your changes, and refresh the browser.
- The game is one self-contained HTML file. It needs no installation, server, or internet connection.
- All prices are simulated. No live market data is used. Real company and team names are included for reference only.

## Start a game

Before starting, choose:

- **Starting money:** a slider from $50,000 to $10,000,000 in $50,000 steps. Default: $1,000,000.
- **Passive income:** $10, $100, $500, $10,000, $50,000, or $100,000, paid at midnight after every two in-game days. Default: $500. The earlier $1,000 amount is replaced by these choices. Passive income is not taxed.
- **Sleep:** trade 24 hours a day, or sleep 8, 12, or 16 hours. You can also choose your bedtime. New games default to 24-hour trading so you can start immediately.
- **Lifespan:** 50, 75, 100, 200, 250, 300, 500, 550, 750, or 1,000 years; a custom whole number from 50 to 1,000,000; or infinite. Default: 100 years. A game year is 365 days.

## Controls

- Use the time buttons to advance 30 minutes, 1 hour, to the next market block, 1 day, 7 days, 30 days, or 1 year. **Taxes & history** also has a custom day skip.
- **Play / Pause**, or press **Space**, to run or pause the clock. Choose a speed next to the button.
- Click a country, a map marker, or use the market dropdown on **World map & plan** to select a market.
- On the map screen, add, edit, or cancel planned buy and sell orders. Orders execute at the start of the selected hour, including while you sleep, using the price at that time.
- While asleep, manual actions are unavailable. Advance time or press **Skip until awake**.
- Open an asset from **Markets** to buy or sell it, buy a stake or the whole company, request a patent offer, or open its options.
- Press **Esc** to close a dialog.

## Saving

The game saves automatically in the browser after actions. Use **Save** and **Load** at the top of the screen. **Export save** downloads a JSON file, and **Import save** restores one. Browser storage for files opened directly from disk depends on the browser; export a save if you want a separate backup.

## Market hours

| Game time | Markets |
|---|---|
| 12:00 AM – 6:00 AM | United Kingdom and United States |
| 6:00 AM – 12:00 PM | Russia and China |
| 12:00 PM – 6:00 PM | European Union, Australia, and Nigeria |
| 6:00 PM – 11:00 PM | Rest of Africa and Japan |
| 11:00 PM – 12:00 AM | Other world markets |

This schedule resolves the original time conflict and gives every group a dedicated block. Regional stocks, regional ETFs, company deals, patents, and swaps require the relevant market to be open. Crypto, metals, gems, and global ETFs can be traded in every block. To trade options, their market must also be open, except when they settle automatically at expiry.

## Assets and companies

- Stocks, regional and global ETFs, cryptocurrencies, metals, and precious gems.
- Crypto, metals, and gems each have one global price.
- Dividends are paid daily. In **Portfolio**, choose to receive dividends as cash or reinvest them in fractional units after tax.
- Every market has call and put options with expiries of 1, 7, or 30 game days. Each contract covers 10 units. You can sell an option before expiry or let it settle automatically in cash. Only buying options is supported.
- Each of the 23 markets contains 5,000 listed companies: a small set of well-known real companies followed by generated companies. Each market also has 20 simulated business-marketplace listings and additional random businesses. More random businesses can appear over time or be generated from Markets.
- **The full lists of 5,000 real companies per market are not included.** Nor is every company available on real business marketplaces. Company valuations are scaled down from reality so the game remains playable.

## Taxes

Set each tax rate from 0% to 100% in **Taxes & history**. Defaults are simplified game values, not real-world rates.

- Selling stocks, ETFs, crypto, options, metals, and gems taxes realized profit only.
- Dividends and business and patent income are taxed when paid.
- Swaps tax the gain on the item you give away. The received item starts with a cost basis equal to its market value.
- Buying a whole company, opening a branch, buying a competitor for a merger, and buying a patent charge the company tax on the amount spent. Selling a whole company taxes its gain.
- Dealership profits also use the company tax.

## Swaps

Other traders offer fixed exchanges of one quantity of an item for another. Offers can be below market value, above market value, or equal value, including bulk exchanges. Regional shortages change weekly and affect these offers.

You can also propose your own swap. The other trader can accept it, decline it, or send a counteroffer. You can sell items normally from the asset screen.

## Owning and influencing companies

- A wholly owned company pays its business profit daily instead of dividends.
- Owned small companies can open branches and buy and merge with small competitors in the same industry. The merger adds a synergy bonus.
- Companies offer patent or product-rights deals, such as rights to the Mac from Apple. The default split is 50/50. A 30/70 deal costs less and gives you 30% of that product's profit. A 70/30 deal costs more and gives you 70%.
- Some companies have voting rights; others issue non-voting shares. Buying across a voting threshold asks whether you want to use your voting rights.
- At 10% ownership, you can ask a company to support another company in your portfolio.
- At 20%, you can direct the company's strategy.
- At 50% and 100%, your decisions have a stronger effect.
- With at least 20% of one company and some shares in a competitor, you can tell the two companies to move into different markets, increasing both companies' value and profit.
- A single-company meeting takes 1 hour 30 minutes. The two-company decision also takes 1 hour 30 minutes in total: 45 minutes for meeting A and 45 minutes for meeting B. This time advances the clock.
- Each company can hold one directing meeting per day.

## Events and happiness

- Buy tickets for boxing, UFC, kickboxing, and sports events. There are five ticket tiers. More expensive tickets give a higher chance of becoming happier and a higher chance of meeting an associate. The ticket card shows these chances before purchase.
- Higher happiness adds up to 20 percentage points to the chance of meeting an associate.
- Tickets are a money sink. Most return no money. A rare lucky prize pays back two to four times the ticket price.
- An associate gives either a company benefit or a selling benefit. A company benefit raises the chance that a company gains a set percentage each month. A selling benefit lets you sell a specified asset to that associate for 5%, 10%, or 20% above market rate, up to three sales.
- Sports include ten teams in each of ten soccer leagues, all 30 NBA teams, all 32 NFL teams, all 30 MLS teams, all 30 MLB teams, five Saudi Pro League teams, two J1 League teams, ten Nippon Professional Baseball teams, two Canadian Football League teams, and two Canadian Premier League teams. This is a representative sports snapshot; leagues and lineups change over time.
- Everyday leisure purchases give more happiness per dollar than event tickets and never introduce associates. Yachts, cars, and private jets also increase happiness without introducing associates.
- Events, leisure purchases, vehicle purchases, meetings, and travel take time.

## Vehicles and travel

- **Yachts:** start at $1,000,000 and increase in $1,000,000 steps, up to $1,000,000,000. The original phrase "a million dollars per million dollars" was unclear, so this is the interpretation used.
- **Cars:** $50,000 to $75,000,000 in $50,000 steps.
- **Private jets:** $500,000 to $1,000,000,000 in $500,000 steps. The later statement about "plans" was interpreted as planes. More expensive jets are faster.
- Buy up to 100 of the same item at a time, or lease vehicles for 1, 3, 7, 14, or 30 days.
- Lease vehicles you own out to others for guaranteed income. The vehicle is unavailable until the lease ends.
- Maintenance costs 0.05% of a vehicle's price per day, prorated and settled daily. It is deducted from lease income while the vehicle is rented out. Otherwise, it comes from your cash. If cash is insufficient, the unpaid amount is recorded as maintenance debt.
- Travel between the United Kingdom, Germany, France, the United States, Mexico, Canada, and Japan. The travel screen shows local times, using fixed standard winter offsets.
- Better airline tickets make you happier and shorten travel time. Private jets are faster than any airline ticket. Flights can continue through a scheduled sleep period.
- Market opening hours always follow the main game clock. Traveling changes your location and happiness, but does not change that clock.
- Net worth counts financial assets, dealership inventory, and outstanding customer financing. It does not count personal vehicles or leisure items.

## Dealerships

Open a car, boat, or aircraft dealership for $5,000 in **Vehicles & travel**, then buy inventory.

- **Cash sales:** customers pay the sale price you set through a markup.
- **Financed sales:** customers pay monthly over 3 to 86 months. A game month is 30 days. Customers never default or lose the vehicle.
- Each financed installment is an equal share of the sale price plus an extra charge. The extra charge as a percentage of that base installment is 1% in month 1, 2% in month 2, 3% in month 3, and so on, including months 85 and 86.
- **Auto-replace:** when enabled, the dealership buys a replacement of the same model whenever a vehicle sells, if you have enough cash.
