# How to Test the BDS SDK Integration (Rewards)

## Introduction
As the sandbox environment is still under development, testing the SDK integration on your app can be done using the production environment with a certain

## How to test
### Pre-Requirements:
1. Install the AppCoins BDS Wallet from [Google Play ](https://play.google.com/store/apps/details?id=com.appcoins.wallet) or [Aptoide](https://appcoins-wallet.en.aptoide.com/).
2. Open the AppCoins BDS Wallet and create a new wallet.
3. Install the APK that has the SDK integrated

### Campaign Creation
**Requirements:**

In order to create a campaign, you'll need to deposit APPC's in your BDS account. You can do so [here](https://developers.blockchainds.com/wallet/depositAppc). In alternative, BDS team is also available to transfer you some APPC / ETH to facilitate your tests.

_**Steps:**_

1. Log in into your BDS account and open the campaign creation [backoffice](https://developers.blockchainds.com/campaigns/createCampaign).
2. Select your app and the specific versions for which you want to have the rewards activated just as shown bellow  and press _Next_.
![Campaign-creation1](https://raw.githubusercontent.com/Aptoide/appcoins-iab-sample/dev/docs/campaign-creation1.png).
3. Fill in all your campaign details as requested. If you have any doubt about these details in particular, you can find a detailed explanation bellow.
![Campaign-creation2](https://raw.githubusercontent.com/Aptoide/appcoins-iab-sample/dev/docs/campaign-creation2.png)
4. Press Next and select the countries for which you want your campaign to be activated.
5. Press _Launch Campaign_  

#### Important Note
The campaign creation is made directly on the blockchain by us so this process may take a few minutes due to the blockchain limitations.

### Testing your app
_**Steps:**_
1. Open your app and verify that the notification _Processing your Reward_
2. Let the progress bar reach the end and go back to the AppCoins BDS Wallet.
3. Confirm that a new transaction has appeared and the rewards balance updated.
4. Open the Rewards transaction and click on More to get more details about that specific transaction.

Please, find bellow some screenshots of these steps.


**Reward processing notification:**

![Reward Processing notification](https://raw.githubusercontent.com/Aptoide/appcoins-iab-sample/dev/docs/processing_reward.jpg)

**Reward Received:**

![Rewards received](https://raw.githubusercontent.com/Aptoide/appcoins-iab-sample/dev/docs/reward_received.jpg)


**Transaction in wallet:**

![Transaction](https://raw.githubusercontent.com/Aptoide/appcoins-iab-sample/dev/docs/reward_transaction.jpg)



***

## Campaign details description
**Total Budget:**
The Name of the campaign you're creating.

**Total Budget:**
The total of APPC you want to give away. Please note that these do not include the campaign creation fees.  

**Duration:**
Start and End date for your campaign to be available. After the End date has passed, the campaign will automatically be canceled and all the APPC's that were not used to back to your wallet.

**Cost per attention:**
This value is the amount you're spending from the campaign balance from which, 85% are attributed to the user that earned the reward, 10% are attributed to the store that has distributed your app and 5% are attributed to the OEM.

**Blockchain fees:**
Transactions on BDS are processed and validated on the Ethereum blockchain network that charges fees for this service.
