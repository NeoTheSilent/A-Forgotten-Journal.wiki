Welcome to Program Comments. Due to the inherent limits witin Pico8, leaving comments within the code is no longer feasible as a result of the character limit being on the lower end combined with the fact that this project is effectively a visual novel at heart. However: Leaving the program without comments would create confusion and issues down the line, thus I have elected to create this wiki page to dictate exactly what I mean with each part of my program. Thankfully: I don't have to write much as I simply will be moving the comments from the program into here, and adjusting them as necessary.

Due to how many Comments are being added in, not everything will be updated at once, but I intend to fully put in all comments before going further with the program, to make it as clear as possible and help declutter the code.

# _init Variables

These are what I would consider to be essential to the program, and I will try to dictate what they do, and where they're called as necessary. For the variables, I want to limit them to be six characters or less, while still making it easy for me to know what they are/do at a moments glance.

## PRoom

"Where is the Player?" It's important for the program to know where the player is, so we may appropriately do dialogue and events as they move around the map. It also enables us to create a visual map and show the player exactly where they are. The Default should be Room 2, as that is where the story chronologically begins. Rooms 1 and 3 are purposefully not used, due to the layout of the laboratory.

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