The capability to manipulate object rapidelly, and with large tolerances is something that can make the difference at higher levels of the competition. But most of the time, only the reliability of your robot matters.

First the actuators need to fit in a given volume dictated by the format of your robot. So choosing how your robot format has an importance.

## Format

The format of the robot is a strategic choice, and we've identified two major variants:
 - **Enclosed robots:** They reserve their allowed volume right from the beginning, using panels all arround their perimeter. They can be seen as a moving box, that sometime open to make an actuator emerge.
 - **Open robots:** They reduce their size to the very minimum, allowing actuators to be mounted externally.

| Fully enclosed (RCVA) | Partially Enclosed (ARIG) | Open (minimally enclosed) (Ze Crazy Team Sr) | Open (Mecapi) | Open (TDS Team 72) |
| -- | -- | -- | -- | -- |
| ![RCVA2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/e0fe2e47-5738-40e4-a3e7-e94c64cecdd1) | ![ARIG2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/f1b06e6c-43c7-4cd9-90dd-c85ad82237a2) | ![ZECRAZYTEAMSR2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/33fceb04-f3d9-43eb-af43-3bf9010ee0ab) | ![MECAPI2024](https://github.com/nesnes/Eurobot-AI/assets/9192862/9ba10686-e27f-41e8-99a5-e8eba111d4f7) | ![TDSTEAM722024](https://github.com/nesnes/Eurobot-AI/assets/9192862/311a56da-0f47-4e4e-9978-1b87dd4b67d4) |

| Criteria | Enclosed    | Open |
| -- | -- | -- |
| default perimeter | often matching the limit to maximize space inside | Way under the limit, all the margin can be converted to deployed perimeter |
| deployed perimeter | often limited by the already-large default perimeter | Actuators can be extended far as the default perimeter is small. |
| storage | most of the internal volume can be used to store elements, but also is the limiting factor | Elements are stored outside of the robot, they are not counted in the perimeter limit but are exposed to the outer world. |
| internal manipulation | Inside volume can be used for various sorting/manipulation, without worrying about external events | Manipulation needs to be done outside of the robot, reducing or at least changing the manipulation/sorting capabilities. |
| year-to-year evolution | Often redesigned every year with new openings for actuators | Can be reused as-is every year with just an actuator redesign. |


