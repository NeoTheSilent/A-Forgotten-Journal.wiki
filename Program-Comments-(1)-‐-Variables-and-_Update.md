Welcome to Program Comments. Due to the inherent limits witin Pico8, leaving comments within the code is no longer feasible as a result of the character limit being on the lower end combined with the fact that this project is effectively a visual novel at heart. However: Leaving the program without comments would create confusion and issues down the line, thus I have elected to create this wiki page to dictate exactly what I mean with each part of my program. Thankfully: I don't have to write much as I simply will be moving the comments from the program into here, and adjusting them as necessary.

Due to how many Comments are being added in, not everything will be updated at once, but I intend to fully put in all comments before going further with the program, to make it as clear as possible and help declutter the code.

# _init Variables

These are what I would consider to be essential to the program, and I will try to dictate what they do, and where they're called as necessary. For the variables, I want to limit them to be six characters or less, while still making it easy for me to know what they are/do at a moments glance.

## PRoom

"Where is the Player?" It's important for the program to know where the player is, so we may appropriately do dialogue and events as they move around the map. It also enables us to create a visual map and show the player exactly where they are. The Default should be Room 2, as that is where the story chronologically begins. Rooms 1 and 3 are purposefully not used, due to the layout of the laboratory.

Notably: Due to how the program is created, any room can be chosen as a starting room and the player is able to move through them without issue even if they should chronologically reach another room first. In that event, it would simply play the "first room entry" dialogue before giving the player control, thus in the event that the player ends up out of order, they're able to continue and make progress. The main use case for this is to simplify testing certain rooms without needing to go through other rooms first.

## INV(ENTORY)/INV(ENTORY)N(UMBER)

"Is the player checking their inventory?" A recent addition, as of 1.17, but being able to check your inventory at any neutral state is important, so the player can understand what they do and don't have. This also lets them know if what they picked up is important, and more importantly enables access to save menus for the player.

## TCheck

"Are we in the Title Screen?" There are two states our program exists in, whether we're in the title or not. As such: It's worth using this as a variable to enable the player to adjust settings before playing, and creating a possible "continue" function. I valued making this a true/false, as Pico8 makes checks for binaries shorter, i.e: if TCHECK or if not TCHECK

## TPick

Allows us to understand what options we're picking in the Title Screen. We may be able to condense this in the future to make it easier to read and deal with.

## CLR[X], BRDR

"What does the program look like?" I wanted to create the potential for the player to change the program's color scheme as necessary. After all, on top of allowing them to make it look nicer, I want to create options in the event that someone with color blindness wants to play the game, but can't read or see certain elements as easily, thus this should help at least give them choices. The CLR[X] array represents the Text, UI, and Background colors.

Initially: I had the following code within the program to rewrite the default colors as I see fit, but due to constraints I have temporarily taken them out as they're non critical to the program.

poke(0x5f2e,1)
pal({1,2,3,128,5,129,130,131,133,11,12,138,139,140,141,0},1)

## B(ack)P(ack)

"What does the player currently have?" We need a way to track what the player currently owns, and after a certain point rogue variables are no longer efficient. Thus, we use these arrays to document what the player has and allow the program to pull from them. As it stands, we currently have room for the player to have 12 items, excluding the Journal pieces.

## Room Variables

"How do we track progress between rooms?" Simply: Using small variables, we can check if a player has done something, and similarly only allow them to do a certain action if they have this variable checked, acting as a pseudo item. I will list items, followed by the noted place and intention

* Keycard 1 "Green"  - Location: Room 2 - Use: Access Room 5
* Keycard 2 "Six"  - Location: Room 4 - Use: Access Room 6
* Medicine - Location: Room 5 - Use: Marks that the player has picked up medicine for good endings.
* Shears - Location: Room 6 - Use: Allows the player to cut plants in various rooms. Entry to Room 6.

## J(ou)rn(a)l/T(ried)d(oor)

Small arrays to help us keep track of important information.

## Room Information

"How do we track what the player has done?" I feel that a proper way to do this is to create three sets of arrays to illustrate if the player has entered a room, if the player has done something in a room, and if the player can see another room. In this case: I have made three arrays to illustrate this.

* PR - "Can the player see the neighboring rooms they haven't been in?" Due to the nature of the player "seeing" doors and windows, it's important to visually made notes that the player should know of a room's layout, so they understand what their options are. As an example, a player entering Room 5 would see the doors to Room 4 and 6, while also seeing a window for Room 8. In this case, I want these places to be previewed so the player can better understand the layout of the laboratory at a moment's glance, and to show their options. The choice to make these into an array, rather then separate variables was made to save character space, due to the limits of pico8. Similarly, to help make things more efficient, we've placed the X and Y coordinates, and the special identifier into them to make them arrays of arrays.

