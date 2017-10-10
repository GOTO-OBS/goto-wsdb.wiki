
The [Two Micron All Sky Survey](http://irsa.ipac.caltech.edu/Missions/2mass.html) (2MASS) mission.

Data model description: http://irsa.ipac.caltech.edu/2MASS/download/allsky/format_psc.html

Schema
------

Column          | Type              | Unit      | Comment  
----------------|-------------------|-----------|---------
ra              | double precision  | deg       | Right adscension (J2000) with respect to the ICRS
dec             | double precision  | deg       | Declination (J2000) with respect to the ICRS
err_maj         | real              | arcsec    | Semi-major axis length of the one sigma position uncertainty ellipse
err_min         | real              | arcsec    | Semin-minor axis length of the one sigma position uncertainty ellipse
err_ang         | smallint          | deg       | Position angle on the sky of the semi-major axis of the position uncertainty ellipse
designation     | character(17)     |           | Position-based source name
j_m             | real              | mag       | Default J-band magnitude, or if the source is not detected in the J-band, the 95% confidence upper limit derived from a 4" radius  aperture
j_cmsig         | real              | mag       | Corrected photometric uncertainty for the default J-band magnitude
j_msigcom       | real              | mag       | Combined, or total photometric uncertainty for the default J-band mangnitude
j_snr           | real              | mag       | J-band "scan" signal-to-noise ratio
h_m             | real              | mag       | Default H-band magnitude, or if the source is not detected in the H-band, the 95% confidence upper limit derived from a 4" radius aperture
h_cmsig         | real              | mag       | Corrected photometric uncertainty for the default H-band magnitude
h_msigcom       | real              | mag       | Combined, or total photometric uncertainty for the default H-band magnitude
h_snr           | real              | mag       | H-band "scan" signal-to-noise ratio
k_m             | real              | mag       | Default K_s-band magnitude, or if the source is not detected in the K_s band, the 95% confidence upper limit derived from a 4" radius aperture 
k_cmsig         | real              | mag       | Corrected photometric uncertainty for the default K_s-band magnitude
k_msigcom       | real              | mag       | Combined, or total photometric uncertainty for the default K_s-band magnitude
k_snr           | real              | mag       | K_s-band "scam" signal-to-noise ratio
ph_qual         | character(3)      |           | Photometric quality flag (see data model)
rd_flg          | character(3)      |           | Read flag
bl_flg          | character(3)      |           | Blend flag
cc_flg          | character(3)      |           | Contamination and confusion flag
ndet            | character(6)      |           | Frame detection statistics
prox            | real              | arcsec    | Distance between this source and its nearest neighbour in the PSC
pxpa            | smallint          | deg       | The position angle on the sky of the vector from the source to the nearest neighbour in the PSC
pxcntr          | integer           |           | The `pts_key` value of the nearest source in the PSC
gal_contam      | smallint          |           | Extended source "contamination" flag
mp_flg          | smallint          |           | Minor planet flag
pts_key         | integer           |           | Unique identification number for the PSC source
hemis           | character(1)      |           | Hemisphere code for the 2MASS observatory from which this source was observed
date            | date              |           | The observation reference date for this source expressed in ISO standard format
scan            | smallint          |           | The nightly scan number in which the source was detected
glon            | real              | deg       | Galactic longitude 
glat            | real              | deg       | Galactic latitude
x_scan          | real              | arcsec    | Mean cross-scan focal plane position of the source in the Universal scan coordinate system
jdate           | double precision  | day       | The Julian Date of the source measurement 
j_psfchi        | real              |           | Reduced chi-squared goodness-of-fit for the J-band profile-fit photometry
h_psfchi        | real              |           | Reduced chi-squared goodness-of-fit for the H-band profile-fit photometry
k_psfchi        | real              |           | Reduced chi-squared goodness-of-fit for the K_s-band profile-fit photometry
j_m_stdap       | real              | mag       | J-band "standard" aperture magnitude
j_msig_stdap    | real              | mag       | Uncertainty in the J-band standard aperture magnitude
h_m_stdap       | real              | mag       | H-band "standard" aperture magnitude
h_msig_stdap    | real              | mag       | Uncertainty in the H-band standard aperture magnitude
k_m_stdap       | real              | mag       | K_s-band "standard" aperture magnitude
k_msig_stdap    | real              | mag       | Uncertainty in the K_s-band standard magnitude
dist_edge_ns    | integer           | arcsec    | Distance from the source to the nearest North or South scan edge
dist_edge_ew    | integer           | arcsec    | Distance from the source to the nearest East or West scan edge
dist_edge_flg   | character(2)      |           | Two character flag that specifies to which scan edge a source lies closest
dup_src         | smallint          |           | Duplicate source flag
use_src         | smallint          |           | Use source flag
a               | character(1)      |           | Catalog identifier of an optical source from either the Tycho 2 or USNO-A2.0 catalog that falls within ~5" of the 2MASS soruce position
dist_opt        | real              | arcsec    | Distance separating 2MASS source position and associated optical source within 5"
phi_opt         | smallint          | deg       | Position angle on the sky of the vector from the associated optical source to the 2MASS source position
b_m_opt         | real              | mag       | Blue magnitude of associated optical source
vr_m_opt        | real              | mag       | Visual or red magnitude of the associated optical source
nopt_mchs       | smallint          |           | The number of USNO-A2.0 or Tycho 2 optical sources within a 5" radius of the 2MASS position
ext_key         | integer           |           | Unique identification number of the record in the XSC that corresponds to this point source
scan_key        | integer           |           | Unique identification number of the record in the Scan Information Table that corresponds to the survey scan in which this source was detected
coadd_key       | integer           |           | Unique identification number of the record in the Atlas Image Data Table that corresponds to the Image in which the position of this source falls
coadd           | smallin           |           | Sequence number of the Atlas Image in which the position of this source falls