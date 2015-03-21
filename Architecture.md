## model Game
### Attributes
1. winner (could be space, :team1, :team2, :draw)
2. field

### Relations
1. Game has_one team1(Team)
2. Game has_one team2(Team)
4. Game has_many turn(Turn)

## model Team
### Attributes
1. life
2. star

### Relations
1. Team has_many Players(User)

## model Player
## Attributes
1.　has_many Hand(Card)

***

# Gamelogs
## model Turn
### Attributes
1. field
2. team1_life
3. team2_life
4. team1_star
5. team2_star

### Relations
1. Turn has_many Turn_Players

## model Turn_Player
### Attributes
1. hand
2. 