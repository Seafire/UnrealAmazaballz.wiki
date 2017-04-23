# BP_LaserObstacle

### Exposed Variables
| Name | Type | Description |
| --- | --- | --- |
| Death Delay | Float | How long will it take for the player to respawn after interacting with this? |
| Destroyed After Use | Boolean | Will the obstacle be destroyed after the first use? |

### What does it do?
This obstacle provides a laser between two points that will instantly kill players if they collide with it. Also note that you can attach a `C MovingObject` component to make the laser obstacle move around.