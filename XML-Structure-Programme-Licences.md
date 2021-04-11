## XML: Programmes
This is the current structure for programmes.

All __IDs__ (in fact they are GUIDs) must be __unique__, so a good start is to use the structure: `authorname-entrytype-simpletitle` as this makes it also easier for humans to read the referenced things (episodes, actors, ...). Also it should be unique enough (if not - add a random number somewhere in the id/GUID).



## Examples 
### Most basic one (without cast):
```XML
<?xml version="1.0" encoding="utf-8"?>
<tvgdb>
	<version value="3" comment="YOUR COMMENT" />

	<allprogrammes>
		<!-- this is the actual entry for the programme -->
		<programme id="myname-programme-testprogramme" product="1" fictional="1" creator="1234" created_by="myname">
			<title>
				<en>Testprogramme</en>
			</title>
			<description>
				<en>the description of the programme</en>
			</description>
			<data country="D" year="1985" distribution="2" maingenre="1" subgenre="2" blocks="2" />
			<ratings critics="65" speed="40" outcome="65" />
		</programme>
	</allprogrammes>
</tvgdb>
```
Most parts should be self-explanatory (`year` for the year of release, `critics` for critic ratings etc.) but some of them are not. Explanations of these, follow at the end of the text


### Referencing an existing programme
This allows the creation of another licence, with some licence-specific adjustments.

The following example references the same programme data (they share topicality then!) but adding a broadcast limit. Also it defines that the licence is given back to the vendor after reaching the limit (without getting back some money)
```XML
		<programme id="myname-programme-testprogramme-limitcopy" programmedata_id="data-myname-programme-testprogramme" product="1" fictional="1" creator="1234" created_by="myname">
			<!--- licence_flags="4" means: remove from collection when reaching limit -->
			<data licence_flags="4" licence_broadcast_limit="8" />
		</programme>
```


## Structure

### Common data (within `<programme>`-tag)

#### Meta-Data: creator / created_by / comment
The `creator` holds the ID of the user in our forums (if registered) while `created_by` contains your desired author name. `comment` is there to add a comment you want to keep when getting imported into other DBs (merged).

#### product
It describes what kind of product the programme is.

The values are defined in "game.gameconstants.bmx" as the following:
```
Type TVTProgrammeProductType {_exposeToLua}
	Const UNDEFINED:int = 0         '0
	Const MOVIE:int = 1             '1	'movies (fictional)
	Const SERIES:int = 2            '2  'series with a "story" (fictional)
	Const SHOW:int = 3              '3
	Const FEATURE:int = 4           '4  'reportages
	Const INFOMERCIAL:int = 5       '5
	Const EVENT:int = 6             '6
	Const MISC:int = 7              '7
```

#### fictional
Use `1` if you invented the programme and `0` if it is based on a programme existing in already (a "real movie").

#### programmedata_id
If you want to reference a programme again (more exact: a programmedata, so the real programme, not the licence for it), put the GUID of this programme there. Normally the GUID is "data-PROGRAMMEGUID" (prepending a "data-" right before the programme id) but currently TVTower is kind enough to prepend that for you if you miss that.

#### licence_type
In difference to `product` this defines, what the licence is about.

The values are defined in "game.gameconstants.bmx" as the following:
```
Type TVTProgrammeLicenceType {_exposeToLua}
	Const UNKNOWN:int    = 0
	Const SINGLE:int     = 1 'eg. movies, one-time-events...
	Const EPISODE:int    = 2 'episodes of a series
	Const SERIES:int     = 3 'header of series
	Const COLLECTION:int = 4 'header of collections
	Const FRANCHISE:int  = 5 'header of franchises ("SAW", "Indiana Jones", ...)
```
Most often you only need `1` for movies, `2` for episodes and `3` for the header entry of a series.


### Programme data (within `<data>`-tag)
#### country
The international abbreviation of the country in which the programme was created ("USA", "SWE", ...)

#### distribution
Defines whether a programme run in cinema, premiered on TV ...

The values are defined in "game.gameconstants.bmx" as the following:
```
Type TVTProgrammeDistributionChannel {_exposeToLua}
	Const UNKNOWN:int    = 0
	Const CINEMA:int     = 1
	Const TV:int         = 2 'produced for TV
	Const VIDEO:int      = 3 'direct to video/dvd/br... (often B-Movies)
	Const count:int      = 3
```

#### blocks
How long your programme is (in "hours")

#### maingenre / subgenre
Defines what genre a programme is - and what subgenres it uses (important for targetgroups).

The values are defined in "game.gameconstants.bmx" as the following:
```
Type TVTProgrammeGenre {_exposeToLua}
	Const Undefined:int = 0
 
	'Movie-Genre 1+
	Const Adventure:int = 1
	Const Action:int = 2
	Const Animation:int = 3
	Const Crime:int = 4
	Const Comedy:int = 5
	Const Documentary:int = 6
	Const Drama:int = 7
	Const Erotic:int = 8
	Const Family:int = 9
	Const Fantasy:int = 10
	Const History:int = 11
	Const Horror:int = 12
	Const Monumental:int = 13
	Const Mystery:int = 14
	Const Romance:int = 15
	Const SciFi:int = 16
	Const Thriller:int = 17
	Const Western:int = 18

	'Show-Genre 100+
	Const Show:int = 100			'Shows in general
	Const Show_Politics:int = 101	'Polit-Talks
	Const Show_Music:int = 102		'Music shows ("Best of the 50s")

	'Event-Genre 200+
	Const Event:int	= 200			'generic events
	Const Event_Politics:int = 201	'Votings, Speeches, Debates
	Const Event_Music:int = 202		'AC/DC-conzert
	Const Event_Sport:int = 203		'Soccer-WM, Olympic Games
	Const Event_Showbiz:int = 204	'Oscars, Golden Globes, red-carpet-events
 
	'Reportage-Genre 300+
	Const Feature:int = 300
	Const Feature_YellowPress:int = 301
```


