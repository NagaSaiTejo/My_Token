# MyToken (MTK)

## Overview
MyToken (MTK) is a simple ERC-20 compatible token built on the Ethereum blockchain for learning and demonstration purposes.  
This project was created to understand how ERC-20 tokens work, how smart contracts are written in Solidity, and how RemixIDE is used for deployment and testing.

---

## Token Details
- **Name:** MyToken  
- **Symbol:** MTK  
- **Decimals:** 18  
- **Total Supply:** 1,000,000 MTK (minted to deployer)

Total supply in contract format:  
1000000000000000000000000


---

## Features
- ✔ Standard ERC-20 implementation  
- ✔ Transfer tokens between addresses  
- ✔ Approve another address to spend tokens  
- ✔ `transferFrom` delegated transfer functionality  
- ✔ Balance tracking using `balanceOf`  
- ✔ Allowance tracking using `allowance`  
- ✔ Transfer & Approval events emitted for transparency  

## How to Deploy

1. Open **Remix IDE** → https://remix.ethereum.org  
2. Create a new file: `MyToken.sol`  
3. Paste the Solidity contract code  
4. Go to **Solidity Compiler**  
   - Compiler: **0.8.x**  
   - EVM Version: **London**  
5. Click **Compile**  
6. Go to **Deploy & Run Transactions**  
   - Environment: **Remix VM (London)**  
7. Enter constructor values:
   - **name:** MyToken  
   - **symbol:** MTK  
   - **decimals:** 18  
   - **initialSupply:** `1000000000000000000000000`  
8. Click **Deploy**


## How to Use

### 🔹 Check Balance
```solidity
balanceOf(address account)

🔹 Transfer Tokens
transfer(address to, uint256 amount)

🔹 Approve Spender
approve(address spender, uint256 amount)

🔹 Check Allowance
allowance(address owner, address spender)

🔹 Delegated Transfer
transferFrom(address from, address to, uint256 amount)

Testing Performed
✔ Transfer Test

Sent 1 MTK from deployer to another account

Deployer balance decreased

Receiver balance increased

✔ Approve Test

Deployer approved spender for 1 MTK

✔ Delegated Transfer Test

Spender successfully executed
transferFrom(deployer, thirdAccount, 1 MTK)

✔ All events emitted correctly

Screenshots:
All screenshots are stored inside:
/screenshots

Includes:

compilation.png
deployment.png
token-info.png
transfer-test.png
events.png

What I Learned:

How ERC-20 tokens work internally,
How balances and allowances are managed,
How smart contracts are deployed using Remix,
How approve + transferFrom enable delegated transfers,
Understanding of Solidity basics (mapping, events, require statements),
Complete lifecycle of deploying and interacting with a token.

Repository:
GitHub Link: https://github.com/NagaSaiTejo/My_Token

License
This project is licensed under the MIT License.