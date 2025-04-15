Welcome to Program Comments. Due to the inherent limits witin Pico8, leaving comments within the code is no longer feasible as a result of the character limit being on the lower end combined with the fact that this project is effectively a visual novel at heart. However: Leaving the program without comments would create confusion and issues down the line, thus I have elected to create this wiki page to dictate exactly what I mean with each part of my program. Thankfully: I don't have to write much as I simply will be moving the comments from the program into here, and adjusting them as necessary.

Due to how many Comments are being added in, not everything will be updated at once, but I intend to fully put in all comments before going further with the program, to make it as clear as possible and help declutter the code.

# _init Variables

These are what I would consider to be essential to the program, and I will try to dictate what they do, and where they're called as necessary. For the variables, I want to limit them to be six characters or less, while still making it easy for me to know what they are/do at a moments glance.

## PRoom

"Where is the Player?" It's important for the program to know where the player is, so we may appropriately do dialogue and events as they move around the map. It also enables us to create a visual map and show the player exactly where they are. The Default should be Room 2, as that is where the story chronologically begins. Rooms 1 and 3 are purposefully not used, due to the layout of the laboratory.

Notably: Due to how the program is created, any room can be chosen as a starting room and the player is able to move through them without issue even if they should chronologically reach another room first. In that event, it would simply play the "first room entry" dialogue before giving the player control, thus in the event that the player ends up out of order, they're able to continue and make progress. The main use case for this is to simplify testing certain rooms without needing to go through other rooms first.

## TCheck

"Are we in the Title Screen?" There are two states our program exists in, whether we're in the title or not. As such: It's worth using this as a variable to enable the player to adjust settings before playing, and creating a possible "continue" function. I valued making this a true/false, as Pico8 makes checks for binaries shorter, i.e: if TCHECK or if not TCHECK

## TPick

Allows us to understand what options we're picking in the Title Screen. We may be able to condense this in the future to make it easier to read and deal with.

## UICLR, TXTCLR, BCKCLR, BRDR

"What does the program look like?" I wanted to create the potential for the player to change the program's color scheme as necessary. After all, on top of allowing them to make it look nicer, I want to create options in the event that someone with color blindness wants to play the game, but can't read or see certain elements as easily, thus this should help at least give them choices.

Initially: I had the following code within the program to rewrite the colors as I see fit, but due to constraints I have temporarily taken them out as they're non critical to the program.

poke(0x5f2e,1)
pal({1,2,3,128,5,129,130,131,133,11,12,138,139,140,141,0},1)


## Room Variables

"How do we track progress between rooms?" Simply: Using small variables, we can check if a player has done something, and similarly only allow them to do a certain action if they have this variable checked, acting as a pseudo item. I will list items, followed by the noted place and intention

* Key1  - Location: Room 2 - Use: Access Room 5
* Key2  - Location: Room 4 - Use: Access Room 6
* Jrnl[1] - Location: Room 5 - Use: Marks that the player read the first Journal entry.
* Meds - Location: Room 5 - Use: Marks that the player has picked up medicine for endings.
* Shears - Location: Room 6 - Use: Allows the player to cut plants various rooms. Entry to Room 6.
* Scan - Location: Room 6 - Use: Marks that the player tried to scan but failed.

## Room Information

"How do we track what the player has done?" I feel that a proper way to do this is to create three sets of arrays to illustrate if the player has entered a room, if the player has done something in a room, and if the player can see another room. In this case: I have made three arrays to illustrate this.

* PrevU - "Can the player see the neighboring rooms they haven't been in?" Due to the nature of the player "seeing" doors and windows, it's important to visually made notes that the player should know of a room's layout, so they understand what their options are. As an example, a player entering Room 5 would see the doors to Room 4 and 6, while also seeing a window for Room 8. In this case, I want these places to be previewed so the player can better understand the layout of the laboratory at a moment's glance, and to show their options. The choice to make these into an array, rather then separate variables was made to save character space, due to the limits of pico8. 

* VRoom - "Has the player been in this room." We want to be able to track how the player moves around the map. Even if the path is more or less railroaded to only allow so much variance, it's important for the player to see their progress, to visually see the boxes on the map as they explore the land. It's important to note that while I certainly **could** include this information inside the following Story tables, it would take a significant amount of variables and characters, which I would hope to avoid due to how tight the limits of pico8 are for visual novels.

* VSub - "How do we know what the player has done in a given room?" Due to the nature of branching options for a given room and allowing the player to do what they wish in whichever order they wish, it's important to track what they've done. Thus: I have used VSub to try and indicate this with an array of arrays, which allows us to modify a *significant* amount of information as we see fit. Do we need to change what an option does after a player selects it? Do we need to change the text with the option? Do we need to add or remove options as necessary? VSub will allow us to do this without issue. It does take a significant amount of space, but it gives us the ability to be quite creative with our branching options. Similar to the other two room information variables, I could certainly stack these within the Story table, but it would take more space than needed and bloat our character and variable information. Notably: I have left Rooms 1 and 3 blank, as they will not exist as rooms and thus have no need for having any preview options.

## Animation Variables

"Can we make animated sprites in the game?" While it does take some variable and character space, I view them like deserts. Not needed, but a nice touch of sweetness to help enhance the flavor of the game. Thus: I have created these variables to try and make the game look a little more animated.

* SBS - "How do we animate the sprites?" Using this variable, S.B.S., or SwapBlinkState, I can put a timer in my update function and each time it hits a certain amount, it swaps between S.B.S. being one or two, which allows us to note that a sprite should alternate between two images, creating limited animation. Due to SBS being a global variable that all animated sprites will reference to, it'll also help make sure that the animation is global, so as an example the map and the options animation won't be on different cycles.

* BTime - "What should the animation interval be?" This variable allows us to set it more easily. In this case: We can have it so the animation is roughly once a second. There are two numbers associated with this. Namely: We set the initial wait before it starts blinking in the program at init, and when we refresh it in _update. We set the _init to be 0 frames, as it helps make the Title Screen smoother and avoid issues of the first blink looking too fast. The second number, fifteen frames, is in our update and we can update it as we see fit. While I would love to have this as a number I could change at a moment's notice and update the animation speed, I don't have the variable or character space to afford this at this time.

* BMap, BSel, BUp, BDn - The four sets of sprites we wish to animate, a map icon, a selection icon, and two scroll icons. I found them important enough to animate as it's critical for the player to understand and see each of these four elements in the program. The player _must_ be able to identify where they are, and a blinking indication is an excellent way to show this. The player _must_ know what option they're currently selecting, and a blinking selector lets them understand what they're hovering over. Finally, each of the two directional blinks are important to let the player know that the option selection can scroll, blinking if the player is can move up or down respectively. With this, it gives the program more life.

## Dialogue Variables

"How do we know what Dialogue to show?" We want to understand where we are in the Dialogue, and which ones to display. Thus, we have the following variables to help with them, though some may be outdated and can be replaced. I am currently in the process of looking over the Dialogue portion of the program, as I feel there's many redundant parts.

* DSel - "What choice did the player make?" If we don't understand that, then this wouldn't be a visual novel and instead be a glorified book. The player must have an influence on how the story goes, and can make choices that matter. Thus: If the player selects the second option in a room, then we mark that by showing the "DSel", or DialogueSelection, is now 2. We reset it back to one after it has run any appropriate events, to help avoid confusing the program, but this allows us to better know what we should be marking down.