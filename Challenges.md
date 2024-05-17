To have great level of performances, the robots should solve the following challenges:

- **Displacement [MECA+SOFT]:** Might seem obvious, good displacement capabilities are key to move the precious actuators to the things that need manipulation. If displacement is not reliable, there will be no usage of the other robot capabilities.
- **Localization [ELEC+SOFT]:**: Might seem obvious, but often too much ignored, knowing (and not guessing) the position of the robot is key to perform any action. The vast majority of team uses relative technics rather than absolute ones, but this growing error that comes with relative technics is a source of many frustrations.
- **Intelligence [SOFT]:**: The capacity of a robot to detect a situation and react is key. There is always a ton of things to do, so waiting for a collision avoidance, or having a too limited set of action will prevent the robot from doing what you want. The robot should be fed with a large list of possible actions, each associated to activation conditions. The robot should be able to move to the desired location even if there are obstacles to avoid.

> Answering all the challenges in a single year is more than extremely difficult. We'll recommend to follow the order above in your development goals even if it takes more than a year. Once a challenge is clear you should have worked so the solution can be reused the next year, even by other people.

> **Software is *always* the limiting resource** Software always have to be in the loop at some point, there is a ton of subject to cover, and actual tests with hardware (called integration tests), will come late in the project. So you should always take decisions that will simplify the software task. Saying "this encoder offset will be fixed in software" or "this sensors will be filtered in software" are feasible sentences, but will reduce more than you imagine the capabilities of your robot, due to the added complexity and the time wasted on this software fix.
If the software people are resolving other issues than the challenges above, this will impact the end result of the whole team.

Some other topics might seem like important challenges but are not:
- **Actuation**: Great actuators are often extremely simple. Best actuators combine large tolerances and reliable manipulations. Without actuators, a robot can often still perform a lot of task thanks to its displacement capabilities and minor mechanical hacks, so actuators should not be a priority.

## Displacement
The type of displacement dictates a lot of things from the number of motor to buy to the type of actions the robot will be able to do. It is very important to understand the implications of each solution.
 - **Differential:** Those robots have two wheels/motors, often centered (recommended), allowing them move in straight line, turn on themselves, and (in rare cases) follow some curves. This is the most common displacement type due to the *apparent* simplicity and historical reasons.
 - **Omnidirectionnal:** Those robots have between 3 and 4 wheels/motors and exists in different configurations (holonomic, meccanum, etc.). They allow a full range of motion, meaning that they can turn of themselves while moving in any direction. This is a rapidly growing type of displacement among robots of the event.

 *Other type of displacement exist, and have been seen at the competition, but are whether too complex or too unpractical to be listed here as a potential recommendation.*

| Differential (RCVA) | Differential (MiAM Robotique) | Meccanum (Mars Attack) | Holonomic (Karibous) | Holonomic (Hololutek) | Holonomic (TDS Team 72) |
| -- | -- | -- | -- | -- | -- |
| ![RCVA2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/32ade3ab-bc1f-4dba-80f3-b0b691a2ddda) | ![MIAM2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/0093789a-e050-495a-9ed3-cdef4ddc2fb9) | ![MARSATTACK2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/fbe3e1c4-a986-47ae-a5b2-aec6e9e5d979) | ![KARIBOUS2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/05a856df-8e63-42fa-a0de-c7e80a38ebd4) | ![HOLOLUTEK2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/af0b6af1-893a-4879-b871-b30b2f6a595b) | ![TDSTEAM722024](https://github.com/nesnes/Eurobot-AI/assets/9192862/55004147-3656-4fc9-ac03-d2c151258c15) |

| Criteria | Differential | Omnidirectional |
| -- | -- | -- |
| Displacement speed | Acceleration and peak speed are high, but some time is lost maneuvering | Acceleration and peak speed are often a bit lower, but this is more than compensated by their lack of maneuvering needs |
| Agility | Some movements, especially close to the borders, are complex to do reliably. In reality, curves are often too complex for teams to implement them | They are the most agile, being able to do any movement anywhere on the table, in any orientation |
| Mechanical complexity | With only two motor/wheel, they are, in a way, simpler to build. But to reach reasonable performances, they'll require two additional encoder wheel that must be precisely aligned with the driving wheel while moving freely vertically to keep floor contact. | Starting at 3 motors, the complexity is low as less precision and no additional wheel are required. |
| Motorisation type  | Compatible with with DC, Stepper, and Brushless motors | Compatible with Stepper and Brushless motors. (DC are technically usable but not recommended as they can be harder to control at low speed) |
| Electronic complexity | Simple, but gets more complicated when using encoders (and you'll need encoders in the end) | Simple with stepper motors, but choosing a brushless motorization will increase the complexity |
| Software complexity | Motor control in simple. But controlling the robot position / orientation is more complicated (as both cannot be corrected independently)  | Thought to be more complex, but this is actually very simple, and we would say it is the simplest type of displacement to implement. Position and rotation can be corrected at the same time, with basic regulation. The formulas to know how fast a wheel should turn are [super simple](http://sitecv.free.fr/holonome/holonome.htm). |
