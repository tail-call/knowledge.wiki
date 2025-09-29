- Source: Models for the Game of Liar's Dice
- Authors: Christopher P. Ferguson and Thomas S. Ferguson
- Abstract: An explicit multimove game of competition where a player must occasionally lie and the other must detect the lie is solved.

## 2. The Liar's Die Game:
As an introductory example for this class of games, we consider the game in which there is just one die. Player I rolls the die and observes the outcome, a random integer $X(1)$ taking the values from 1 to 6 with equal probabilities. Then, based on $X(1)$, player I chooses an integer $y(1)$ between 1 and 6 inclusive and makes the claim that the $X(1)$ is (at least) $y(1)$. Then, player II announces whether he doubts or believes I's claim. If II doubts I's claim, then II wins if $X(1) < y(1)$, and I wins otherwise. If II believes, then the game is played over with the roles of the players reversed. Player II rolls the die but this time II must claim a number that is higher than the number previously claimed by his opponent. Thus, II observes a random integer $X(2)$ between 1 and 6, chooses a number $y(2) > y(1)$, and claims that $X(2) \ge y(2)$. Play proceeds similarly in subsequent rounds. If either player claims 6, then the opponent may as well doubt the claim, since that gives the only possible way to win.

We take the payoff to be 1 if player I wins and 0 if player II wins; this is so that the value of the game will represent player I's probability of win under optimal play by both players. The rules allow the game to be repeated at most six rounds, but under optimal play there are at most two rounds as the following theorem indicates.

**Theorem 1:**
(i) The value of the liar's die game is $41/60$.
(ii) An optimal strategy for player I is as follows. If $X(1) \ge 3$, then claim $y(1) = X(1)$. If $X(1) = 2$, then claim $y(1) = 2$ with probability $3/10$, and claim $y(1) = 3$ otherwise. If $X(1) = 1$, then claim $y(1) = 3$ with probability $3/10$, $y(1) = 4$ with probability $5/10$, and $y(1) = 5$ with probability $2/10$. On the second round (if any), doubt any claim by II.
(iii) An optimal strategy for player II is as follows. If $y(1) = y$, then doubt I's claim with probability $p(y)$, where $p(1) = 0$, $p(2) = 0$, $p(3) = 1/3$, $p(4) = 1/2$, $p(5) = 3/5$, $p(6) = 1$. On the second round (if any), claim the minimum of $X(2)$ and $y(1)+1$.

*Proof:* Suppose I uses the indicated strategy. What is II's best reply? If II hears $y(1) = y$, he must doubt if $y = 6$; if $y = 5$, then the probability that $X(1)=5$ is $P(X(1)=5|y(1)=5) = P(X(1)=5, y(1)=5)/P(y(1)=5) = (1/6)/((1/6) + (1/6)(2/10)) = 5/6$; if $y=4$, then $P(X(1)=4|y(1)=4)=2/3$; if $y=3$, then $P(X(1)=3|y(1)=3)=(1/6)/((1/6) + (1/6)(3/10) + (1/6)(7/10)) = 1/2$. If II doubts when $y(1)=5$, he wins with probability $1/6$. If II believes, he wins if and only if he rolls a six (since I is going to doubt whatever he does), so here too he wins with probability $1/6$. In other words, II is indifferent whether to doubt or believe. Similarly, if $y(1)=4$, II wins with probability $1/3$, whether he doubts or believes, and if $y(1)=3$, II wins with probability $1/2$, whether he doubts or believes. If $y(2)=2$, clearly II should believe since I is telling the truth, and then since he knows I is going to doubt his claim, must be at least 3, he should tell the truth if he can and so will win with probability $2/3$. All in all, II may as well doubt any $y(1)>2$ and believe $y(1)=2$, giving I a probability of win $= 2/3 + (1/6)(3/10)(1/3) = 41/60$, as claimed.

