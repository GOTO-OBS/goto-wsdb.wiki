
The [PanSTARRS](https://panstarrs.stsci.edu/) first data release.

This contains the `StackObjectThin` table, where the data model is described at:
https://confluence.stsci.edu/display/PANSTARRS/PS1+StackObjectThin+table+fields

Schema
------

Column            | Type             | Unit          | Comment
------------------|------------------|---------------|----------------------
objid             | bigint           |               | Unique object identifier.
uniquepspsstid    | bigint           |               | Unique internal PSPS stack identifier.
ippobjid          | bigint           |               | IPP internal object identifier.
surveyid          | smallint         |               | Survey identifier. Details in the Survey table.
tessid            | smallint         |               | Tessellation identifier. Details in the TessellationType table.
projectionid      | smallint         |               | Projection cell identifier.
skycellid         | smallint         |               | Skycell region identifier.
randomstackobjid  | double precision |               | Random value drawn from the interval between zero and one.
primarydetection  | smallint         |               | Identifies if this row is the primary stack detection.
bestdetection     | smallint         |               | Identifies if this row is the best detection.
dvoregionid       | integer          |               | Internal DVO region identifier.
processingversion | smallint         |               | Data release version.
gippdetectid      | bigint           |               | IPP internal detection identifier.
gstackdetectid    | bigint           |               | Unique stack detection identifier.
gstackimageid     | bigint           |               | Unique stack identifier for g filter detection.
gra               | double precision | deg           | Right ascension from g filter stack detection.
gdec              | double precision | deg           | Declination from g filter stack detection.
graerr            | real             | arcsec        | Right ascension error from g filter stack detection.
gdecerr           | real             | arcsec        | Declination error from g filter stack detection.
gepoch            | double precision | days          | Modified Julian Date of the mean epoch of images contributing to the the g-band stack (equinox J2000).
gpsfmag           | real             | AB magnitudes | PSF magnitude from g filter stack detection.
gpsfmagerr        | real             | AB magnitudes | Error in PSF magnitude from g filter stack detection.
gapmag            | real             | AB magnitudes | Aperture magnitude from g filter stack detection.
gapmagerr         | real             | AB magnitudes | Error in aperture magnitude from g filter stack detection.
gkronmag          | real             | AB magnitudes | Kron (1980) magnitude from g filter stack detection.
gkronmagerr       | real             | AB magnitudes | Error in Kron (1980) magnitude from g filter stack detection.
ginfoflag         | bigint           |               | Information flag bitmask indicating details of the g filter stack photometry. Values listed in DetectionFlags.
ginfoflag2        | integer          |               | Information flag bitmask indicating details of the g filter stack photometry. Values listed in DetectionFlags2.
ginfoflag3        | integer          |               | Information flag bitmask indicating details of the g filter stack photometry. Values listed in DetectionFlags3.
gnframes          | integer          |               | Number of input frames/exposures contributing to the g filter stack detection.
rippdetectid      | bigint           |               | IPP internal detection identifier.
rstackdetectid    | bigint           |               | Unique stack detection identifier.
rstackimageid     | bigint           |               | Unique stack identifier for r filter detection.
rra               | double precision | deg           | Right ascension from r filter stack detection.
rdec              | double precision | deg           | Declination from r filter stack detection.
rraerr            | real             | arcsec        | Right ascension error from r filter stack detection.
rdecerr           | real             | arcsec        | Declination error from r filter stack detection.
repoch            | double precision | days          | Modified Julian Date of the mean epoch of images contributing to the the r-band stack (equinox J2000).
rpsfmag           | real             | AB magnitudes | PSF magnitude from r filter stack detection.
rpsfmagerr        | real             | AB magnitudes | Error in PSF magnitude from r filter stack detection.
rapmag            | real             | AB magnitudes | Aperture magnitude from r filter stack detection.
rapmagerr         | real             | AB magnitudes | Error in aperture magnitude from r filter stack detection.
rkronmag          | real             | AB magnitudes | Kron (1980) magnitude from r filter stack detection.
rkronmagerr       | real             | AB magnitudes | Error in Kron (1980) magnitude from r filter stack detection.
rinfoflag         | bigint           |               | Information flag bitmask indicating details of the r filter stack photometry. Values listed in DetectionFlags.
rinfoflag2        | integer          |               | Information flag bitmask indicating details of the r filter stack photometry. Values listed in DetectionFlags2.
rinfoflag3        | integer          |               | Information flag bitmask indicating details of the r filter stack photometry. Values listed in DetectionFlags3.
rnframes          | integer          |               | Number of input frames/exposures contributing to the r filter stack detection.
iippdetectid      | bigint           |               | IPP internal detection identifier.
istackdetectid    | bigint           |               | Unique stack detection identifier.
istackimageid     | bigint           |               | Unique stack identifier for i filter detection.
ira               | double precision | deg           | Right ascension from i filter stack detection.
idec              | double precision | deg           | Declination from i filter stack detection.
iraerr            | real             | arcsec        | Right ascension error from i filter stack detection.
idecerr           | real             | arcsec        | Declination error from i filter stack detection.
iepoch            | double precision | days          | Modified Julian Date of the mean epoch of images contributing to the the i-band stack (equinox J2000).
ipsfmag           | real             | AB magnitudes | PSF magnitude from i filter stack detection.
ipsfmagerr        | real             | AB magnitudes | Error in PSF magnitude from i filter stack detection.
iapmag            | real             | AB magnitudes | Aperture magnitude from i filter stack detection.
iapmagerr         | real             | AB magnitudes | Error in aperture magnitude from i filter stack detection.
ikronmag          | real             | AB magnitudes | Kron (1980) magnitude from i filter stack detection.
ikronmagerr       | real             | AB magnitudes | Error in Kron (1980) magnitude from i filter stack detection.
iinfoflag         | bigint           |               | Information flag bitmask indicating details of the i filter stack photometry. Values listed in DetectionFlags.
iinfoflag2        | integer          |               | Information flag bitmask indicating details of the i filter stack photometry. Values listed in DetectionFlags2.
iinfoflag3        | integer          |               | Information flag bitmask indicating details of the i filter stack photometry. Values listed in DetectionFlags3.
inframes          | integer          |               | Number of input frames/exposures contributing to the i filter stack detection.
zippdetectid      | bigint           |               | IPP internal detection identifier.
zstackdetectid    | bigint           |               | Unique stack detection identifier.
zstackimageid     | bigint           |               | Unique stack identifier for z filter detection.
zra               | double precision | deg           | Right ascension from z filter stack detection.
zdec              | double precision | deg           | Declination from z filter stack detection.
zraerr            | real             | arcsec        | Right ascension error from z filter stack detection.
zdecerr           | real             | arcsec        | Declination error from z filter stack detection.
zepoch            | double precision | days          | Modified Julian Date of the mean epoch of images contributing to the the z-band stack (equinox J2000).
zpsfmag           | real             | AB magnitudes | PSF magnitude from z filter stack detection.
zpsfmagerr        | real             | AB magnitudes | Error in PSF magnitude from z filter stack detection.
zapmag            | real             | AB magnitudes | Aperture magnitude from z filter stack detection.
zapmagerr         | real             | AB magnitudes | Error in aperture magnitude from z filter stack detection.
zkronmag          | real             | AB magnitudes | Kron (1980) magnitude from z filter stack detection.
zkronmagerr       | real             | AB magnitudes | Error in Kron (1980) magnitude from z filter stack detection.
zinfoflag         | bigint           |               | Information flag bitmask indicating details of the z filter stack photometry. Values listed in DetectionFlags.
zinfoflag2        | integer          |               | Information flag bitmask indicating details of the z filter stack photometry. Values listed in DetectionFlags2.
zinfoflag3        | integer          |               | Information flag bitmask indicating details of the z filter stack photometry. Values listed in DetectionFlags3.
ystackdetectid    | bigint           |               | Unique stack detection identifier.
ystackimageid     | bigint           |               | Unique stack identifier for y filter detection.
yra               | double precision | deg           | Right ascension from y filter stack detection.
ydec              | double precision | deg           | Declination from y filter stack detection.
yraerr            | real             | arcsec        | Right ascension error from y filter stack detection.
ydecerr           | real             | arcsec        | Declination error from y filter stack detection.
yepoch            | double precision | days          | Modified Julian Date of the mean epoch of images contributing to the the y-band stack (equinox J2000).
ypsfmag           | real             | AB magnitudes | PSF magnitude from y filter stack detection.
ypsfmagerr        | real             | AB magnitudes | Error in PSF magnitude from y filter stack detection.
yapmag            | real             | AB magnitudes | Aperture magnitude from y filter stack detection.
yapmagerr         | real             | AB magnitudes | Error in aperture magnitude from y filter stack detection.
ykronmag          | real             | AB magnitudes | Kron (1980) magnitude from y filter stack detection.
ykronmagerr       | real             | AB magnitudes | Error in Kron (1980) magnitude from y filter stack detection.
yinfoflag         | bigint           |               | Information flag bitmask indicating details of the y filter stack photometry. Values listed in DetectionFlags.
yinfoflag2        | integer          |               | Information flag bitmask indicating details of the y filter stack photometry. Values listed in DetectionFlags2.
yinfoflag3        | integer          |               | Information flag bitmask indicating details of the y filter stack photometry. Values listed in DetectionFlags3.
ynframes          | integer          |               | Number of input frames/exposures contributing to the y filter stack detection.
ra                | double precision | deg           | Right ascension (J2000)
dec               | double precision | deg           | Declination (J2000)

