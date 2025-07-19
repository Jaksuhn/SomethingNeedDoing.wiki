# How to use "X" function
This is kinda just a place for us to write guides to help each other with common questions. Some might be simple, some might be more complicated. But hopefully this serves as a general place for us to figure out how shit works.

## How to read node text
<details> <summary><strong>Click me for details!</strong></summary>

- Open a Ui Debugger  
  - This can be done by a couple of different methods, but I'm just going to suggest using the build in one from dalamud.    
  - Type in the command `/xldata` -> Go to the "Addon Inspector" tab on the left.   
  - `Addon Inspector v2 (Testing)` is also good to use/acceptable  
- Find the Ui element that you're looking for (In my case, I was testing it with Island Sanc since updating that shit rn >.>  
- Find the dropdown Res Node  
- Follow the chain down to the text that you're trying to grab until you eventually find the text that you're looking for.   
- Either type down, or do the smart way of just clicking Text in the GetAddon->GetNode() part of the very useful lua functions to copy it (this is a good feature, please use it)  
- Fix it up to make sure the first line has the AddonName properly in " " and the set of numbers are all in the ( )  
profit  
<img width="1035" height="1128" alt="image" src="https://github.com/user-attachments/assets/f612cd03-263a-411f-8feb-07d68ff691f8" />
<img width="876" height="267" alt="image" src="https://github.com/user-attachments/assets/e7ae88f0-b531-470b-bf1e-02c49fd792f4" />
</details>
