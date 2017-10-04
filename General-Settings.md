# General Settings

Here's a quick overview of the general settings of WunderSys that you can view using `wshow settings`. To configure any of these options, use the `wconfig` alias like so: `wconfig siphealth 80`. You should see a message from the system confirming the changes.

`usetransmutation` : Can be true or false. If true, uses minerals to cure. Otherwise, relies on herbs.

`valerianpipe` : ID of your pipe filled with valerian (herbs) or realgar (minerals).

`elmpipe` : ID of your pipe filled with elm (herbs) or cinnabar (minerals).

`skullcappipe` : ID of your pipe filled with skullcap (herbs) or malachite (minerals). 

`valeriantwopipe`, `elmtwopipe`, `skullcaptwopipe` : IDs for your respective backup pipes or `false` if you only use one set.

`siphealth`, `sipmana` : The percentages (numbers only) at which you will begin to sip health and mana elixir, respectively.

`aeonsiphealth`, `aeonsipmana` : Same as above but used when you are afflicted with aeon or in a retardation vibe.

`manapercent` : You will not use the focus, insomnia or clot abilities unless your mana is above this percentage (numbers only).

`unsoftpausehealth` : Will automatically unpause the softpaused system if your health falls below this percentage (numbers only).

`usemoss` : `true` to enable use of moss (herbs) or potash (transmutation). `false` to disable.

`mosshealth`, `mossmana` : The percentage at which you'll begin to use moss for curing health and mana, respectively (numbers only).

`useinsomnia`, `usefocus`, `useclot`, `userage` :  `true` to enable automatic use of these curing options. `false` to disable. 

`autotree` : `true` to allow serverside curing to use the tree tattoo automatically. `false` to disable.

`aeonblock` : `true` to allow WunderSys to block commands in favor of curing aeon. `false` to disable.

`parrystrategy` : Selects a parry strategy. Currently only `lasthit` is enabled, parrying whichever of your limbs was hit last.

`profileonburst` : Tells the system which profile to use when starburst activates. `basic` is the default.

`profileondeath` : Tells the system which profile to use after true death. `basic` is the default.


