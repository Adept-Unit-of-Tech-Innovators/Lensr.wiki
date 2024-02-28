Mirrors in Lensr™ are objects that reflect light. The reflections are always perfectly specular. They have a single controllable parameter: reflectivity. It defines the percentage of light reflected (more precisely it reduces the brightness of the reflected ray). They reflect all rays at the same angle, no matter the wavelength.
# Line Mirror
The simplest mirror of them all. It's defined by a starting point and an ending point.

It can be used to redirect incoming rays without disturbing their relative angles. (Please confirm that what I wrote here makes sense)

![line_mirror](https://github.com/Adept-Unit-of-Tech-Innovators/Lensr/assets/78926337/5370d073-8f9a-49e1-a012-0c279c297cdf)

# Arc Mirror
This mirror is a circular arc. It's defined by a starting point, an ending point, and a third point which defines curvature. The arc always intersects the third point.

Given a low enough curvature, this mirror can be used to focus a beam of light hitting its concave side. This property, along with a single Line Mirror can be used to approximate a Newtonian reflector.

![arc_mirror](https://github.com/Adept-Unit-of-Tech-Innovators/Lensr/assets/78926337/c5c737b0-7260-47da-9412-0c2c0c44a7bd)

# Ellipse Mirror
This mirror is an ellipse, defined by 4 corners. It can reflect the rays from both inside and outside. If you placed a light source inside this mirror, it'd have an infinite amount of reflections. To prevent an infinite loop, Lensr limits the number of interactions for each ray to 5000.

A single ray can be placed inside this mirror for an interesting visual effect, as shown by the yellow ray in the following image.

![ellipse_mirror](https://github.com/Adept-Unit-of-Tech-Innovators/Lensr/assets/78926337/77018852-f611-47f7-97a5-207a2f331c40)

# Funny Mirror
This is your custom drawing turned into a mirror! It uses a series of lines to closely approximate how the shape you drew would reflect light.

It tends to slow the simulation by quite a lot.

![funny_mirror](https://github.com/Adept-Unit-of-Tech-Innovators/Lensr/assets/78926337/d8c33532-c27c-44d6-b4fd-6fcea3a3fcf2)