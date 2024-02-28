Light sources are the most important object type. As the name implies, these objects emit light rays. Every light source has two user-controlled parameter: wavelength and brightness. The former changes the color of the light emitted by the light source as well as the way the ray interacts with some objects. Additionally, you can set a light source to emit white light instead of a single wavelength. In Lensr, white light is an equal spread of every wavelength in the visible spectrum (380nm - 780nm). The default wavelength value is 580nm. Brightness, as the name implies, controls the brightness of the emitted rays. It ranges from 0-1.0 where 1 means maximum brightness.

# Beam Source
The simplest, single ray source. You can set its start position and direction.

![beam_source](https://github.com/Adept-Unit-of-Tech-Innovators/Lensr/assets/78926337/5d84543f-5eb0-4be9-9ebd-1ecd14c4c2cc)

# Panel Source
The Beam Source extends the functionality of the Ray Source by emitting multiple light rays simultaneously in a perpendicular fashion. This feature allows users to simulate broader beams of light. You can adjust the density of rays emitted by the Beam Source, which allows you to choose between accuracy and performance.

![panel_source](https://github.com/Adept-Unit-of-Tech-Innovators/Lensr/assets/78926337/40e2a648-2d58-4baa-bfe5-08fc5fad94ec)

# Full Point Source
The Point Source represents a light source that emits rays uniformly in all directions from a single point in space. Unlike the Ray and Beam Sources, which emit directional light, the Point Source simulates omnidirectional light emission. Similarly to Beam Source, you can adjust the ray density.

![full_point_source](https://github.com/Adept-Unit-of-Tech-Innovators/Lensr/assets/78926337/bfa4d5d5-2cda-4baa-a8ef-9be94bb93567)

# Partial Point Source
Just like Full Point Source expect it emits rays in a specified direction. You can adjust it's ray density, FOV and rotation.

![partial_point_source](https://github.com/Adept-Unit-of-Tech-Innovators/Lensr/assets/78926337/49af6ff0-e6f7-4f84-8a5b-bbb06a9b5e26)