*Now suppose II uses the indicated strategy. What is I's best counter strategy? Suppose I sees $X(1)=1$ or $2$; if he claims $3, 4,$ or $5$, he wins with probability $(2/3)(1/2) = 1/3, (1/2)(2/3) = 1/3$, or $(2/5)(5/6) = 1/3$ resp.; if he claims $6$, he loses with probability $1$; if he claims $2$ (1 is worse), he wins with probability $1/3$ also. If I sees $X(1)=3, 4, 5,$ or $6$, his best policy is honesty, and he wins with probability $(1/3) + (2/3)(1/2) = 2/3, (1/2)+(1/2)(2/3)=5/6, (3/5)+(2/5)(5/6)=14/15$, or $1$ resp. I's overall probability of winning is therefore $(1/6)(1/3+1/3+2/3+5/6+14/15+1)=41/60$, as claimed.*

---

## 4. Seven-Category Liar's Dice:
In this section, we consider liar's dice as it is usually played, allowing a player who accepts a call to leave some of the dice on the table and to roll only those dice that he wishes. The dice not rolled are left in view of his opponent. We consider the realistic case in which there are five dice and to avoid cumbersome details, we restrict attention to seven-category liar's dice, in which if a player accepts a claim by an opponent he must then call a higher category. The seven categories in decreasing order are taken to be 5-of-a-kind, 4-of-a-kind, full house, 3-of-a-kind, two pairs, one pair, and 5 different. Note that a straight is considered as a low hand. Straights are relatively infrequent in games in which it is allowed and it does not pay to try to draw to it. The probabilities of these seven categories are computed in Epstein (1967) and listed in the following table.

| Category | \# rolls | probability |
| :--- | :--- | :--- |
| 1. 5 different | 720 | .0926 |
| 2. One pair | 3600 | .4629 |
| 3. Two pairs | 1800 | .2315 |
| 4. 3-of-a-kind | 1200 | .1543 |
| 5. Full house | 300 | .0386 |
| 6. 4-of-a-kind | 150 | .0193 |
| 7. 5-of-a-kind | 6 | .0008 |
| Total | 7776 | 1.0000 |

The rules of seven-category liar's dice are as follows. Player I rolls five dice and claims the dice resulted in one of the seven categories above. Player II, not knowing the outcome of the dice must accept or challenge I's claim. If II challenges I's claim, then I wins iff the dice are in the category claimed by I. If II accepts I's claim, the dice are shown to II and the game is repeated with the roles of the players reversed, but this time II may leave some of the dice as they are and roll the rest. The dice not rolled are shown to the opponent and only the new dice are hidden. Now II must claim a higher category than was claimed previously, and it is I's turn to accept or challenge II. Play continues in this fashion until one of the players challenges the other. If a player ever claims the 5-of-a-kind category, it may be assumed that the opponent will challenge, since there is no higher category to call.

This game is less in player I's favor than the game in which all five dice must be rerolled each time a player challenges. It turns out that using optimal strategies, the game never lasts more than three rounds. The critical case occurs when on the first round I truthfully claims category 2 and II accepts the claim. We denote the game continuing from this point by $G(2, 2)$ and discuss its solution first.

Suppose then that the last roll resulted in **one pair**. It is clear that the roller should leave the pair down and roll the remaining three dice. Using such a strategy, the probabilities of improvement to other categories are:

| Category | \# rolls | probability |
| :--- | :--- | :--- |
| 2. One pair | 60 | .2778 |
| 3. Two pairs | 60 | .2778 |
| 4. 3-of-a-kind | 60 | .2778 |
| 5. Full house | 20 | .0926 |
| 6. 4-of-a-kind | 15 | .0694 |
| 7. 5-of-a-kind | 1 | .0046 |
| Total | 216 | 1.0000 |

The roller should be truthful if he improves, that is, if he rolls one of the categories 3 through 7. If he does not improve, he should claim category $y$ with probability $Q(y)$, where

