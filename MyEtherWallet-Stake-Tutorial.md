This is a simple tutorial how to stake your current submission directly via Ethereum blockchain using `https://www.myetherwallet.com`.

### Prerequisites

* Read the *Stake NMR* and *Stake NMR With Custom Ethereum Address* in [Rules](https://numer.ai/rules) to learn more about staking
* Always check the URL of MyEtherWallet to ensure it is not a scam website
* Your ETH wallet must hold enough NMR tokens to stake and enough ETH to cover transaction fees (gas spent).  Typical transaction cost is ~0.001 ETH.

### Steps

* In MyEtherWallet, click View Wallet Info find your wallet address.  
* Log into your numer.ai account.  Go to [Balances](https://numer.ai/balances).  Add your wallet address under Personal Addresses.  Double check that it is listed here.  If it isn't your stake will be invalid.
* Go to the Contracts tab in MyEtherWallet.  Paste in the Contract Address `0x1776e1F26f98b1A5dF9cD347953a26dd3Cb46671`
* In another tab, open the [Numeraire Contract Code](https://etherscan.io/address/numeraire.eth#code).  Copy the Contract ABI code.  Paste it into the MyEtherWallet Contract Source tab.  

![copy contract ABI](images/contract-abi.png "Copy Contract ABI")

* Press the Access button.

![selecting the contract](images/w1.png "Selecting the contract")

* You can now see functions of the contract to invoke.  Select the `stake` function.  The arguments should be:
  * `_value` - How many NMR would you want to stake.  It should be your value multiplied by `1000000000000000000` (1e18), so to stake 15 NMR put `15000000000000000000`, or `15e18`.  
  * `_tag` - Put your numer.ai username here in lowercase.
  * `_tournamentID` - Always set to 1.
  * `_roundID` - Put the current round number here.  You can find it at the top of the numer.ai website if you are logged in, next to the Days Remaining counter.
  * `_confidence` - put your confidence here; multiply your value by 1000 (it has 3 decimals); so 0.08 will be set as `80`

![filling arguments in](images/w2.png "Filling arguments in")

* unlock your wallet and press the **WRITE** button
* you will get the **Warning** pop-up, where you can fill *Amount to send* (leave it zero) and change the prefilled *Gas Limit* (leave what is prefilled there, it should be fine)
* press the **Generate Transaction** button

![generate transaction](images/w3.png "Generate Transaction")

* confirm the broadcast by pressing **Yes, I am sure! Make transaction.** button or panic and press the **No, get me out of here button!**
* watch your transaction (a link to EtherScan will be presented to you few seconds after you confirm)
* [Successful Stake Transaction Example](https://etherscan.io/tx/0xb8786a2b4da4a13ffa551d26b0060c39a739f8b08b36c6b16d948b33ad1a64b5)

### Notes

* do not mix direct, on-blockchain staking with staking at the website within the same round; **it won't work!**
* do not stake too late in the round; the stake transaction must be broadcasted to the network and confirmed on the blockchain with the timestamp belonging to the round you stake for and this can take few minutes; if you attempt the stake too late, it will be refused and the transaction will look like this: [Failed Stake Example](https://etherscan.io/tx/0xccc14504183761debfb0399450532077559adabc704cd970b1a9dbc81d41bf86) - notice the *Bad Instruction* error