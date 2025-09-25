# TurtleBot3-colour-follower-bot-with-bHaptics-TactSuit-integration
Turtlebot that follows a designated colour and detects its surroundings. Operates in conjunction with bHaptics TactSuit to relay haptic feedback on nearby obstacles. Purpose: Proof of Concept that helps visually impaired people navigate indoor spaces. 

Required Resources:
bHaptics Player, bHaptics Python SDK, Linux computer with ROS1 package installed

How to run the scripts:
1. Install the bHaptics TactSuit Python SDK at https://github.com/bhaptics/tact-python
2. Move the haptic.py file into your local Python SDK repository
3. Place the code follow.py and tcpsender.py in a Linux laptop with ROS installed
4. Install bHaptics player and connect it to the TactSuit
5. Run tcpsender.py first, then follow.py on the Linux laptop
6. Run haptic.py on the Windows laptop with bHaptics player connected to the TactSuit
