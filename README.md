# AUTOCOPY

This tool is meant for adding a copyright line on top of files. Usually,
in C/C++ files.

I find this task to be very repetitive and error prone. Because the copy
line can have a typo on a single file, and then I have to look around in
every file to find a typo that I don't even know exists.

Before using the tool, setup your config file with the following line:

```bash
autocopy -c <year> <full_name> <email> <format>
```

On further versions, I'll make it so in the first use, it configures by itself.

A config file will be created in your home directory after the first use,
which you can check out with:

```bash
cat ~/.configurerc
```

If you want to use the tool as any other unix tool, add it do your user
binary directory:

```bash
sudo cp autocopy /usr/local/bin/autocopy
```

To get a better grasp on what you can do with the tool, utilize the
``` --help ``` option:

```bash
autocopy --help
```

## Available Formats

```cpp
default : // Copyright (C) %YEAR% %NAME% <%EMAIL%>
```

```cpp
mit     : // Copyright (C) %YEAR% %NAME%. All rights reserved.
          // Licensed under the MIT license.
```
