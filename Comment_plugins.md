There are currently 2 comment plugins:
 + Nerd commenter by scrooloose
 + Vim surround by tpope


 # Nerd Commenter

 + `<leader>c<space>` ' c ' toggles if a line is commented or not


 # Vim Surround

 All Vim surround commands start with `cs`
 
 The most basic format is to tell Vim Surround what to swap, ie swap ')' with '{'
 The command for that would be `cs){` 
  + Keep in mind that brackets, parentheses, and mustaches all are direction sensitive for the replacement
   + Ie `cs(]` is different from `cs([` 
   + '(' adds a space ie ( stuff )
   + ')' Doesn't add a space ie (stuff)
   + 't' is for tags (ie html xml)
  + Also you can insert several things between '<', '>' ie `cs(<p>` which will replace '(' with "<p>"

  Use 'c' for swapping, 'd' for deleting, and 'y' for inserting
  
 ### Inserting
 `ys` inserts something with a selector so `ysiw)` puts '()" around the word, 'iw' is the selector that selects a word
 `yss` selects a line and will put the following char around it ie `yss[` will select the line and put '[]' around it
 `yssb` is a special case and will select a line and put '()' around it
 Selecting a section with visual mode and then using 'S' will put the text following it arround the selected text



 
 ( test )
 (test)
 ( test )
 <test>
 <test>
 <test>
 
