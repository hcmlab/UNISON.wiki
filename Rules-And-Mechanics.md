# Gameplay

The game starts with everyone being at home. Every player is initialized with a certain amount of MU, HP, a Learning Speed and an infection status. Initially their ED is 1. They can now visit the other stations with the restriction that they have to choose between the office and the school every round and can visit one of them only once per round. After each round the players lose 10 HP and if they are infected with a virus another 10 HP. Additionally, if they encountered an infected person in one of the stations, there is a chance that they become infected. Every round consists of two phases: The daylight phase, during which they can go to the office, school, town hall, and mall, and the evening phase, in which they have to choose between visiting the lounge, home, and the town hall if there is a town hall meeting.

The duration of the **Day Phase** can be customized before starting the game and has the same duration throughout each round. The **Night Phase** has no set duration and can only be ended by the host.

# Players

Players have the following six attributes:


Attribute | Setup | Notes
-- | -- | --
Money Units (MU) | Random value between 40 and 15 (normal distribution) | Player wealth, can be increased through working (int)
Health Points (HP) | Random value between 40 and 15 (normal distribution) | Represents player health and reflects cost of living (int)
Infection Status | Random (Bernoulli) | Player virus infection state (boolean)
Learning Speed (LS) | Random integer between 50 and 15 divided by 100 (normal distribution) | Determines how much education level increases on learning (double)
Stress Level (SL) | 0 | Adds an additional penalty on health point loss, increases through working and learning (int)
Education Level (EL) | 1 | Affects the income (int)

# Actions 

Players can take the following **logged** actions within the various stations:


Action | Location | Phase | Cost (MU) | Effect
-- | -- | -- | -- | --
Create Petition | Town Hall | Evening | - | Making a petition available for voting
Vote on Petition | Town Hall | Day | - | Decision comes into effect or not
Close Petition | Town Hall | Evening | - | Close a petition therefore deciding if it will take effect (Automatically matches all yes and no votes)
List all open petitions | Town Hall | Day / Evening | - | Display all currently open petitions
Delete petition | Town Hall | Evening | - | Deletes a petition opened by this player
Buy Health Points | Mall | Day | 10 | Increases health points (health gain is decreased for every prior usage)
Buy Disinfectant | Mall | Day | 10 | Grants immunity to infection for the round
Buy Health Check | Mall | Day | 15 | Grants details on health status, including stress level, infection status and health points
Gift to other Player | Mall | Day | Custom | Transfers Money Units to another player as a gift
Invest in stocks | Mall | Day | Custom | Grants a dividend (15%) in money units, boosts the economy
Invest in Vaccination Fund | Mall | Day | Custom | Increases the chance to find a vaccine
Work | Office | Day | - | Increases the money units (2 * office factor which is initially 5 * education level) and stress level
Learn | School | Day | 10 | Increases the education (Change equals the learning speed of the player) and stress level (By 4)
Relax | Lounge | Evening | 5 | Decreases the stress level
Buy Care Package | Hospital | On Entry | 20 | Reduces the hospital stay to one day
The following Actions are listed for a complete list only as they happen implicitly
Visit | Mall | Day | - | Enter the building if possible
Exit | Mall | Evening | - | Leave the building if possible
Visit | Town Hall | Day / Evening | - | Enter the building if possible
Exit | Town Hall | Day | - | Leave the building if possible
Visit | Market Square | Day / Evening | - | Enter the building if possible
Exit | Market Square | Day / Evening | - | Leave the building if possible
Visit | Home | Day / Evening | - | Enter the building if possible
Exit | Home | Day / Evening | - | Leave the building if possible
Visit | Office | Day | - | Enter the building if possible
Exit | Office | Day | - | Leave the building if possible
Visit | School | Day | - | Enter the building if possible
Exit | School | Day | - | Leave the building if possible
Visit | Lounge | Evening | - | Enter the building if possible
Exit | Lounge | Evening | - | Leave the building if possible

> Note: Work and Learn are exclusive from one another. Only one of these actions can be performed in a round and not more than once. Meaning a player has to choose if they want to learn or work.

# Stations

* There are eight stations that players can or must visit:
* The mall (supermarket, bank, pharmacy), where players can purchase goods and services that they require or are helpful for the game.
* The office, where players can earn money.
* The lounge, where players can reduce their stress level.
* The school, where players can learn and raise their education.
* Home, where players can be in quarantine and gain information about the gameplay.
* The town hall, where they can decide on changes that affect the gameplay
* The hospital, where people are staying that run out of HP
* Market Square that acts as a social infoboard

## Mall

Accessibility | Actions
|--|--|
Day Phase | Buy HP, Buy Disinfectant, Buy Health Check, Gift, Invest in Stocks, Invest in Vaccination Fund


