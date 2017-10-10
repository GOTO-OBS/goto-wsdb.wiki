Tycho Gaia Astrometric Solution (TGAS) is the astrometric catalog 2.5 million stars using Hipparcos priors, released as part of the first Gaia data release.

https://www.cosmos.esa.int/web/gaia/dr1

Schema
------

Column                          | Type              | Unit                  | Comment          
--------------------------------|-------------------|-----------------------|-----------------------------------------------------------------------------
solution_id                     | bigint            |                       | Solution Identifier
source_id                       | bigint            |                       | A unique single numerical identifier of the source
random_index                    | bigint            |                       | Random index used to select subsets
ref_epoch                       | double precision  | julian year           | Reference epoch
ra                              | double precision  | degree                | Right ascension
ra_error                        | double precision  | degree                | Standard error of right ascension of the source in ICRS at the reference `ref_epoch`
dec                             | double precision  | degree                | Declination
dec_error                       | double precision  | degree                | Standard error of declination in ICRS at the reference epoch `ref_epoch`
parallax                        | double precision  | milliarcsecond        | Absolute barycentric stellar parallax of the source at the reference epoch `ref_epoch`
parallax_error                  | double precision  | milliarcsecond        | Standard error of the stellar parallax at the reference epoch `ref_epoch`
pmra                            | double precision  | milliarcsecond/year   | Proper motion in right ascension direction
pmra_error                      | double precision  | milliarcsecond/year   | Standard error of proper motion in right ascension direction
pmdec                           | double precision  | milliarcsecond/year   | Proper motion in declination direction
pmdec_error                     | double precision  | milliarcsecond/year   | Standard error of proper motion in declination direction
ra_dec_corr                     | real              |                       | Correlation between right ascension and proper motion in right ascension
ra_parallax_corr                | real              |                       | Correlation between right ascension and parallax
ra_pmra_corr                    | real              |                       | Correlation between right ascension and proper motion in right ascension
ra_pmdec_corr                   | real              |                       | Correlation between right ascension and proper motion in declination
dec_parallax_corr               | real              |                       | Correlation between declination and parallax
dec_pmra_corr                   | real              |                       | Correlation between declination and proper motion in right ascension
dec_pmdec_corr                  | real              |                       | Correlation between declination and proper motion in declination
parallax_pmra_corr              | real              |                       | Correlation between parallax and proper motion in right ascension
parallax_pmdec_corr             | real              |                       | Correlation between parallax and proper motion in declination
pmra_pmdec_corr                 | real              |                       | Correlation between proper motion in right ascension and proper motion in declination
astrometric_n_obs_al            | integer           |                       | Total number of observations AL (CCD transits)
astrometric_n_obs_ac            | integer           |                       | Total number of observations AC (CCD transits)
astrometric_n_good_obs_al       | integer           |                       | Number of AL observations that were not strongly downweighted in the astrometric solution
astrometric_n_good_obs_ac       | integer           |                       | Number of AC observations that were not strongly downweighted in the astrometric solution
astrometric_n_bad_obs_al        | integer           |                       | Number of AL observations that were strongly downweighted in the astrometric solution
astrometric_n_bad_obs_ac        | integer           |                       | Number of AC observations that were strongly downweighted in the astrometric solution
astrometric_delta_q             | real              |                       | Hipparcos/Gaia proper motion difference
astrometric_excess_noise        | double precision  | milliarcsecond        | Excess noise of the source
astrometric_excess_noise_sig    | double precision  |                       | Significance of excess noise
astrometric_primary_flag        | boolean           |                       | Primary (true) or secondary (false) flag 
astrometric_relegation_factor   | real              |                       | Relegation factor of the source
astrometric_weight_al           | real              | milliarcsecond^-2     | Mean astrometric weight of the source
astrometric_weight_ac           | real              | milliarcsecond^-2     | Mean astrometric weight of the source
astrometric_priors_used         | integer           |                       | Type of prior used in the astrometric solution (see data model)
matched_observations            | smallint          |                       | Amount of observations matched to this source
duplicated_source               | boolean           |                       | Source with duplicate sources
scan_direction_strength_k1      | real              |                       | Degree of concentration of scan directions across the source
scan_direction_strength_k2      | real              |                       | Degree of concentration of scan directions across the source
scan_direction_strength_k3      | real              |                       | Degree of concentration of scan directions across the source
scan_direction_strength_k4      | real              |                       | Degree of concentration of scan directions across the source
scan_direction_mean_k1          | real              | degree                | Mean position angle of scan directions across the source
scan_direction_mean_k2          | real              | degree                | Mean position angle of scan directions across the source
scan_direction_mean_k3          | real              | degree                | Mean position angle of scan directions across the source
scan_direction_mean_k4          | real              | degree                | Mean position angle of scan directions across the source
phot_g_n_obs                    | integer           |                       | Number of observations contributing to G photometry
phot_g_mean_flux                | double precision  | e-/s                  | Mean flux in the G-band
phot_g_mean_flux_error          | double precision  | e-/s                  | Error on the mean flux in the G-band
phot_g_mean_mag                 | double precision  | magnitude             | Mean magnitude in the G-band. Computer from the G-band mean flux applying the magnitude zero-point in the Vega scale.
phot_variable_flag              | text              |                       | Photometric variability flag
l                               | double precision  | degree                | Galactic longitude
b                               | double precision  | degree                | Galactic latitude
ecl_lon                         | double precision  | degree                | Ecliptic longitude
ecl_lat                         | double precisio   | degree                | Ecliptic latitude