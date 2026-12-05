`iv-oracle:Waypoint|34|A constructed bridge spans a river or gap|oracle_rollable:lodestar/location/overland/waypoint` 
`iv-oracle:Landmark|36|Settlement|oracle_rollable:lodestar/location/overland/landmark` 

`iv-oracle:Settlement Trouble|3|Dangerous discovery|oracle_rollable:classic/settlement/trouble` 
```iron-vault-mechanics
oracle-group name="Action and Theme Oracles: New Action and Theme Oracles" {
    oracle name="[Action and Theme Oracles \/ Action](datasworn:oracle_rollable:classic\/action_and_theme\/action)" result="Mourn" roll=46
    oracle name="[Action and Theme Oracles \/ Theme](datasworn:oracle_rollable:classic\/action_and_theme\/theme)" result="Vengeance" roll=42
}
```

Did someone die?  `iv-oracle:Likely|18|No|move.oracle_rollable:classic/fate/ask_the_oracle.likely` 
Was Whitebrook raided and pillaged by Sendra's forces?  `iv-oracle:Likely|45|Yes|move.oracle_rollable:classic/fate/ask_the_oracle.likely` 


> Sendra and her forces had recently attacked Whitebrook. The people mourn their losses and swear vengeance against her. 