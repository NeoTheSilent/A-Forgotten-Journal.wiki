# UI Page

The UI Page functions to two sets of functions. Functions in relationship to how the program looks appear here, as well as the functions that act as tools for QoL. Everything here has been streamlined to ensure that adjusting the numbers isn't particularly hard.

## Functions - UI() and RF()

Despite being named UI and this being the UI, it's not the largest part of this program. Instead, this and it's child function RF() are for the general look and nothing else of this program.

```
function ui()
rf(0,0,128,2)
rf(0,0,2,128)
rf(0,86,128,89)
rf(0,124,128,128)
rf(125,0,128,128)

if inv then
rect(2,89,125,124,clr[1])
line(6,15+ceil(#bp/2)*10,120,15+ceil(#bp/2)*10,clr[1])
line(6,13,120,13,clr[1])
rect(5,112,122,92,clr[1])
else
rf(95,86,97,128)
rect(98,89,125,124,clr[1])
rect(2,89,95,124,clr[1])
end
rect(2,2,125,86,clr[1])
end
```

During testing, I had learned that instead of using rectfill(1,2,3,4,clr[x]), it was more efficient in characters to make a child function, rf() that only exists as rectfill, as it saves me roughly 25 characters, yet unfortunately it's not cost efficient to do the same for rect() as I would lose characters. Rectfill is just too long of a variable name. We also have to conditionally render these UI elements depending on what part of the game we're looking at, hence "if inv" Notably: As of 1.19, we're testing the concept of dynamic inventory space, and thus using our b(ack)p(ack)'s limit as a way to calculate where we should put certain variables.

```
function rf(v,w,x,y)
rectfill(v,w,x,y,clr[3])
end
```

The function in question for reference. We only have it as it saves characters, while costing more tokens.

## Function - Pckt()

```
function pckt()
--
print("inventory",46,6,clr[2])
print("journal pages: ",6,18+ceil(#bp/2)*10,clr[2])
--
y=ceil((#bp/2)*10)
z=(1+(#bp/2))
for i=1,#bp do
 j=flr(i/z)
 k=i*10
 if i>z and #bp%2==1 then
  k-=5
 end
 rect(12+j*60,5+k-j*y,60+j*60,13+k-j*y,clr[2])
 if bp[i][2]>0 then
  print(bp[i][1],14+j*60,7+k-j*y,clr[2])
  if i==invn then
   print(sub(sdial(bp[i][3],30),1,scrl),8,94,clr[2])
  end
 end
end
--
invn=opt(invn,1,#bp,2)
l=flr(invn/z)
m=invn*10
if invn>z and #bp%2==1 then
 m-=5
end
blink(bin,1,1,4+l*60,5+m-l*y)
--
 print("save code: ",8,116,clr[2])
end
```

This function represents our entire inventory, and allows us to display exactly what the player currently has. We use a variety of math checks to ensure that everything displays correctly without us needing to worry about having to hard code in the placements, allowing us to add and remove inventory items at a moment's notice. Of course, due to the fact that items are only picked up *after* an event is complete, inventory will not properly display the moment an item is picked up, and only will do so after the event has triggered. This is intentional behavior, due to the issues in letting events occur instantly. We create j and k as temporary variables as it does save character space over the course of the program, and improve readability somewhat.

We use InvN to understand what part of the inventory we're looking at, to understand what we should be displaying, and we use a set of premade variables to help us with simplifying the calculations, such as z being aimed to understand "What is 1 above our halfway point", or y as a proper "when should the inventory boxes move over to the next column", and similarly L/J being "Are we over the halfway point or not" via Z. Notably: We also have checks that I was hoping to optimize, but ultimately saw it was inefficient to be a function, for understanding what to do if there was an odd number of inventory slots. Thus, with this more complicated and bulky inventory function, we hit all the possible states our inventory can be in, and we never have to worry about having to rework the code if we need a different amount of inventory slots.

## Function Opt()

```
function opt(c,n1,n2,i)
 if btnp(i) and c>n1 then
  c-=1
  sfx(1)
 elseif btnp(i+1) and c<n2 then
  c+=1
  sfx(1)
 end
 if inv then
  if btnp(0) and c>n2/2 then
   c-=n2/2
   sfx(1)
  elseif btn(1) and c<=n2/2 then
   c+=n2/2
   sfx(1)
  end
 end
 return c
end
```

