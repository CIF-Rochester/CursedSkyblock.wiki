# Sneak Sim
To make the beginning of the game quicker, you can now rapidly sneak around saplings and glow berries to fertilize them. The more successful sneaks you get, the less likely you are to successfully grow a plant. The formula behind this logic is as follows:

Chance to spawn particles = 1/(n successful)
Chance to grow = Chance to spawn particles/2

# Chance Regeneration
Every 2 minutes, the amount of successful sneaks you currently have will decrease by 1. In addition, this number will always reset on server restart. 