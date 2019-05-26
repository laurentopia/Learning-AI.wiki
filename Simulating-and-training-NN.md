The Quadcopter forest project: augmenting inav with a vision based obstacle avoidance. Since I'm surrounded by forests, it'll be trained in forests. The idea is to have a solid RTH that'll keep going home while avoiding obstacles.

# Using cameras

Attempt #1 using an image classifier to fine what is left, front and right of the ideal path, ideal path is defined as having the least obstacles. The idea is borrowed from University of Zurich making a drone that follows mountain trails.

![multi cam j-rig](https://user-images.githubusercontent.com/26075468/58378566-d4711900-7f4a-11e9-8a02-95101d4d2999.jpg)

It's suitable for path following but from early test it's not very good at differentiating obstacles from gaps. I think it's because the left and right cameras offer images that are too similar to front cameras unless the are pointing directly at an obstacle. So I'll try with a single camera walking between trees in the wides gaps clearly avoiding trees and then a second pass looking at trees and bushes from many angles. Maybe the classifier will things to avoid and then I'll have two movements: move forward and move to the right, gambling that in a forest there is always a gap wherever you look and if trees have fallen to make a wall then keep going right until it's clear, and start nudging left back to the target direction.

# Using unity

I started looking at Unity-ML, For a newcomer to AI, it's pretty awesome to see the paddles learn to balance a ball. Then I noticed that microsoft has a drone sim autopilot project here https://github.com/Microsoft/AirSim/blob/master/Unity/README.md

If I can't figure out how to train a Maix Py NN with this, I'll fall back to taking videos inside the CG forest of Fontainebleau made by the Paris team and training the mobilenet classifier above.