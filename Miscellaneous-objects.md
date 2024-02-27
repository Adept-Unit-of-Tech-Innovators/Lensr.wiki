# Light Eater
A circular shape that 'consumes' all the rays that come to contact with it. You can also place it on other objects, it works flawlessly.

# Gaussian Rolloff Filter
A filter that filters the incoming rays using gaussian distribution. You can control the filter's behavior by changing the Passband, which corresponds to the Ray's Wavelength, Full Width at Half Maximum (FWHM) and Peak Transmission which sets the maximum transmission at peak.

# Brickwall filter
This type of filter filters the incoming rays based on yes-no decision. The rolloff is instant, in contrast to the gaussian curve shape in the other filter. You can set the allowed Passband spectrum using the Start Passband and End Passband parameters. The Peak Transmission determines the brightness of the rays that come off the filter.

# Light Sensor
The sensor displays the wavelength distribution on the rays that come in contact with it. It does not disturb the Ray's path and can be placed anywhere on the canvas. 