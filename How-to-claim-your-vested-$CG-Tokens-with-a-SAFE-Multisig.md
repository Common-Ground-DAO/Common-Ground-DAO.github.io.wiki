# Intended Audience
1. You have received $CG Tokens on a vesting smart contract
2. You want to claim those $CG Tokens from that vesting contract
3. Your claiming wallet is a SAFE Multisig (as opposed to an EOA Wallet)

# Why this Article
Claiming your $CG Tokens usually happens through the dedicated "mini app" inside of Common Ground ([link](https://app.cg/c/commonground/plugin/e477e4d1-ba6e-4d0c-9126-c49807dbbb54/))

However, the Wallet Connect widget in the Claim Mini App does not work for SAFE Wallets due to a security restriction. Once this changes this article becomes superfluous.

# How to Claim with your SAFE Wallet

## Requirements
You need your vesting smart contract address

## Steps
1. Go to https:// eth.blockscout.com/address/ *[your vesting smart contract address]* ?tab=read_write_contract
2. Click "Connect Wallet", choose "Wallet Connect", then click "Copy link"
3. In another tab, open the SAFE app. On top, left of the "Connect" Button, there's a WalletConnect icon. After clicking that, paste the link you copied in step 2)

4. Your Safe is now connected to blockscout. Go back to the blockscout tab, click on "Write Contract", click the "release" function that has a "token (address)" field. There, paste the Common Ground token address, which is 0xDdeb1a370A88c5bcB6ec10191C03F8eC1d2Bd6fA

<img width="1027" height="647" src="https://github.com/user-attachments/assets/6a7142da-5e2e-4507-9bb0-8fb851cac458" />

5) Now click "Write" and go back to the Safe tab. There, you should now see a prepared transaction you need to sign.

6) Congratulations - you've successfully claimed you CG tokens.