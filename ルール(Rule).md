### カード (Cards)
**カード** とは、以下の5つの特徴を持つオブジェクトのこと。通常、カード状のもので表される。
(**Card** is an object which has these five characteristics. Usually they are represented by cards.)

* **名前**(name): カードを区別するための任意の文字列。(Any string to distinct cards.)
* **HP**: カードの持つ生命力を表す。(Represents vitality of cards.)
* **SPD**: カードの素早さを表す。(Represents agility of cards.)
* **ATK**: カードの物理攻撃の威力を表す。(Represents the power of physical attack.)
* **ITL**: カードの魔法攻撃の威力を表す。(Represents the power of magical attack.)

カードは以下の制約をすべて満たす必要がある。逆に、制約に従うカードはすべて使用可能である。(Cards must satisfy the following restrictions, vice versa.)

* HP, SPD, ATK, ITL がいずれも非負整数であること。特に、 ``HP > 0`` 。(HP, SPD, ATK, and ITL are nonnegative integers. Especially, ``HP > 0``.)
* HP, SPD, ATK, ITL の合計値がちょうど 200 に等しいこと。(The total of HP, SPD, ATK, and ITL is exactly equal to 200.)

### デッキ (Decks)
**デッキ** とは、5枚のカードからなる束。(**Deck** is a pile of 5 cards.)

* カードは重複していてもよい。(A deck may contain two or more same cards.)
* 他のプレイヤーにデッキの内容を公開する必要はない。(Player need not reveal their deck to other players.)

ゲームに参加するプレイヤーは、それぞれ自分のデッキを1つ用意しておくこと。(People participating game each need to prepare one deck in advance.)

### ゲームの流れ (Flow of game)
* 両プレイヤーは、それぞれ自分のデッキからカードを1枚、秘密裏に選ぶ。(Each player chooses one card from their deck secretly.)
* 選ばれた2枚のカードを、同時に公開し、戦場に出す。(Reveal the chosen cards simultaneously and put them onto the battlefield.)
* **戦闘フェイズ** を繰り返し行う。(Do **combat phase** repeatedly.)

#### 戦闘フェイズ (Combat phase)
* **攻撃選択** (Attack selection):
  * 両プレイヤーは、「物理」か「魔法」かを同時に選ぶ。(Each player chooses "Physical Attack" or "Magical Attack".)
  * ただし、戦場に出ているそのプレイヤーのカードが、直前の戦闘フェイズからずっと戦場に出ているなら、そのプレイヤーは直前に選んだ選択肢を選べない。(However, player whose card is on the battlefield since the previous combat phase or before can't select the same alternative as the previous one.)
    * すなわち、カードが戦場にあり続けるかぎり、物理→魔法→物理→……のように交互に選択する。(In other words, players must select these alternatives in turn for as long as their card is on the battlefield, such as "Physical" -> "Magical" -> "Physical" -> ... .)

* **戦闘** (Combat):
  * SPD の高いほうは、その所有者が選択した方法で、他方に **攻撃** を行う。その後、低いほうが高いほうに攻撃を行う。(The card on the battlefield with higher SPD **attacks** the other, and then, the card with lower SPD attacks the other.)
    * 戦場に出ている2枚のカードの SPD が等しいときは、無作為に選ばれた一方が他方を攻撃し、その後、後者が前者を攻撃する。(If both cards have the same SPD's, one chosen at random attacks the other, and then, the later attacks the former.)
  * 攻撃されたカードの HP は、ゲームが終わるまで恒久的に減少する。減少量は、攻撃側プレイヤーが物理を選んでいたなら、攻撃側カードの ATK に等しく、魔法を選んでいたなら、その ITL に等しい。(When a card is attacked, its HP is reduced permanently until end of the game. The diminution is equal to ATK of the attacker if its owner selected "Physical Attack", or equal to its ITL if they selected "Magical Attack".)
  * 攻撃によりカードが死亡したなら (すなわち、HP が 0 以下まで減少したなら)、そのカードをゲームから取り除き、その所有者は自身のデッキにある他のカードを戦場に出す。このとき、戦場に出すカードがデッキになければ、そのプレイヤーの **敗北** でゲームを終える。その後、戦闘を終了し、新たに戦闘フェイズを開始する。(When a card died, that is, its HP reduced to 0 or less, then remove that card from the game and its owner put another card from their deck onto the battlefield. If the deck contains no cards to put then that player **loses** and game ends. After that, terminate current combat, and restart new combat phase.)