
### ライブラリの機能について

* ERC20の基本的な通貨作成(StandardToken)、+αでOwnable、Pausable、Mintable、Burnableなどの機能が追加できる

#### よく使われるライブラリ

* SafeMath
  * https://openzeppelin.org/api/docs/math_SafeMath.html
  * 四則演算
  * uint256利用
* Ownable
  * https://openzeppelin.org/api/docs/ownership_Ownable.html
  * Owner権限の変更
* Pausable
  * https://openzeppelin.org/api/docs/lifecycle_Pausable.html
  * トークンの送信処理制御
* StandardToken
  * https://openzeppelin.org/api/docs/token_ERC20_StandardToken.html
  * ERC20標準トークン
  * allowance, approve, decreaseApproval, increaseApproval、transferFromといったERC20の標準インターフェース実装
  * ERC20, BasicToken継承
* PausableToken
  * https://openzeppelin.org/api/docs/token_ERC20_PausableToken.html
  * StandardTokenの関数に対してwhenNotPaused modifierを追加、オーバーライドしてる
  * StandardToken, Pausable継承
* MintableToken
  * https://openzeppelin.org/api/docs/token_ERC20_MintableToken.html
  * StandardToken, Ownable継承
  * Mint(トークンの枚数追加)可能なToken
  * コインオーナーのみ利用可能
  * StandardToken, Ownable継承
* BurnableToken
  * https://openzeppelin.org/api/docs/token_ERC20_BurnableToken.html
  * Burn(トークンの枚数削除)可能なToken
  * BasicToken継承

#### その他

* TokenVesting
  * https://openzeppelin.org/api/docs/token_ERC20_TokenVesting.html

* CappedToken
  * Mintable token with a token cap.
  * https://openzeppelin.org/api/docs/token_ERC20_CappedToken.html

* TokenTimelock
  * TokenTimelock is a token holder contract that will allow a beneficiary to extract the tokens after a given release time.
  * https://openzeppelin.org/api/docs/token_ERC20_TokenTimelock.html

### 基本的な利用方法

ERC20の標準的なトークンを作るには

```solidity

```

### OpenZeppelinを利用しているプロジェクト

* Aragon
* Storj
  * https://github.com/storj/storj-contracts
  * StandardToken利用
* Augur
* Omisego
* TIERION
* CIVIC

などなど


### link 

* https://openzeppelin.org/
* https://openzeppelin.org/api/docs/token_ERC20_CappedToken.html
* https://github.com/OpenZeppelin/openzeppelin-solidity/tree/v1.8.0/contracts/token/ERC20