This is a simple tutorial how to stake your current submission directly via Ethereum blockchain using [MyEtherWallet](https://www.myetherwallet.com).

# Prerequisities

* please make sure you have read the [Rules](https://numer.ai/rules), especially the sections *Stake NMR* and *Stake NMR With Custom Ethereum Address*
* make sure you work with the legit [MyEtherWallet](https://www.myetherwallet.com) site and not with some scam site by double checking the URL and the certificate
* your ETH wallet **must hold enough NMR** tokens to stake and **enough ETH** to cover transaction fees (gas spent); typical transaction will cost about 0.001 ETH; so something like 0.1 ETH is more than enough for long time
* make sure you find out your actual wallet address (you can use *View Wallet Info* to open your wallet, find out your balances and your wallet address)
* make sure you add your wallet address to your *Personal Addresses* list in [Balances](https://numer.ai/balances) of the numer.ai website while logged into an account you want to stake for; double check that the address is listed there before doing anything; failing on this step will cause your stake to be invalid

# Steps

* open [MyEtherWallet - Contracts](https://www.myetherwallet.com/#contracts) in your browser
* in other browser tab/window open the [Numeraire Contract Code](https://etherscan.io/address/numeraire.eth#code)
* in MyEtherWallet window, type the NMR contract address into the *Contract Address* field (it should be `0x1776e1F26f98b1A5dF9cD347953a26dd3Cb46671`)
* from the *Contract Code* in the other window, find the *Contract ABI* source (in the *Contract Source* tab) and copy the whole content (the large JSON string) to the clipboard

![copy contract ABI](images/contract-abi.png "Copy Contract ABI")

* go to your MyEtherWallet window and paste the whole string to the *ABI / JSON Interface* field
* press the **Access** button

![selecting the contract](images/w1.png "Selecting the contract")

* it will now diplay additional controls; you can now select a function of the contract to invoke and fill its arguments
* in the method list select the `stake` function
* now you can fill the arguments:
  * `_value` - how many NMR would you like to stake; it should be your value multiplied by 1000000000000000000 (1e18), so to stake 15 NMR put `15000000000000000000` - or better - put `15e18` (exponential notation); to put 15.24 NMR put `1524e16`; obviously you cannot stake more than your NMR balance; there is no minimum to stake
  * `_tag` - put your numer.ai username here (in lowercase); make no mistake
  * `_tournamentID` - always set to 1
  * `_roundID` - put the current round number here (it is usually displayed at the top of the numer.ai website if you are logged in, together with *Days Remaining* counter)
  * `_confidence` - put your confidence here; multiply your value by 1000 (it has 3 decimals); so 0.08 will be set as `80`

![filling arguments in](images/w2.png "Filling arguments in")

* unlock your wallet and press the **WRITE** button
* you will get the **Warning** pop-up, where you can fill *Amount to send* (leave it zero) and change the prefilled *Gas Limit* (leave what is prefilled there, it should be fine)
* press the **Generate Transaction** button

![generate transaction](images/w3.png "Generate Transaction")

* confirm the broadcast by pressing **Yes, I am sure! Make transaction.** button or panic and press the **No, get me out of here button!**
* watch your transaction (a link to EtherScan will be presented to you few seconds after you confirm)
* [Successful Stake Transaction Example](https://etherscan.io/tx/0xb8786a2b4da4a13ffa551d26b0060c39a739f8b08b36c6b16d948b33ad1a64b5)

Happy staking!

# Important Remarks

* do not mix direct, on-blockchain staking with staking at the website within the same round; **it won't work!**
* do not stake too late in the round; the stake transaction must be broadcasted to the network and confirmed on the blockchain with the timestamp belonging to the round you stake for and this can take few minutes; if you attempt the stake too late, it will be refused and the transaction will look like this: [Failed Stake Example](https://etherscan.io/tx/0xccc14504183761debfb0399450532077559adabc704cd970b1a9dbc81d41bf86) - notice the *Bad Instruction* error