* VRoom - "Has the player been in this room." We want to be able to track how the player moves around the map. Even if the path is more or less railroaded to only allow so much variance, it's important for the player to see their progress, to visually see the boxes on the map as they explore the land. It's important to note that while I certainly **could** include this information inside the following Story tables, it would take a significant amount of variables and characters, which I would hope to avoid due to how tight the limits of pico8 are for visual novels.

* VSub - "How do we know what the player has done in a given room?" Due to the nature of branching options for a given room and allowing the player to do what they wish in whichever order they wish, it's important to track what they've done. Thus: I have used VSub to try and indicate this with an array of arrays, which allows us to modify a *significant* amount of information as we see fit. Do we need to change what an option does after a player selects it? Do we need to change the text with the option? Do we need to add or remove options as necessary? VSub will allow us to do this without issue. It does take a significant amount of space, but it gives us the ability to be quite creative with our branching options. Similar to the other two room information variables, I could certainly stack these within the Story table, but it would take more space than needed and bloat our character and variable information. Notably: I have left Rooms 1 and 3 blank, as they will not exist as rooms and thus have no need for having any preview options.

## Animation Variables

"Can we make animated sprites in the game?" While it does take some variable and character space, I view them like deserts. Not needed, but a nice touch of sweetness to help enhance the flavor of the game. Thus: I have created these variables to try and make the game look a little more animated.

* SBS - "How do we animate the sprites?" Using this variable, S.B.S., or SwapBlinkState, I can put a timer in my update function and each time it hits a certain amount, it swaps between S.B.S. being one or two, which allows us to note that a sprite should alternate between two images, creating limited animation. Due to SBS being a global variable that all animated sprites will reference to, it'll also help make sure that the animation is global, so as an example the map and the options animation won't be on different cycles.

* Delay - "How do we prevent the player from just spamming skip?" Sometimes pressing skip too much causes issues, so we put in a variable to prevent the player from spamming it too quickly.

* BTime - "What should the animation interval be?" This variable allows us to set it more easily. In this case: We can have it so the animation is roughly once a second. There are two numbers associated with this. Namely: We set the initial wait before it starts blinking in the program at init, and when we refresh it in _update. We set the _init to be 0 frames, as it helps make the Title Screen smoother and avoid issues of the first blink looking too fast. The second number, fifteen frames, is in our update and we can update it as we see fit. While I would love to have this as a number I could change at a moment's notice and update the animation speed, I don't have the variable or character space to afford this at this time.

* BMap, BSel, BUp, BDnm BIn(ventory) - The five sets of sprites we wish to animate, a map icon, a selection icon, and two scroll icons and an inventory icon. I found them important enough to animate as it's critical for the player to understand and see each of these four elements in the program. The player _must_ be able to identify where they are, and a blinking indication is an excellent way to show this. The player _must_ know what option they're currently selecting, and a blinking selector lets them understand what they're hovering over. Finally, each of the two directional blinks are important to let the player know that the option selection can scroll, blinking if the player is can move up or down respectively. With this, it gives the program more life.

## Dialogue Variables

"How do we know what Dialogue to show?" We want to understand where we are in the Dialogue, and which ones to display.

* DSel - "What does the player want to pick?" Importantly: We must be able to allow the player a choice. In this case, let's say we have option A, option B, and option C. Regardless of which answer is correct, we must allow the player to make that choice before we let them know what happened as a result. Thus, we need an integer to signify which option they picked, which will then let us mark that the player has picked that subroom and provide the correct dialogue as a reward.

* CSel - "Did the player actually select it?" Similarly: A player should have to make a note that they wanted to go forward with their choice. A player can scroll as they like through the menu, but they shouldn't fear picking an option simply for looking at the title first. Thus, we use this boolean to confirm if they've actually selected the option or not. Notably: We can also use this to see if the player is within branch dialogue or main dialogue. Simply: If the player is no longer making a choice, we should display the main dialogue for the room instead, and if they are making a choice, show the branch dialogue.

* Lock - "How do we handle choices during dialogue?" If the player is in the middle of the dialogue, we do __not__ want them to be able to make new choices for the room while within the dialogue. Thus: We will use this boolean to "lock" the ability to scroll through options and make choices until they're finished with dialogue. As this can occur whether the player is whether they're in main dialogue or branch dialogue, we do require a second boolean.

* I.M.V. - "Where exactly in the dialogue are we?" As we give the player dialogue to read, we should know where exactly in said dialogue we are. Otherwise, we may not be able to accurately display the correct part of the dialogue for the given room. Thus, we use I.M.V. for this purpose, or InitialMainValue. The default for this is 1, as we usually want to display the first value in the dialogue first. Thus, as the player finishes reading the first page of dialogue for a given room/choice, we can increment this to move the dialogue along.