We have two times that we want the player to be able to move around the menus, using the left and right buttons. The first is in our options page in the title screen, and the other is in the inventory. We use this function for both, using a series of checks to ensure that everything is properly used and that buttons can simply be remapped as the option changes, and to properly set our bounds for what the player is allowed to do.
 
## Function - Grid()

Grid represents the minimap that the player can see in the bottom-right corner of the screen. Due to the fact that we wish to hide it before the player starts/continues the game, we don't place it within UI() as that check would cost excessive characters that we would rather not spend.

```
for r=0,3 do
 for c=1,3 do
  p=r*3+c
  if vroom[p]==1 or p==proom then
   blink(bmap,1,p==proom,92+8*c,115-8*r)
  end
 end
end
```

Using R(ow) and C(olumns), we aim to create our map. Only 12 rooms exist, and we'd rather it be 3x4, thus we can simply let our Row number vary from 0 to 3, and likewise Columns from 1 to 3. Thus, with the calculation for P(lacement) being R(ow)*3+C(olumn), we can use it to calculate if we should display the room on the map. The two checks are simple: "Are we in the room" and "Have we ever been in the room". If the answer is "yes" to either, we can use the blink function (explained later) to display it. The blink function automatically will display whether we're in the room as well and will display that sprite without needing additional characters.

```
for i=1,#pr do
 if pr[i][1]==1 then
  prev(pr[i][2],pr[i][3],pr[i][4])
 end
end
```

In order to make the rooms previews more streamline, I've revised the preview room system as of 1.16.5. With this, we can now automate this to automatically pull from our previewrooms array and take that information to properly display it. With that however, we should discuss the prev() function.

## Function - Prev()

```
function prev(x,y,c)
 if c<2 then
  spr(010,x+8,y,1,1,1)
 end
 if c<3 then
  spr(010,x-8,y)
 end
 if c<4 then
  spr(009,x,y-8)
 end
end
```

With this: We take the information that's input into UI() and translate the X and Y coordinates to properly display the correct "preview" sprite based on what the arrays tell us. X and Y are rather self explanatory as coordinates, but C represents our "Choice" on what we are allowing to be previewed. If it's 3, for example, then all three neighboring rooms can be previewed. Similarly, if c is 1, then only one room can be previewed. Due to room layouts, we never need to worry about rooms beneath us being previewed, but even if we did we could simply add that on without issue.

## Function - Blink()

A continuation of the question "what do we do if we want animated sprites?"

```
function blink(b,c1,c2,x,y)
 if c1 and c2 then
  spr(b[sbs],x,y)
 else
  spr(b[1],x,y)
 end
end
```

This function is rather small and compact, and fulfills exactly what I want. So long as both C(ondition)1 and C(ondition)2 are fulfilled, it'll properly animate the sprite as requested, flipping between the two input sprites every fifteen frames via SBS. As a result of us properly making these require two conditions, it also allows us to perform rather creatively when it comes to animation. In the event that the item we want animated only requires one condition, or even zero, we can simply put in any number (such as 1, which is visible in the previous Grid() function) in the spot of the condition, as then it will simply check if 1 exists, and it certainly does.

## Function - Choices()

This is a game, first and foremost. If the player cannot make a meaningful choice, then it may as well be a book. Thus: We need to ensure that the player is allowed to make a choice and how it handles them pressing various buttons. Of course:

```
function choices(s)
 if not lock then
  if scrl==#sdial(cdial) then
   mc(r)
  end
```
 . . .
