Welcome to the keadatabase-back wiki!

# Representative birds
The following is a list of 'test case' birds that should be tested against for various reasons:

* Aeneas: new style, non-standard
* Agnes: old style
* Anika: new style, standard
* How: old style, replaced with new style
* George Moon: new style; no record of bands in 'bands' table
* Christmas: bands 'decommissioned'
* Celmisia: Weirdly formatted band combo ('upside down')
* Mountain Dasiy, Luciano: Diamond symbol (◊)
* Pyramid: Divides symbol (÷)
* Sigma: Sigma symbol (Σ)
* Alex: Theta symbol (θ)
* Alf & Pollock: Same new band combo, same area (White A on Blue Waimakariri) – Alf has '... duplicate'
* Laurie & Wooldoor: Same old band combo, same area (Yellow/Red - x/Metal Waimakariri) – Lauria has '... 2'

# Bands
Band information is imported from the 'Transmitter actions' table.
The algorithm is designed to keep the most recent deployed/transferred band, irrespective if it was removed (e.g. for the purposes of historical sightings). 
E.g. Christmas (Yellow  W on Blue Kahurangi) was found dead and the band removed, but it is still listed as having that band.

Duplicates resolution – just remove the added text.

Eddie has only one record, referring to a a decommissioned band combo. The word 'decommissioned' will just be ignored.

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

## Birds with bands marked as 'off kea'
* Aguti: White U on Orange (replaced metal bands)
* Bridget: Dead, no bands recorded
* Ceejay: Dead, had bands replaced at one point
* Franny: Unknown colour bands
* Papa Gianol: Bands replaced
* Pillsbury: Bands replaced
* Wingnut: Dead, bands replaced
* Wooldoor: old metal bands replaced with new metal bands
* Xandir: replaced bands
* Yang: dead, no bands recorded

## Birds with bands marked as 'decommissioned'
* Christmas: dead, presumably removed
* Eddie: dead, presumably removed
* Yoda: alive, no bands recorded? weird.

# Corrections for Josh/Corey
Vince – Black Q White Waimakariri – missing 'on'