* Scrl - "How will the text display?" It'd be unfortunate to just through wall after wall of text at the player. I feel that it'd be much nicer to display each letter one at a time, almost like a typewriter to help set the mood better. Thus, we need a way to actually do that. This variable serves that purpose, it'll increment by one for each character in the given string until we reach the end to reach this purpose.

# S(tory)

This is the meat of our game. Without this, this program may as well not exist. Notably: While this includes a majority of the narrative of this story, it does not contain all of it. This is due to the fact that certain events may change the text for a given room, or add options for the player that shouldn't display at the start. I've chosen to represent the story in a set of nested tables.

## Rooms

"Where is the player?" - In this game, there are twelve total rooms that the player can be in. Of these twelve rooms, Rooms 1 and 3 are not intended to be used, though we still put them in for the map function, as it's more efficient to create empty rooms than it is to specifically make the map appear as I need instead. 

Due to how we go through our rooms, we plan around the fact that a player may revisit certain rooms at any given time. Specifically: The Player is able to move through Rooms 4-6 as they please, and will later have to go through rooms 9-12 back and forth to ultimately unlock Rooms 7 and 8. Thus, despite the fact that there are only ten real rooms, we plan to modify the existing rooms to repurpose them throughout the program. We don't need to use a "room" name for the rooms, as we can simply call them by their number instead to save space.

## M(ain)

Represents the Main Dialogue. Each time a player enters a new room, this is the default dialogue that should play. When entering a "neutral" state where a player hasn't made a choice yet, the last Main Dialogue page will always display, to act as a neutral point for the player to understand there's nothing else to read in the main dialogue.

## C(hoice)

Represents the Choices that the player can make. All we need to give is a small summary of what the main character will attempt to do in regards for a given option, i.e: if they see a door, one option could be "go through door". Even if the door is locked, it doesn't matter as it's what the character *thinks* of the option before going further, and that the following dialogue will correct any misgivings.

## B(ranch)

Our Branch Options represent the player choosing an option and the dialogue that comes from their decision. This is the where the player will see the consequences of their actions, good or bad. This area is the one that has the highest likelihood of changing during game progress, due to the event changing a given branch often.

# T(itle)

Similar to the Room Table, there's an important use-case for having a table that represents the Title Screen. The Main Dialogue is irrelevant, unfortunately, but we want to keep the variable to ensure the program runs smoothly as it requires one to allow us to make a choice. Our Choices in this case represent being able to start a new game, continue an old one, or change the options. With that said:

## O(ptions)

This allows us to use our colored variables from before in CLR to change the look of the program. That is the sole purpose of Options for now. We don't intend to allow the background of the screen change, due to the difficulty in making it look presentable.

## CDial

CDial, or CurrentDialogue, represents to the program what we're currently looking at. It doesn't represent simply what Room we're in, but instead represents _exactly_ what paragraph of what room of what dialogue we're currently reading. We keep it as an independent variable to avoid needlessly overwriting the main story table, as there may come times that we intend to reread various parts of it. Thus, having this act as a pseudo-pointer gives our program greater freedoms in allowing us to move through the dialogue at will. With how our program works, we can point to any room and any dialogue and simply note that we wish to move there at this time. With our program, we simply initialize it to start the dialogue as the first main dialogue of the room the player is currently in.

# _Update()

```
if scrl<#sdial(cdial) then
 scrl+=0.5
 if btnp(5) and delay==0 then
  delay=10
  scrl=#sdial(cdial)
 end
elseif scrl==#sdial(cdial) and btnp(5) and not tcheck then
 inv=not inv
elseif scrl>#sdial(cdial) then
 scrl=0
end

if btime>0 then 
 btime-=1
elseif btime==0 then
 if sbs==2 then 
  sbs=1
 else 
  sbs=2 
 end
btime=15
end
```

We update three variables in _update every frame. The first is scroll, as we want to advance the text that's displayed. Updating the speed here will also allow us to change how fast/slow the dialogue is. 0.5 is preferred, as it gives a nice speed without causing issues in the program later on. In the future, a potential option for text speed may be added if I have an excess in characters after writing everything. We also run a catch for if the scroll ever exceeds what it should be. In this case, it simply resets the scroll to zero.

We also run our check to see if the player is allowed to check their inventory. So long as we're in a neutral state (i.e: If all text is displayed and the player can continue or make a choice), the player is allowed to look at their inventory by pressing the fifth button assuming they're not in the title screen, default being X. This will also allow the player to check their save password once we have it implemented.

We also want to update our blinking variable, sbs, every 15 frames. As such, we update it here. Due to the fact that all variables use sbs, this means everything is synched up automatically, and we don't need to worry about it getting out of synch.