# Lab 2 - Soldering and Reverse Engineering

## By: Olivia Lohre, Chrissy Witt and Payton Suellentrop
# Summary
The goal of this lab was to learn the techniques associated with soldering circuit components as well as how to build a robot model based on a set of instructions and a finished replica. The idea behind reverse engineering is that by examining and taking apart a product, this helps better understand how the parts are put together in order to make the whole. The outcome of this lab resulted in a finished robot that is able to used sensors to have the ability to follow a black line on the floor.

Lab goal; summary of work performed; summary of outcome
Lab 1 will be somewhat different since this is an introduction to the equipment.
# Materials
Part 1: Tinning
* Soldering iron
* Solder
* Sponge or wet paper towel
![img_5326](https://user-images.githubusercontent.com/46691831/52249358-a8108e80-28c0-11e9-8db3-94d23b468175.jpg)

Part 2: Soldering and Building
* RedBoard- programmed with Arduino
* Breadboard
* Mini modular breadboard
* Breadboard power supply stick
* Pair of 65 mm rubber wheels
* Shadow chassis
* Pair of 140 RPM gearmotors
* Motor Driver (TB6612FNG)
* Two line followers

List materials used in the lab (not the testing equipment, but that used to build the lab project)
# Assembly Procedures
1. To start off, the first park of this project is the building of the wheels. For this step you need the sets of mounts for both the front and rear as well as the pair of 140 RPM gearmotors and wheels.
2. Attach the rear mounts to both of the gear motors by placing them around the piece of the motor that has a slight circular shape on one side. During this, make sure to watch for the wires which are placed in the gap provided in the mount design. There should be a snug fit between the pieces but nothing should be forces as these parts do not have much give.
3. The front mount should be placed on the flat surface of the motor with a notch that should match the hole on the mount. 
4. With the mounts in place, gently attach each motor to the chassis with the rounder part of each mount facing inwards.
5. Finally, add on the wheels to each motor by attaching the shaft to the middle portion of the wheel.
6. Moving along, the line followers will now be attached to the front of the chassis.
7. For this stage, start off by attaching the two line follower boards to the line follower mount in the designated spots signified by the pegs sticking out on one side.
8. To finish off this part, place and snap the line follower mount plate on top of the line followers to secure their position. From there, attach the 3-wire jumper cables to each line follower. It is best if you put them in the same order as each wire color signifies where they should be connect to on the breadboard and what their role is. Eventually the wires are attached to the line follower as described: left wire goes to GND, middle wire goes to VCC and the right wire goes to OUT.
9. Before moving onto attaching the top and bottom parts of the chassis, install the battery pack in the middle of the board.
![img_5327](https://user-images.githubusercontent.com/46691831/52251371-743a6680-28ca-11e9-880b-632eab4998fd.jpg)
10. From there, attach the nub caster to the bottom back portion of the bottom chassis where this part will actually sit under the board and will snap right in to its designated place.
11. Next, attach the side struts to the bottom chassis, making sure that you are putting force but not shoving the plastic through each hole, avoiding damage.
12. The top chassis attaches to the four side struts already in place to the bottom chassis. In the center of the top plate, make sure to bring all of the wires through including the ones attached to the tires and line followers. 
13. We then obtained a half bread board and attached the power supply stick along with the TB6612 h-bridge to it.
14.Our Arduino was already installed on our chassis, so we followed the given wiring chart to complete the setup of our robot. Photo is attached below but instead of using Arduino pins 7 and 8, we used Arduino pins A0 and A1.
<img width="691" alt="screen shot 2019-02-04 at 10 06 18 pm" src="https://user-images.githubusercontent.com/46691831/52251138-54ef0980-28c9-11e9-8f9d-1ae50f480d55.png">
15. Attached below are images of our final robot. 

![img_5334](https://user-images.githubusercontent.com/46691831/52251309-20c81880-28ca-11e9-9781-c42e4fedbb39.jpg)
![img_5335](https://user-images.githubusercontent.com/46691831/52251319-30476180-28ca-11e9-8a46-999d0239bca5.jpg)

# Test Equipment
Arduino

# Test Procedures
After finishing the assembly of our robot, our group then connected it to a laptop running a program on Arduino. This was the ultimate test to see if we had built and wired the robot correctly, because if our wheels didn't turn as the program was ran then there was an error.

# Test Results
The end goal was to get the wheels of our robot to spin so that our robot would move, and it successfully did.

# Discussion
Through trial and error, our group correctly assembled the robot. Although it took us a couple of tries to get it running due to incorrect wiring, we completed the task successfully.