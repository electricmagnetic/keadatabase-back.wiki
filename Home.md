Welcome to the keadatabase-back wiki!

# Representative birds
The following is a list of 'test case' birds that should be tested against for various reasons:

* Aeneas: new style, non-standard
* Agnes: old style
* Anika: new style, standard
* How: old style, replaced with new style
* George Moon: new style; no record of bands in 'bands' table
* Christmas: bands 'decommissioned'

"Virginia", "V-1239 Left Leg", "Kahurangi", "14/02/2014 00:00:00"            <- left leg?
"Mountain Dasiy", "Black ◊ on Yellow", "Waimakariri", "13/01/2017 00:00:00"  <- spelt wrong?


# Bands
Band information is imported from the 'Transmitter actions' table.

To filter it from the 'noise' of other non-band related actions, it is filtered by 'Action':
* **deployed** key 'action'
* **decommissioned** when band combo has been removed. Examples: queen pow pow and christmas
* **off kea** when band combo has been removed (and usually replaced). Examples: how (replaced bands)
* **transferred** similar to above. Applies to birds Mosca, Titine, Kath, Yoda
* *<blank>* ignore
* **power tested** ignore
* **sent for repot** ignore
* **tune** ignore
* **end of search effort** ignore
* **activated** ignore
* **finetune** ignore
* **mortality activated** ignore
* **created** ignore
* **power test** ignore
* **ordered** ignore
* **deactivated** ignore
* **19/08/2015** ignore

NB: Some birds don't actually have bands! Example: Ana, Andrea, Patricia.
Some of them appear to have a single metal band, and/or have carried transmitters in the past.
