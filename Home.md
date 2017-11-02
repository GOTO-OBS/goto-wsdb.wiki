This is the wiki for the Gravitational-Wave Optical Transient Observer (GOTO) World Sky Database (WSDB). This wiki contains the available catalogues and their schema, as well as example Python code to interface with the database.

Connection information
-----------------------
- **Database**: wsdb
- **Username**: goto
- **Hostname**: goto-observatory.org

The password is the same one used for the goto-observatory.org wiki. Contact Andy Casey (via Slack or andrew.casey@monash.edu) for details.

Available catalogues
--------------------
- APASS DR9 ([`apass_dr9` schema](https://github.com/GOTO-OBS/goto-wsdb/wiki/Catalog:-APASS-DR9))
- Gaia DR1 Source ([`gaiadr1_gaia_source` schema](https://github.com/GOTO-OBS/goto-wsdb/wiki/Catalog:-Gaia-DR1-Source))
- Gaia DR1 TGAS ([`gaiadr1_gaia_tgas` schema](https://github.com/GOTO-OBS/goto-wsdb/wiki/Catalog:-Gaia-DR1-TGAS))
- PanStarrs DR1 ([`panstarrs_dr1_stackobjectthin` schema](https://github.com/GOTO-OBS/goto-wsdb/wiki/Catalog:-PanSTARRS-DR1))
- SDSS DR9 ([`sdssdr9_phototag` schema](https://github.com/GOTO-OBS/goto-wsdb/wiki/CATALOG:-SDSS-DR9-phototag))
- 2MASS ([`twomass_psc` schema](https://github.com/GOTO-OBS/goto-wsdb/wiki/Catalog:-2MASS))

Example code
------------

````python
from wsdb import WSDB
from astropy.table import Table

local_catalogue = Table.read("some-local-catalogue.csv")

client = WSDB(database="wsdb", host="goto-observatory.org",
              user="goto", password="ask_andy_on_slack")

print(client.catalogues)
>>> ('apassdr9_main', 'twomass_psc', 'gaiadr1_tgas_source',
     'gaiadr1_gaia_source', 'sdssdr9_phototag', 'goto_sources')

# Nearest-neighbour match with some local catalogue
targets_nearest_neighbour = client.nearest_neighbour_query(
    "apassdr9_main", local_catalogue["ra"], local_catalogue["dec"])

# Polygon search
targets_in_a_box = client.polygon_query("apassdr9_main",
    (127.3239975, 127.3239975,  134.117885,  134.117885),
    (11.5666857, 23.5, 23.5, 11.5666857))

# Cone search
targets_in_a_cone = wsdb.radial_query("apassdr9_main",
    45.212, -34.113, radius=0.1)
````