```

There are times where we don't wish for the player to do anything. In that event, we prevent them from being able to do anything. Otherwise, assuming the player is in an idle state and is allowed to make a decision, then we must first see something. In regards for (s), we can consider that r represents the room that the player is in. Assuming that the player isn't locked, once the screen has displayed all of the text, we give the player the ability to scroll through mc(). 

Of note: Our program will *usually* only want to display three options, but holds the capability for more or less via our exception checkers.

```
u3=3
if #r.c>3 then
 blink(bup,dsel>1,scrl==#sdial(cdial),4,117)
 blink(bdn,dsel<#r.c,scrl==#sdial(cdial),9,117)
else
 u3=#r.c
end```

Due to the limits of our program, we can only display three options at a time. There is no room for more, as any extra options would have to heavily limit the length of the option name, or cut into the dialogue. Neither option is acceptable. Thus, I want to display to the player that more options than the ones shown exist. These are represented by these "blinks", which represent an up and down arrow respectively. They will blink if the player can scroll up and down respectively, though we haven't exactly discussed how you can scroll just yet.

As we want to display three options, we should let our program know if we have less than three options available. For this reason, we have also put in u(nder)3, and we check to see how many options exist in that case and make that u3's value.


```
if dsel>2 then
 o3=dsel-3
else
 o3=0
end
```

It's important to know where we are in our options. First: We check the dialogue selection we're in. If it's 1, 2, or 3, then nothing happens. However, should we be over 3, then o(ver)3 will have it's value equal to what that number is. This allows us to know exactly where we are in our options as we scroll through them, and allows us to dynamically load our choices. 

```
for i=1,u3 do
 print(r.c[i+o3],15,82+(i*10),clr[2])
 blink(bsel,i+o3==dsel,scrl==#sdial(cdial),5,80+(i*10))
end
```

Finally: This is where we finally print and display our options. There's a lot to unpack here. First, with i=1 to under3, we should always print three or less options at all times. If there's only two options, then only two will print. Likewise, one if there's only one choice. Next: Thanks to over3, we can dynamically scroll through the options by changing the option each time we scroll down. In this case, let's suppose the player presses "down" twice, while they're hovered over the third option.

```
 1  =>  2  =>  3
 2  =>  3  =>  4
[3] => [4] => [5]
```

In this case, while it appears to the player that they're scrolling down the list, instead as over3 dynamically updates while the player scrolls, we're simply changing what the option is. Similarly: We can ensure that they display as we want via i to ensure that they stay within the bounds of the box no matter what, and that they don't change position. The third selection will always be in the place of the third selection, even if it goes from 3 -> 4 -> 5.

Lastly: We also want to put in an arrow to finally show the player what option they're currently selecting, which similarly will appear for the amount of options we possess. We can also tell if it should blink using the math to know if we're currently selecting it or not.

```
else
 print("continue",15,92)
 blink(bsel,1,scrl==#sdial(cdial),5,90)
end
```

Lastly: Let's assume the player doesn't have a choice they can make. In this instance, all we want to do is allow the player to press "continue" to advance the dialogue after they've read everything in the room.

## Function - M(ove)C(ursor)

```
function mc(s)
 if btnp(3) and dsel<#s.c then
  dsel+=1
  sfx(01)
 elseif btnp(2) and dsel>1 then
  dsel-=1
  sfx(01)
 end
end
```

This is a rather simple function, it exists to allow the player to move the cursor to the limits, i.e: the start (1) or the end (the last possible choice in the room. That's all it does, to try and ensure we always move into a valid choice. We don't have to worry about exceptions, such as the player choosing option 4 and moving to a room with 3 options, as dsel will always reset to one in a new room thankfully. Similarly: We play a nice sound effect to show that the player is currently doing something.

## Function - Sound()

```
function sound(s)
 if ord(s[scrl])!=(32 or 44 or 46) and ord(s[scrl-1])!=(32 or 44 or 46) and scrl!=#s and scrl%1==0 then
  sfx(00)
 end
end
```

We want to display sound as the program writes each character. Of course, we don't want all characters to display a sound, otherwise it would release a constant stream of noise that'd be an annoyance more than anything. For this reason, we use ord to check the value of the current character being written, as we have several restrictions on whether we want the sound to display or not.

* If it's " ", "," or ".", we don't play sound.
* If the previous character were one of those, we won't play any sound.
* If we're at the end of the string, we won't make any sound since it's over.
* Finally, we use text scroll's delay to make the sounds happen only when it's just written.

In these conditions, it'll make a happy little sound. Currently, this serves the purpose of allowing it to make sound on and off, and almost sound like an Undertale-esque dialogue from the player. It'll still require some refining.

## Function - Bugs()

```
function bugs()		
 if true/false then
  print("item to test: "..[item to test],5,80,clr[2])
 end
end
```

A function used only to test if certain variables are updating when they're supposed to. While this was useful early in the program's lifespan, we've bugfixed many of the issues that would cause problems. As such, it remains here for now for future bugtesting, but is not needed at the moment.