
This is the `phototag` table from the [ninth data release](http://www.sdss3.org/dr9/) of the [Sloan Digital Sky Survey](http://www.sdss.org/).

Schema browser: https://skyserver.sdss.org/dr13/en/help/browser/browser.aspx#&&history=description+PhotoTag+V


Column              | Type      | Unit | Comment
--------------------|-----------|------|--------
objID               | bigint    |      | Unique SDSS identifier composed from [skyVersion,rerun,run,camcol,field,obj]
skyVersion          | smallint  |      | Layer of catalog (currently only one layer, 0; 0-15 available)
run                 | smallint  |      | Run number
rerun               | smallint  | | Rerun number
camcol              | smallint  | | Camera column
field               | smallint  | | Field number
obj                 | smallint  | | The object id within a field. Usually changes between reruns of the same field
mode                | smallint  | | 1: primary, 2: secondary, 3: other
nChild              | smallint  | | Number of children if this is a composite object that has been deblended. BRIGHT (in a flags sense) objects also have nchild == 1, the non-BRIGHT sibling.   
type                | smallint  | | Type classification of the object (star, galaxy, cosmic ray, etc)
probPSF             | real      | | Probability that the object is a star. Currently 0 if type == 3 (galaxy), 1 if type == 6 (star)
insideMask          | smallint  | |  Flag to indicate whether object is inside a mask and why
flags               | bigint    | | Photo object attribute flags
flags_u             | bigint    | | Object detection flags per band
flags_g             | bigint    | | Object detection flags per band
flags_r             | bigint    | | Object detection flags per band
flags_i             | bigint    | | Object detection flags per band
flags_z             | bigint    | | Object detection flags per band
psfMag_u            | real      | mag | PSF magnitude
psfMag_g            | real      | mag | PSF magnitude
psfMag_r            | real      | mag | PSF magnitude
psfMag_i            | real      | mag | PSF magnitude
psfMag_z            | real      | mag | PSF magnitude
psfMagErr_u         | real      | mag | PSF magnitude error
psfMagErr_g         | real      | mag | PSF magnitude error
psfMagErr_r         | real      | mag | PSF magnitude error
psfMagErr_i         | real      | mag | PSF magnitude error
psfMagErr_z         | real      | mag | PSF magnitude error
petroMag_u          | real      | mag | Petrosian magnitude 
petroMag_g          | real      | mag | Petrosian magnitude
petroMag_r          | real      | mag | Petrosian magnitude
petroMag_i          | real      | mag | Petrosian magnitude
petroMag_z          | real      | mag | Petrosian magnitude
petroMagErr_u       | real      | mag | Petrosian magnitude error
petroMagErr_g       | real      | mag | Petrosian magnitude error
petroMagErr_r       | real      | mag | Petrosian magnitude error
petroMagErr_i       | real      | mag | Petrosian magnitude error
petroMagErr_z       | real      | mag | Petrosian magnitude error
petroR50_r          | real      | arcsec | Radius containing 50% of Petrosian flux
petroR90_r          | real      | arcsec | Radius containing 90% of Petrosian flux
modelMag_u          | real      |
modelMag_g          | real      |
modelMag_r          | real      |
modelMag_i          | real      |
modelMag_z          | real      |
modelMagErr_u       | real      |
modelMagErr_g       | real      |
modelMagErr_r       | real      |
modelMagErr_i       | real      |
modelMagErr_z       | real      |
cModelMag_u         | real      | mag | DeV+Exp magnitude
cModelMag_g         | real      | mag | DeV+Exp magnitude
cModelMag_r         | real      | mag | DeV+Exp magnitude
cModelMag_i         | real      | mag | DeV+Exp magnitude
cModelMag_z         | real      | mag | DeV+Exp magnitude
cModelMagErr_u      | real      | mag | DeV+Exp magnitude error
cModelMagErr_g      | real      | mag | DeV+Exp magnitude error
cModelMagErr_r      | real      | mag | DeV+Exp magnitude error
cModelMagErr_i      | real      | mag | DeV+Exp magnitude error
cModelMagErr_z      | real      | mag | DeV+Exp magnitude error
mRrCc_r             | real      | | Adaptive ( + ) (pixel coordinates)
mRrCcErr_r          | real      | | Error in adaptive ( + ) (pixel coordinates)
mRrCcPsf_r          | real      | | Adaptive ( + ) for PSF (pixel coordinates)
fracDeV_u           | real      | | Weight of deV component in deV+Exp model
fracDeV_g           | real      | | Weight of deV component in deV+Exp model
fracDeV_r           | real      | | Weight of deV component in deV+Exp model
fracDeV_i           | real      | | Weight of deV component in deV+Exp model
fracDeV_z           | real      | | Weight of deV component in deV+Exp model
psffwhm_u           | real      | arcsec | FWHM in u-band
psffwhm_g           | real      | arcsec | FWHM in g-band
psffwhm_r           | real      | arcsec | FWHM in r-band
psffwhm_i           | real      | arcsec | FWHM in i-band
psffwhm_z           | real      | arcsec | FWHM in z-band
resolveStatus       | int       | | Resolve status of object
thingId             | int       | | Unique identifier from global resolve
balkanId            | int       | | What balkan object is in from window
nObserve            | int       | | Number of observations of this object
nDetect             | int       | | Number of detections of this object
calibStatus_u       | int       | | Calibration status in u-band
calibStatus_g       | int       | | Calibration status in g-band
calibStatus_r       | int       | | Calibration status in r-band
calibStatus_i       | int       | | Calibration status in i-band
calibStatus_z       | int       | | Calibration status in z-band
ra                  | float     | deg | J2000 Right ascension (r-band)
dec                 | float     | deg | J2000 declination (r-band)
cx                  | float     | | unit vector for ra+dec
cy                  | float     | | unit vector for ra+dec
cz                  | float     | | unit vector for ra+dec
extinction_u        | real      | mag | Extinction in u-band
extinction_g        | real      | mag | Extinction in g-band 
extinction_r        | real      | mag | Extinction in r-band
extinction_i        | real      | mag | Extinction in i-band
extinction_z        | real      | mag | Extinction in z-band
htmID               | bigint    | | 20-deep hierarchical trangular mesh ID of this object
fieldID             | bigint    | | Link to the field this object is in
specObjID           | bigint    | | Pointer to the spectrum of object, if exists, else 0
size                | float     |