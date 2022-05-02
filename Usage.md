## The main menu
Type the **malias** command to open the main menu that will print every possible operations (add, list, delete, help, quit) followed by a short description.
<br>
From there, just type the name (or simply the first letter) of the operation you want to perform.

## The add operation
The add operation allows you to add a new alias. It will ask for the **alias name** and the **command** you want to associate your alias with.
<br>
For instance, in the alias **ll='ls -l'**, **ll** would be the **alias name** and **ls -l** would be the **command**.
<br>
After filling in the requested information and giving the confirmation to proceed, the new alias will automatically be added to your .bashrc file (after being backuped).
<br>
Malias will then look for potential errors and apply the new alias or restore the .bashrc's backup (in case there's errors).

## The list operation
The list operation prints the list of your current aliases.

## The delete operation
The delete operation allows you to delete an alias. It will print the list of your current aliases with a **unique number** in front of each aliases (like the **list** function does).
<br>
You must then type the number associated to the alias you want to delete and give the confirmation to proceed.
<br>
Once done, the selected alias will automatically be removed from your .bashrc file (after being backuped).
<br>
Malias will then look for potential errors and apply the deletion or restore the .bashrc's backup (in case there's errors).