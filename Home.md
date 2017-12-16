# poker hands with python（扑克）
## 1. representation 怎么表示一副牌？
一副牌去掉大小王，共52张：4种花色，每种13张。
4张花色为：Heart（红心），Diamond（方片），Spade（黑桃），Club（草花）
4种花色我们使用 'H', 'D', 'S', 'C' 表示。
数字（ranks）很容易表示："23456789TJQKA"
一种花色 + 数字，唯一确定一张牌，如 "5H"就是红心5.

##2. generate deck（生成一副牌）
这在python中非常容易。使用list comprehension（列表解析式）
xuef_deck = [r+s for r in "23456789TJQKA" for s in "HDSC"]
生成的牌如下：
['2H', '2D', '2S', '2C', '3H', '3D', '3S', '3C', '4H', '4D', '4S', '4C', 
 '5H', '5D', '5S', '5C', '6H', '6D', '6S', '6C', '7H', '7D', '7S', '7C', 
 '8H', '8D', '8S', '8C', '9H', '9D', '9S', '9C', 'TH', 'TD', 'TS', 'TC', 
 'JH', 'JD', 'JS', 'JC', 'QH', 'QD', 'QS', 'QC', 'KH', 'KD', 'KS', 'KC', 
 'AH', 'AD', 'AS', 'AC']
刚买的新牌应该是下面这样的：
[r+s for s in "HDSC" for r in "23456789TJQKA"]

##3. shuffle（怎么洗牌）
洗牌其实就是追求无序，而随机便是在创造一种无序。自然就要使用随机函数。python的random module
\# 先引入 random 模块
import random
\# shuffle
random.shuffle(xuef_deck )
\# 至此摆在你面前的这副牌（xuef_deck）便是洗好了的
当然，这牌是我的，玩完记得还给我。

##4. deal（发牌）
\# num_palyers 几个人玩？ 每人几张牌（n）？
你要6个人玩牛牛，那num_players, n = 6, 5

\# 怎么表示一次持牌？
table = [[ ], [ ], [ ], [ ], [ ], [ ]] # 形象点，表示一组牌放在桌上

\# 发牌（deal）
`def deal(numhands, n=5, deck=mydeck):`
    `# generate n players`
    `dealer, circle = [], 0`
    `[dealer.append([]) for i in range(numhands)]`
    `# shuffle cards（洗牌）`
    `random.shuffle(deck)`
    `# deal cards（发牌）`
    `for card in deck:`
       `dealer[circle%numhands].append(card)`
       `circle += 1`
       `if circle == n * numhands:`
           `break`
    `return dealer`
\# 玩一局
table = deal(6) # 6个玩家
# 大家亮牌
['7H', '9S', '9C', 'JH', '4D']
['3H', 'AC', '8C', '2C', '8H']
['QD', '3S', '2S', '4H', '8S']
['KS', 'TD', '2H', '5S', '9H']
['5H', '6S', 'JD', 'KH', '4C']
['AH', 'KC', 'TC', '7S', '8D']

##5. 谁赢了？（rules）
这就是poker hand 的核心部分了
poker hand 的详细规则参见wiki：_https://en.wikipedia.org/wiki/List_of_poker_hands _
这再次向我们展示了wiki的用处。
ps：规则部分下次再说
