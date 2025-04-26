# Dial(ogue)()

Dialogue represents the bulk of my program, and is split into two sections. The first, Dial() and the second, DDial(). This former Dial() acts as my program's way to recognize the question of "what is the current dialogue?" and give a good answer.

```
function dial(i) 
 if csel then
  ddial(i.b[dsel],vsub[proom][dsel]==0)
 else
  if vroom[proom]==0 then
   lock=true
  end
  ddial(i.m,lock)
 end
...
```

Effectively, the purpose of Dial(ogue) is to take an i(tem) and give a judgment on which part of the dialogue we should actually be looking at. Our first check is to see what we're doing. If CSel is true, then it means that the player has the ability to make a choice. With that being the case, we'll let our secondary program DDial() know that we want to see the Dialogue of that branch, using the current selection, while checking to see if we've actually been in the room before or not, while also tipping the function off to the fact that we're in a branch.

Otherwise, our secondary check is to see if we've been in the room before using vroom[proom]. If we've entered the room before and reached an idle state, then it'll recognize it and skip locking the player's inputs, as they've already gone through the cutscene. Otherwise, we take away the player's controls and assume that they're entering this room for the first time, and that it would be best to simply lock the player's ability to make choices until they've read everything.

```
if btnp(4) and scrl==#sdial(cdial) then
 scrl=0
 lock=not lock
 csel=not csel
end
choices(i)
end
```

The second and last check we have for Dial() is to help transition between "main dialogue" and "branch dialogue". In this case, if we're at the point that we're allowed to make a decision, then we want to reset out text scroll so the next dialogue doesn't start halfway through, or worse. We also want to relock the controls so the player can't make a decision during the results of a previous decision. We also want to tell the program that we're currently within a selection, so we also swap the state of csel as well.

Lastly, we always want choices(i) to be online, as that enables the Choices UI() to display during dialogue, and to properly convey to the program what choices the ChoiceUI should be displaying, so we input i here as well.

# DDial()

As noted earlier, D(isplay)Dial(ogue) is the sister program of Dial(ogue), and acts as the ear to Dial's mouth. When Dial finishes interpreting where the player logically should be, it tells DDial to show the correct dialogue for the correct room. With that, we take a variety of input and use that to understand what dialogue we're actually displaying.

```
DDial(i,tf)
```

We have two variables that we should read from to best understand what's going on. This program is constantly running throughout the entire game, so we want it to understand what to do as the situations change. 

* Our first variable is i(nput), what we're giving to the function so it can extract the strings and display the proper story.
* Our second variable is b(inary), where we want to put in a binary to understand whether we should display all of the dialogue, or just the final idle dialogue that the player can see upon revisiting a room/choice.

```
if b then
 cdial=i[imv]
 . . .
 . . .
else
 cdial=i[#i]
end

print(sub(sdial(cdial),1,scrl),6,6,clr[2])
sound(sdial(cdial))
```

It's here that we have our binary serve it's purpose. Assuming it rings true, then we have good reason to read all of the dialogue in the room. With that being the case, we set the c(urrent)dial(ogue) to be the item's IMV, i.e our InitialMainValue. Effectively, a fancy way of saying that it'll initially be one, and as the player does certain actions, it'll increase by one or reset to 1. The details of such will be discussed in the following section, and are hidden within the two ellipses that I've documented already. Otherwise, it'll simply set the current dialogue to be the last possible dialogue that the item produces.


```
...
 if btnp(4) and scrl==#sdial(i[imv]) then
  scrl=0
  if #i-1>imv then
   imv+=1
  else
   if csel then
    events()
    csel=false
   else
    vroom[proom]=1
   end
   imv=1
   lock=false
  end
 end
...
```

Now that the binary has let us know we want to display everything, we want to be able to iterate through each possible dialogue option. The easiest way to do so is that each time the player "finishes" reading a section of dialogue, they can press "Z" and it'll enact the following logic. First, it resets the textscroll so we don't start midway through the dialogue. Next, it'll increase our IMV by one to advance the dialogue.

In the event that we're at the end of the main dialogue, and that we're one off from the end, we want to finally implement our logic. In this case, we can run our events and reset our current selection if we're in the current selection, as we're at the end. If we're not in a selection, then we simply mark that the room has been viewed, and that we should reset our imv for the next dialogue and finally unlock the controls.

Notably: As a result of this, the program displays our dialogue uniquely. Let's suppose that we're in a room where there are four dialogue boxes to go through.

* Initially, it'll run 1, 2 and finally 3. This is to be expected, as we want to go in chronological order. Once we reach 3, we will end the function.
* Next, we'll relaunch it, letting the binary fail this time so it displays 4. This is expected and desired behavior, as we want the final dialogue to be "idle" dialogue in the main rooms, effectively saying what when we finish making a choice, we can see it instantly.

Thus, the function runs 1 -> 2 - > 3 || 4

This also creates unique logic. Namely, as a result of this, the "final" dialogue of the branch dialogue will *never* display during the initial reading of the room. This is intentional, as now we can use that final dialogue similarly for the main room, and use it for idle dialogue for the player to endlessly replay through the room. This also completes our dialogue. 

## Events() 

Notably, it's important to discuss a fact here. Currently, events() will only room the first time the player goes through the room and reads the "last" text box. This is intentional, as the player is able to move through rooms through events. Thus: If events() ran sooner, then it would create major gamebreaking issues.

As an example, let's say the Player uses Room 2 Choice 3. This choice will move the Player to Room 5. If it works as intended: The player will read through all of the Room 2 Choice 3 dialogue, then move to Room 5 without any further events. This is intended behavior, and it is what we wish to see.

However, if the program instead ran events instantly, then as the dialogue starts, we would instead shift to Room 5 Choice 3 and run that dialogue instead while also running that event. If that room and choice combination also would cause the player to move rooms, then we'd move yet again to new Room Choice 3. It goes without saying that this is unintended behavior.

Thus, we only run the events at the very end of the room dialogue as a result. This still creates issues in itself, as the major question is "If the player revisits a room, and we want to put in an event, what should we do?" With how it's currently setup, the player would never be able to run an event from revisiting dialogue, and we want to avoid that. Thus, I would like to bring attention to Dial()'s Branch check once more.

```
if csel then
 ddial(i.b[dsel],vsub[proom][dsel]==0)
...
```

While with our main room, we only worry about whether Lock is truthy, instead we have a more unique check. We want to know if the player has "visited" that particular subroom using the player room and the dialogue selection as keys. So long as it's zero, the program assumes that it's new dialogue and will run everything, event included. Thus...

With our events program, we can simply "cheat" the system a little. Borrowing a line of code from events():

```
elseif proom==4 then
 . . .
 . . .
 elseif dsel==3 then
  vsub[4][3]=0
  vsub[5][5]=0
  . . .
  s[5].b[5]={"thinking that you may have missed something, you decide to check out the room on the left one more time, walking in slowly and carefully.","",}	
  proom=5
 end
. . .
```

As we can see, during Room 4 Choice 3, the event includes resetting that same room, as well as a secondary room that also enables movement, to be zero again. Thus, when we want to move rooms again, using that same choice will allow the player to move again. In the event that we want to enable new dialogue, we can now change the dialogue appropriately as well. Thus, this limitation of "events can only occur in incomplete rooms" is no longer a limitation, as we can simply fix it. I'll discuss this further in the events() page of the wiki, but this completes what is necessary to know about events() to better understand dial().