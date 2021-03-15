# Scenario HUD

## Unit Action Section

The unit actions part of the hud, is placed on the lower left of the screen, when a player-owned unit is selected.
The section is then further split into a few tabs, where the most important tab, for the selected unit, will be the ones shown.
Not all tabs contain valid actions for all units. The main tabs for this section is as follows. Each of the tabs, can be split further into more tabs, if needed.

- Construction
- Training
- Settings

### Construction

On the Construction tab, the unit can be ordered to construct specified buildings. When a building is selected, a holographic version is displayed the players cursor.
The player can then select where to place the building. Holding down either of the Shift keys while placing the building, allow for multiple to be placed.
Some buildings also allow for the player to hold down the left mouse button while placing, to place a chain of interconnecting buildings. A building will specify when it can connect to others of its type.

The Construction tap is however split into a few tabs, as many building exists, and as such they are sorted into a few categories.
The tabs are as follows.

- Civilian Buildings
- Military Buildings
- Faith Buildings

The civilian buildings tab, contains building focused on economic parts of the civilization.
The Military Buildings tab, contains buildings to construct a military, along with buildings to defends ones base.
Finally the Faith buildings tab, contains buildings to worship and gains benefits from the deities of the world.

### Unit Training

Some units may be able to train other smaller and weaker units.
Doing so will be done from this tab.

While a unit is training other units, it is incapable of moving.

### Unit Settings

On the Settings tab, there are two more tabs. The first is a general options tab, with a few settings.
The other tab is a Formations tab, which sets the formation that the unit(s) should walk in.
The general options tab, includes the following actions, but is not limited to them.

- Kill the Unit
- Guard Area
  - Can target units or buildings to Guard.
  - Attacks enemies that enters the area.
  - Attacks enemies that attack the guarded unit or building.
- Patrol
  - Walks from current position to targeted position, attacking enemies that gets to close.
- Attack Move
  - Move to a targeted area, attacking any enemies encountered on the way.
- Chase Mode
  - Aggressive
    - Chase until own death.
  - Defensive
    - Chase until loss of Line of Sight on target.
    - Until moved the units line of sight from the original position.
      - e.g a unit with a line of sight of 15 meters, will move 15 meters, before returning.
  - Stand your Ground
    - Will not chase.
    - Will attack from the spot, if enemies are in range.

## Building Action Section

The building action part of the hud, is placed on the lower left of the screen, when a player-owned building is selected.
The section is then further split into a few tabs, where the most important tab, for the selected building, will be the ones shown.
Not all tabs contain valid actions for all buildings. The main tabs for this section is as follows. Each of the tabs, can be split further into more tabs, if needed.

- Training
- Research
- Settings

### Building Training

On the Training tab, the building can be ordered to construct specified units, in a select quantity and order.
Only one unit at a time, per building will be constructed at a time.

### Research

On the Research tab, the building can be ordered to research improvements, for the civilization.
An improvement can only be researched ones, but multiple buildings working on the same one will speed up the progress speed of the research.

### Building Settings

On the Settings tab, different smaller actions and settings can be set for the selected building(s). Things that can be done are as follows.

- Raze the Building
- Adjust Productivity Priority
  - Researching vs Training
  - Defaults to 50%/50%

## Groups

When unit(s) or building(s) are selected, it/whey can be saved to a Group by pressing Shift and a number between 1-9, inclusive.
Pressing control instead, will add the selected unit(s) or build(s) to the number pressed.

Pressing the number again will then select all the units or buildings in the Group.

Having selected units or buildings in a Group, pressing a Shift or Control followed by 0, will remove them from any groups they are in.
A unit or building can only be in one group at a time.

## Map

The HUD contains a map of the scenario in the lower right.
Not everything on the map is show from start, as it is covered in fog.

The Map can be pulled up and enlarged in the center of the screen by hitting Tap. Hitting Tap again with shrink it ones more.
While enlarged, the map can be zoomed on with the Mouse wheel.

## Research Tree

The Research tree shows all currently researched improvements, along with any that can be researched with some work.
The tree is in a pop-out tab, in the upper left side of the HUD, below the Unit Groups.

Different researches can be started from this view, if the necessary buildings exists in the players civilization.
When a research is clicked it will the started in all buildings at the same time.

If multiple researches are clicked, buildings will try to equalize productivity on each clicked research.
if a Shift key is held while clicking researches, they will be queued up, starting after the currently researching ones has been completed.
If a research is clicked, but the player has insufficient resources for it, it will be queued up, and started ones enoughs resources has been acquired.
If a research, with un-researched prerequisites is clicked, all the prerequisites researches are queued up.

The Research tree can be pulled out by pressings a control and Tap, and closed again, by doing the same thing.

## Production Line

Much like the Research tree, this pop-out tap, shows all units that can be trained currently.
Any units that are missing buildings, research or any other prerequisites, will be greyed out

Training different units can be started from this view, if the necessary buildings exists in the players civilization.
When a unit is clicked it will be started in a building, prioritizing those with the least amount of utilized Productivity.

If multiple researches are clicked, buildings will try to equalize productivity on each clicked unit. Remember a building can only train one unit at a time.
If a Shift key is held while clicking a unit to train, 5 will the queued up in the Civilization.
If a Control key is held while clicking a unit to train, 15 will the queued up in the Civilization.

Any units that queued up from this tab, is split evenly between all buildings capable of building the unit.

Finally the tab contains a "To Arms!" button, which can be toggled on and off.
While on, any buildings ordered to build units, will use 100% of its productivity to produce the units.
This is especially useful if under attack, when more units usually is more useful, than researching improvements.

## Time Indicator

The time indicator is located at the top of the screen in the center, and is visualized as a sun, during the day, and an moon, during the night.
The moon will also show its wax and wane, which effect line of sight.

## Deity Power Wheel

The Deity Power Wheel is arranged in a half circle around the Time Indicator.
There is 5 slots in the wheel, one for each deity power, from Major deities, that can be worshipped per civilization.

## Selection Pane

Placed to the left of the map.
Shows a list of the units and/or buildings in the current selection

## Garrison Pane

Placed to the left of the map, while opened.
Shows a list of the units garrisoned in the selected building.

## Portrait

Placed in the center bottom of the screen.
Shows an animated image of the currently selected unit or building.

Above the image, is the name of the selected unit.
Above the name, is the owner of the unit, in smaller text.
Around the image are statistics about the units.
On the left it shows the resistances, health, health regeneration, and similar survival stats.
On the right its shows the damage, range, movement and attack speed, line of sight and approximate accuracy over the past few attacks

If multiple units or buildings are selected, then the statistic shows a average of the selection.
The unit or building shown in the Portrait can be changed by clicking on the units in the Selection Pane.

## Menu Bar

The menu bar is located in the uber right part of the screen, and contains a handful of useful buttons.
Among theses buttons are the following. Do note that there might be more buttons, than those listed below.

- Objectives
- Deck View
- Diplomacy
- Trade
- Game Menu
