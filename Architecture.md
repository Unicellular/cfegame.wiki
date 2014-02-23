## model Game
### Attributes
1. begin
2. end

### Relations
1. Game has_one team1(Team)
2. Game has_one team2(Team)
3. Game has_one winner(Team)
4. Game has_many Turns

## model Team
### Attributes
