# Thrusters

There are 3 kinds of thrusters - glowstone, plasma, and ion. Glowstone thrusters are pretty bad in general but use less power and less space, so they're the best for super small cheap ships. Plasma thrusters have very fast acceleration and almost as fast speed, the best for most ships in general. Ion thrusters are the best for colossal ships, as they have a high power demand and very low acceleration.

## Thruster Types
Glowstone thrusters are built literally with just a glowstone block. (Acceleration 1.0, speed 1.75)
Plasma thrusters are built with a redstone block and a redstone lamp behind it. (Acceleration 1.5, speed 2.0)
Sponge thrusters are built with a sponge block and a sea lantern behind it. (Acceleration 0.5, speed 2.75)

## Tips:
You cannot have any blocks behind thrusters or they don't work. Having walls of thrusters uses too much of your ship's power.

## Under the hood
The actual equation for thruster acceleration is 0.5 + log(2 + totalAcceleration)

The actual equation for thruster speed is 70 / (log(mass) / log(sqrt(totalSpeed) + 2))

The speed is limited by the starship's available thruster power divided by the power output times 2.5 (i.e. power / (totalSpeed * 2.5))
