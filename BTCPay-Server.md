# FAQ

## Where is it?

Currently you can reach it at https://btcpay552438.lndyn.com which is hosted at https://www.lunanode.com/

(I recommend pointing btcpay.cryptotech.guru to that address using a CNAME record.)

## How to set up a new Store?

An account can create any number of stores. All payments to a store go directly to the associated wallet. BTCPay Server stores only the wallet's master public key which it uses to generate a unique address for each payment. 

To [create a new store](https://docs.btcpayserver.org/btcpay-basics/gettingstarted#creating-btcpay-store) you just have to provide a name. Create separate stores only if you want payments to go to separate wallets or if you want to keep invoices separate.

To activate a store you have to [connect a wallet](https://docs.btcpayserver.org/btcpay-basics/gettingstarted#connecting-btcpay-store-to-your-wallet). I didn't have any luck connecting my ledger nano but it was easy to connect my electrum wallet just by pasting in the master public key into the form. Once a store is activated you can create pay buttons, invoices, payment requests, and apps such as a crowdfund.

## How to create a bounty?

I recommend using the [crowdfund app](https://docs.btcpayserver.org/features/apps#crowdfunding-app) for bounties. Go to the Apps tab and Create a new app:

![create crowdfund app](https://i.imgur.com/aIdEUtz.png)

Set the name to be the bounty ID (same as wiki page title), and set the tagline to be the bounty summary description:
![configure app](https://i.imgur.com/e4ajOce.png)

Add a link the the bounty page on the wiki:
![link wiki](https://i.imgur.com/QqQLY20.png)

Set the currency (BTC), target amount and start date.
![set amount](https://i.imgur.com/Qbxagbm.png)

Skip past perks and check the box to make it publicly visible. Unselect sounds and background animations:
![checkboxes](https://i.imgur.com/oEs9jPq.png)

Saves Settings at the bottom of the page and then View App:
![sample bounty page](https://i.imgur.com/s7erqwt.png)

Test the wiki link, and perhaps test the bounty by sending a tiny contribution. You should see the BTC show up in your wallet (unconfirmed) almost immediately.

You can view contributions to a bounty on the Invoices tab. Contributions to the same bounty will all have the same OrderId:
![invoices](https://i.imgur.com/TosX1hO.png)

Click on an invoice's Details link to learn more than you wanted to know. Note that this includes the refund email address provided by the contributor at the time of payment: 
![invoice details](https://i.imgur.com/HckM08M.png)