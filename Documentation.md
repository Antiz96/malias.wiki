## SYNOPSIS
malias [OPTION]

## DESCRIPTION
An alias manager that allows you to easily add, delete or list your bash aliases in your ".bashrc" file by automating and securing every steps for you.

## OPTIONS
### -m, --menu
Open the main menu which allows you to choose what operation to perform.
<br>
You  can  either type **add** (**a** for short) to add a new alias, **list** (**l** for short) to list your current aliases, **delete** (**d** for short) to delete an alias, **help** (**h** for short) to print this man page or **quit** (**q** for short) to quit Malias.
<br>
This is the default if no option is passed.

### -a, --add
Launch the "add" operation which allows you to add a new alias.

### -l, --list
Launch the "list" operation which prints the list of your current aliases.

### -d, --delete
Launch the "delete" operation which allows you to delete an alias.

### -v, --version
Print the current version.

### -h, --help
Print the help.

## EXIT STATUS
### 0
if OK

### 1
if problems (user didn't gave confirmation to proceed with the adding/deletion, a problem happened during the backup/restore process of the .bashrc file, the added alias is incorrect, ...)