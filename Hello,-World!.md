Lets create our Hello, World game.

# Step 1: Get a Code editor
As PityBoy dosent comes with a code editor you'll need get one, some that i recommend are:

[VSCode](https://code.visualstudio.com/)
[Notepad++](https://notepad-plus-plus.org/downloads/)

I usually recommend VSCode cause of sumneko's lua server.

# Step 2: Setting up and Hello, World!

Open PityBoy Editor/Devkit, go to Select Project > Create New > Create a project name and the folder name > (OPTIONAL) Mark up the box > Select the project.

Now open your Code editor, open the folder of the project.

Before we countinue lets see what happens if we execute our folder now.
```bash
> PityBoy ./
./
cannot open ./code.lua: No such file or directory
```
It gave us a error cause we didnt create the main file.

Anyways create a file called 'code.lua', then write this code:
```lua
function code()
    log("hello, world")
    exit()
end
```
Now lets run it!
```bash
> PityBoy ./
./
hello, world
>
```
(this page is on testing lole)