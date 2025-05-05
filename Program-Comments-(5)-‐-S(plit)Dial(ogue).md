# S(plit)Dial(ogue)

SDial, or SplitDialogue, is the function that I use to make the program into a "typewriter" of sorts. With how Pico8 handles strings and the print function, any string I put in will simply run off the page normally with everything displayed at once. Of course, putting the "\n" character into a string will make it break line as I wish, but putting it in each time is a great waste of effort. Instead, I decided that I wanted to use a program that would fulfill exactly three needs of mine, and one that would be used as a catchall for each string in my program.

The first need would be simply the ability to automatically handle placing the "\n" characters at the end of a "line" and create proper paragraphs that would be displayed correctly without fear of any words going off screen, thus being unreadable.

The second need would be the ability to handle placing the "\n" character wisely. If it would place it in the middle of a word, then I would prefer that the "\n" would be moved earlier into the sentence to move the next word down appropriately. I would also prefer to place it before it attempts to read that particular point in the string, as it would look rather pathetic if part of a word displays at the end of the line, and then quickly jumps down to display at the start of the next line like a shoddy romhack.

Finally, the third need would be the ability to handle "complicated" strings, ones where I would wish to place two linebreaks in a row in the middle of a sentence, to create a new paragraph in the middle of a string, similar in appearance to how these three needs are displayed as three separate sentences rather than one paragraph.

With that said, I would like to bring attention to how this program handles this need.

## Variables

### S(tring)

S represents the String that is being input into the program each time it's called. This program is called every time a new line of dialogue appears, it doesn't simply change all the dialogue at once due to the fact that the dialogue throughout the game changes often. I've shortened this variable, and all others as much as I can, to try and save space with the character limit of pico8 in mind. In previous builds, this was called "Input" instead, though due to the fact that I is already being used within the program, I've changed it to S accordingly.

***

### SetL(ength) and L(ength)

Pico8 is 128px x 128px, and each letter is effectively 4 pixels across with the space at the end in mind. Thus, we have a method to tell the program when we should be adding a breakline. In theory, after 31 characters, or 124 pixels, we should be at the absolute limit of what can appear on screen, especially as we're adjusting the display for our print to be over to the right a few extra pixels. With that said, these two variables act as our effective upper limit for a sentence. The default for these sentences is 31, to represent this limitation, and that after 31 characters we should always attempt to end the line, though due to certain needs we've made it possible to adjust, as it can be seen below: 

```
estr="                               "
if d then
 setl=d
 estr=sub(estr,1,d)
else
 setl=31
end
l=setl
```

We have a purpose for having this in these variables. Due to our second need, we may not always have our sentences in multiples of 31 (or requested amount of) characters. Instead, it's much more likely that it'll be less than 31. As such, SetL represents our default limit, what we should always consider as the upper limit of a sentence, while L is created to give us a running total of how far we are in the sentence so we can accurately display the next line. This will be explained properly in the program section. In the event that we're not using 31 characters, then we also adjust our empty string to be the proper size.

***

### E(mpty)Str(ing)

This particular variable has given me much to think about. To describe it bluntly, this variable is a string that holds exactly 31 empty characters. As such, it is a very rudimentary solution to the way that I want to insert white space later in the program. I've given it some thought, and I would greatly prefer to not require a string that takes so much empty space, but the solutions I have found have costed far more in token and character space than it would be worth to replace this. As such, I've elected to keep it this way for now despite these flaws. 

When testing, one method that we can do to try and test for issues with our typewriter is to instead display it as periods instead of empty spaces to understand if our program is experiencing a bug. With that said: This particular string will be concatenated constantly throughout our string to "fill out" an empty line. We always want to breakline after 31 characters, so if we're in the middle of a word, we can simply insert spaces before the word starts to force it to the next line. We will always be able to use EStr for this purpose as it's the size of a line exactly, and we can calculate exactly how many characters of EStr we need to use thanks to our program. Further comments involving this will be saved for the actual function's explanation.0

* E(mpty)S(tringS)ize

A variable that we consider a child of EStr, this only exists to document how many characters of EStr we wish to concatenate onto the line. 

***

### I

I represents how many times we intend to break the line. Thirteen times is our absolute limit, simply from the fact that after thirteen separate lines, we've completely run out of space, and any further lines will invade the Choice UI, and became illegible. As such, we should never need to insert more than thirteen "\n" characters for this reason, and we know this is our absolute limit.

***

### J

J represents where we are in the current line. We only check in sets of 31 characters, and we have a need to know what's going on in that line. Thus, we check each character in the line once for a certain variable. That variable is...