$$Q(6) = 9/215 = .0419$$
$$Q(5) = 11/100 = .1100$$
$$Q(4) = 8/15 = .5333$$
$$Q(3) = 1 - \text{the above} = .3148$$
The main property of this strategy is that the second player is indifferent as to what he should do if he hears a 4, 5 or 6. For example, suppose he hears a 6; then the probability the roller has 4-of-a-kind is $(15/216)/((15/216) + (60/216)(9/215)) = 215/251$. If he challenges, he wins with probability $36/251$; if he accepts, he wins only if he can roll 5-of-a-kind (since his opponent will surely challenge), which happens with probability $1/6$ if he has 4-of-a-kind and with probability $1/216$ if he has a pair, and so with overall probability $(215/251)(1/6) + (36/251)(1/216) = 36/251$. Thus he is indifferent if he hears a 6, and similarly if he hears a 4 or a 5. If he hears a 3, he should accept and, since his opponent will challenge any claim he makes, should lose with probability $120/216$. His overall probability of losing may be computed assuming he challenges 4,5,6 and 7 to be

$$(1 + 15 + 20 + 60)/216 + (120/216)(60/216)(1 + .3148) = .6473... \quad (4.2)$$
The roller can win with this probability at least. To see that this is the value of $G(2, 2)$, we find the optimal strategy of the second player. The second player should challenge a claim of $y$ with probability $p(y)$, where $p(2) = p(3) = 0$, $p(7) = 1$, and $p(4), p(5)$ and $p(6)$ are chosen to make the roller indifferent concerning what to call if he rolls a 2:

$$(1 - p(4))(180/216) = (1 - p(5))(200/216) \quad (4.3)$$
$$= (1 - p(6))(215/216) = 120/216$$
which gives $p(4) = 1/3$, $p(5) = 2/5$, and $p(6) = 19/43$. Since this guarantees the second player that he loses with probability no more than (4.2), this must be the value of the $G(2, 2)$.


### Theorem 3: The value of seven-category liar's dice is .55919...
I's optimal strategy is as follows. On the first round, if I rolls category 3,4,5,6 or 7, he claims the truth; if I rolls category 1, he claims category 2; if I rolls category 2, he claims category $x$ with probability $P(x)$, where

$$P(6) = 3/430 = .007$$$$P(5) = 11/400 = .027$$$$P(4) = 8/45 = .178$$$$P(3) = 2/5 = .400$$$$P(2) = 1 - \text{the above} = .388$$

On the second round, I should challenge any claim by II unless I truthfully claimed category 2 in the first round, in which case he should challenge a claim of $y$ by II with the probabilities $p(y)$, associated with (4.3).

II's optimal strategy is as follows. On the first round, II should challenge a claim of $y$ by I with probability $q(y)$ where $q(1) = 0$, $q(2) = 0$, $q(7) = 1$, and $q(3)$ to $q(6)$ are chosen to make I indifferent concerning what to call if he has category 2:

$$(1 - q(3))(120/216) = (1 - q(4))(180/216)$$$$= (1 - q(5))(200/216)$$$$= (1 - q(6))(215/216) = 1 - .6473$$

which gives $q(3) = .3651$, $q(4) = .5768$, $q(5) = .6191$, and $q(6) = .6457$. On the second round, II should try to improve the roll except that with two pair he should leave one pair and reroll three dice. Then, II should tell the truth if possible unless he has accepted a truthful claim of 2 or 1. If he has accepted a truthful claim of 2, he should use the $Q$ of (4.1). If he has accepted a truthful claim of 1, he may use I's strategy of the first round, since this never requires a claim of 1.

**Sketch of proof:** One may check that if I uses the indicated strategy, then II is indifferent as whether to challenge a 3 4 5 or 6. Thus assuming that II challenges 3 through 7, we find that the probability that I wins is $P(\text{I rolls 1})P(\text{II rolls 1 or 2}) + P(\text{I rolls 2 and calls 2})(1 - \text{val}(G(2, 2))) + P(\text{I rolls 3 through 7}) = (720/7776)(4320/7776) + (3600/7666)(.388)(1 - .6473) + 3456/7776 = .55919...$ If II uses his indicated strategy, one may also check that I's indicated strategy is optimal against this.