APASS is the AAVSO Photometric All-Sky Survey.

https://www.aavso.org/apass

Schema
------

Column   | Type               | Unit    | Comment |
---------|--------------------|---------|----------
objid    | serial primary key |         | Unique object identifier 
name     | varchar            |         | Designation of the object
ra       | double precision   | degrees | Right ascension (J2000) 
raerr    | real               | degrees | Error on right ascension 
dec      | double precision   | degrees | Declination (J2000)
decerr   | real               | degrees | Error on declination
nobs     | smallint           |         | Number of observed nights
mobs     | smallint           |         | Numbers of images for this field, usually `nobs * 5`
vjmag    | real               |         | Johnson V-band magnitude
bmvjmag  | real               |         | Johnson B-V colour
bjmag    | real               |         | Johnson B-band magnitude
gmag     | real               |         | g' magnitude
rmag     | real               |         | r' magnitude
imag     | real               |         | i' magnitude
evjmag   | real               |         | Error on Johnson V-band magnitude
ebmvjmag | real               |         | Error on Johnson B-V colour
ebjmag   | real               |         | Error on Johnson B-band magnitude
egmag    | real               |         | Error on g' magnitude
ermag    | real               |         | Error on r' magnitude
eimag    | real               |         | Error on i' magnitude