***

### ⬇️

A "variable" in theme alone, this character serves to fulfill our first priority. This goal is to look at the line and check if we want to end the sentence early. The DownArrow emoji represents this in our program for this purpose. It is perfect for our needs, as we can write it at a moment's notice by pressing Shift+D, and it counts as exactly one character. We use J to check if this character exists in the line we're checking. If it doesn't exist, then this first part of the program does nothing.

## Function - Artificial Linebreaks

Our first priority is to use the last three variables, I, J, and ⬇️ to see if we've marked this particular sentence to end early and split the dialogue.

```
if sub(s,j+setl*i,j+setl*i)=="⬇️" then
```

This particular check serves this purpose exactly as we need, as with the combination of variables, we can check the exact sentence we're on, and every word in that sentence. While later in the program, there could be the concern that our number could be off, we use emptystr to ensure we're always in multiples of thirty-one and that any words moved up won't be skipped.

```
if j>setl-1 then
 for k=1,l-j do
  if sub(s,l-k,l-k)==" " then
   esize=k
   break
  end
 end
else
 esize=j
end
```

Our program doesn't really approve us having the ⬇️ near the end of the sentence, as it can cause oddities that ultimately result in the following paragraph looking incorrect. Thus, we use this as a check to see if we're at risk of oddness occuring in the sentence if we do see a ⬇️. If it's at the end of the sentence, then we adjust the estrs as necessary. Otherwise, it defaults to simply be wherever we found it.

```
s=sub(s,1,j+(setl*i)-1)..sub(estr,esize).."\n"..sub(s,j+(setl*i)+1)
```

Now that we know *where* exactly the ⬇️ is, we know exactly how to deal with it. Using the inbuilt substring function, and the ability to concatenate with the ".." characters, we can effectively rewrite the entire string. For this, we give it the following instructions.

* sub(s,1,j+(setl*i)-1) : Everything __before__ ⬇️

* sub(estr,esize) : Empty Spaces to fill out the rest of the line we're on, so we end at the thirty one needed characters.

* "\n" : Force a second linebreak.

* sub(s,j+(setl*i)+1) : Everything __after__ ⬇️

Thus, say if we had the line:

```
SDial("Hello⬇️World")
``` 

It would instead display as:

```
Hello
World
```

With that, we've used ⬇️ to it's fullest capabilities, created new lines, and have completely erased it after it served its purpose so it won't do so again. This completes the Artificial Linebreak section of the function.

## Function - Natural Linebreaks

Now that we've handled our exceptions first, let's discuss the normal use case for this function.

```
if sub(s,l-1,l-1)!=" " then
 for j=1,ceil(setl/2) do
  if sub(s,l-j,l-j)==" " then
   s=sub(s,1,l-j-1)..sub(estr,#estr-j+2)..sub(s,l-j)
   break
  end
 end
end
```

Effectively: Our first priority is to see if the "end of the line", character 30, is empty. If it is, awesome we can skip the rest of this code as it's irrelevant. If it isn't, then we want to see exactly how much we should adjust the line so we can avoid cutting off a word mid sentence. Using J again, we check to see how much we need to adjust it. Our upper limit with ciel(setl/2) exists to simply ensure that we aren't doing anything improper, and that we're not trying to cut off a word and breakline over a non-issue.

Similar to before, once we locate the issue point, we use sub to concatenate our string, to split it into "before linebreak", the whitespace we're inserting to get to 31, and finally what comes after. We also utilize break to ensure we don't keep checking for more empty spaces, as it'd just cause more headaches.

```
s=sub(s,1,l-1).."\n"..sub(s,l)		
l+=setl

```

Finally, we have our last condition. At the end, we always want to add a new line to move to the next line. When I discussed during the "artificial linebreak" section about the "\n" there being the second linebreak, this was in reference to this one. No matter what happens in the program, this linebreak will always occur, as we always want to ensure that at the end of the line, we're properly moving to the next. The previous section simply exists to ensure that we properly put in the space to make this easier.

We also update L to note that we're now in the next line. Of course, we could simply replace L with (setL*I), but over the course of the program, it's slightly more efficient to instead write it like this with character space in mind, though less efficient in token space.

With that, we return S which we've properly modified, and allow the program to finally take this completed string and display it on screen. These checks run each time we change rooms, and even when we re-enter rooms we've already seen, as we don't overwrite the original string values in our S(tory).

This function clocks out at 197 tokens at present, and just under 600 characters, so I'd argue this has been quite efficient, even with our 31 character emptystr and various exception management check inside.