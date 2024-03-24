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



