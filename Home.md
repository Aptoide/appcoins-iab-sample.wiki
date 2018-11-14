# AppCoins IAP integration & testing

AppCoins BDS implementation:
* [IAP integration (snippets) ](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/search_results.png)
* [Rewards/User acquisition code integration (SDK) ](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/search_results.png)

AppCoins BDS Testing:
* [IAP testing](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/search_results.png)
* [Rewards/User acquisition testing](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/search_results.png)


# How to Test the BDS SDK Integration

## Introduction
As the sandbox environment is still under development, testing the SDK integration on your app can be done using the production environment with a certain configuration.


## On-chain (pay in crypto) VS Off-chain (pay with credit card)
When you make an in-app purchase, the AppCoins BDS Wallet will choose the payment method according to your balance:
* Wallet with APPC and the necessary Ether for the purchase?  You’ll be directed to the on-chain flow (pay in crypto). 
* Wallet with not APPC nor ETH? You’ll be redirected to the off-chain flow where you’ll be able to buy items inside your app with a credit card.

## How to test
### Pre-Requirements:
1. Install the AppCoins BDS Wallet from [Google Play ](https://play.google.com/store/apps/details?id=com.appcoins.wallet) or [Aptoide](https://appcoins-wallet.en.aptoide.com/)
2. Install the APK that has the SDK integrated

### Testing the On-Chain Flow (pay in crypto)
**Requirements:**
In the AppCoins BDS Wallet, import your wallet or create a new one and top up with the necessary Ether (ETH) and APPC.
On-chain payments are done using AppCoins (APPC) and Ether (ETH) to pay the fee. To know how to buy APPC or Ether, check the tutorial “[Easy Tutorial on how to buy AppCoins](https://medium.com/@appcoins/easy-tutorial-on-how-to-buy-appcoins-28fd41cacecf)”. In alternative, BDS team is also available to transfer you some APPC / ETH to facilitate your tests.

**Steps:**
1. Open your app and choose to make an in-app purchase and a wallet dialog will appear for you to confirm the cost.

![On-chain buy dialog](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/on_chain_buy_dialog.jpg)

_On-chain buy dialog_


2. Press Buy on the dialog and wait for the purchase to finish.

![Buy progress](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/buy_progress.jpg)

_On-chain purchase progress_


![Item received](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/item_received.jpg)

_On-chain item received_


3. Confirm your purchase on the AppCoins BDS Wallet or at [APPC Explorer website](https://appcexplorer.io/). If you choose to use APPC Explorer, you can use the search bar on the top right corner to search for your wallet address. You can refer to the reference images below with an example of a search result both for the AppCoins BDS Wallet and APPC Explorer.

![APPC Explorer Search bar](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/appc_explorer_search.png)

_APPC Explorer Search bar_


![Search results](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/search_results.png)

_Search results_


![Transaction details](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/transaction_details.png)

_Transaction details in APPC Explorer_


![Wallet confirmation](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/on_chain_wallet_confirmation.jpg)

_AppCoins BDS Wallet confirmation_


4. Check your balance in your BDS Account [here](https://developers.blockchainds.com/wallet/depositAppc) under the "Current deposit address".

***


### Testing the Off-Chain Flow (pay with credit card)
**Requirements:**
Create a wallet in the AppCoins BDS Wallet. This wallet must not have ETH or APPC.


**Steps:**
1. Open your app and choose to make an in-app purchase and a wallet dialog will appear for you to confirm the cost. 

2. Press Buy on the dialog and you will be presented with a form to introduce your credit card details.

![Off-chain buy dialog](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/off_chain_buy_dialog.jpg)


_Off-chain buy dialog_


3. Fill in the form and confirm your purchase by pressing BUY.

![Credit card form](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/credit_card_form.jpg)


_Credit card form_


4. Wait for the process to finish (this will take about 2 seconds) and you'll be directed to your app once again now with the item you just bought.

![Item received](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/item_received.jpg)


_Off-chain item received_


5. Confirm your purchase on the AppCoins BDS Wallet or at [APPC Explorer website](https://appcexplorer.io/). If you choose to use APPC Explorer, you can use the search bar on the top right corner to search for your wallet address. You can refer to the reference images below with an example of a search result both for the AppCoins BDS Wallet and APPC Explorer.

![APPC Explorer Search bar](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/appc_explorer_search.png)


_APPC Explorer Search bar_

![Search results](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/search_results.png)


_Search results_

![Transaction details](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/transaction_details.png)


_Transaction details in APPC Explorer_

![Wallet confirmation](https://github.com/Aptoide/appcoins-iab-sample/blob/dev/docs/off_chain_wallet_confirmation.jpg)


_AppCoins BDS Wallet confirmation_


In APPC Explorer, clicking in the TxID will give you the details of that specific transaction where you can click on “Verify Transaction” and confirm the root hash of the Merkle Tree along with the block number where the transaction was included in the Ethereum main net.
By verifying this transaction you can confirm that the SDK was correctly integrated with your app.