#### price_mod
(outdated, use of "modifier"-tag possible )
Define a value different to `1.0` (100%) to modify the price of the licence

#### available
Use `1` if the programme is available for trade and `0` if it is a programme which gets made available by some triggers (eg. news about a "newly found classic").

#### flags
`flags` store various options in one numeric value (a so called "bitmask"), So to find out what value to use, just add the indvidual flag-numbers (1 and 2 = 3).

The values are defined in "game.gameconstants.bmx" as the following:
```
Type TVTProgrammeDataFlag {_exposeToLua}
	'Genereller Quotenbonus!
	Const LIVE:Int = 1
	'Bonus bei Kindern / Jugendlichen. Malus bei Rentnern / Managern.
	Const ANIMATION:Int = 2
	'Bonus bei Betty und bei Managern
	Const CULTURE:Int = 4
	'Verringert die Nachteile des Filmalters. Bonus bei Rentnern.
	'Höhere Serientreue bei Serien.
	Const CULT:Int = 8
	'Bonus bei Arbeitslosen und Hausfrauen. Malus bei Arbeitnehmern und
	'Managern. Trash läuft morgens und mittags gut => Bonus!
	Const TRASH:Int = 16
	'Nochmal deutlich verringerter Preis. Verringert die Nachteile des
	'Filmalters. Bonus bei Jugendlichen. Malus bei allen anderen
	'Zielgruppen. Bonus in der Nacht!
	Const BMOVIE:Int = 32
	'Kleiner Bonus für Jugendliche, Arbeitnehmer, Arbeitslose, (Männer).
	'Kleiner Malus für Kinder, Hausfrauen, Rentner, (Frauen).
	Const XRATED:Int = 64
	'Call-In-Shows
	Const PAID:Int = 128
	'Ist ne Serie! Vielleicht besser als den ProgrammeType... so kann
	'auch ne Reportage ne Serie sein.
	'-> SERIES bedeutet hier, dass es etwas zusammengehoeriges ist
	'   also klassische Serien, oder so "Dokusoaps"
	Const SERIES:Int = 256
	'Scripted-Shows/Series/Reportages ... Trash-TV!
	Const SCRIPTED:Int = 512
	'Scripted-Shows/Series/Reportages ... Trash-TV!
	Const CUSTOMPRODUCTION:Int = 512
	'these programmes are hidden from the planner selection
	Const INVISIBLE:Int = 1024
	'a previously "live" programme is now only a "recorded live programme"
	Const LIVEONTAPE:Int = 2048
```

#### licence_flags
Similar to `flags` but this time it contains options about the licence, not the programme in the licence.

The values are defined in "game.gameconstants.bmx" as the following:
```
Type TVTProgrammeLicenceFlag {_exposeToLua}
	Const NONE:int = 0
	Const TRADEABLE:int = 1
	'give back to vendor AND SELL it
	Const SELL_ON_REACHING_BROADCASTLIMIT:int = 2
	'give back to vendor WITHOUT SELLING it
	Const REMOVE_ON_REACHING_BROADCASTLIMIT:int = 4
	'when given to pool/vendor, the broadcast limits are refreshed to max
	Const LICENCEPOOL_REFILLS_BROADCASTLIMITS:int = 8
	'when given to pool/vendor, the topicality is refreshed to max
	Const LICENCEPOOL_REFILLS_TOPICALITY:int = 16
```

#### broadcast_time_slot_start / broadcast_time_slot_end
This defines the start hour and end hour of a licence. Broadcasting is only possible within this time slot.

#### broadcast_limit / data_broadcast_limit / licence_broadcast_limit
Defines a potential limit of broadcasts. `broadcast_limit` defines for all, `data_broadcast_limit` for all programmes and `licence_broadcast_limit` defines a limit only valid for this specific licence (if there are multiple licences referencing the same programme).

#### broadcast_flags / data_broadcast_flags / licence_broadcast_flags
Similar to `flags` but this time for the broadcasts, not the data. And similar to `broadcast_limit` you are able to define things generic or individual for a licence.

The values are defined in "game.gameconstants.bmx" as the following:
```
Type TVTBroadcastMaterialSourceFlag {_exposeToLua}
	Const UNKNOWN:int = 0
	'3rd party material might be uncontrollable for the players
	Const THIRD_PARTY_MATERIAL:int = 1
	Const NOT_CONTROLLABLE:int = 2
	Const BROADCAST_FIRST_TIME:int = 4
	'special = Programme->Trailer, Ad->Infomercial
	Const BROADCAST_FIRST_TIME_SPECIAL:int = 8
	Const BROADCAST_FIRST_TIME_DONE:int = 16
	Const BROADCAST_FIRST_TIME_SPECIAL_DONE:int = 32

	'is the material not available at all?
	Const NOT_AVAILABLE:int = 64
	'expose price of the material - eg. not-yet-aired custom productions
	Const HIDE_PRICE:int = 128

	Const HAS_BROADCAST_LIMIT:int = 256

	'material never changes from LIVE To LIVEONTAPE 
	Const ALWAYS_LIVE:int = 512

```