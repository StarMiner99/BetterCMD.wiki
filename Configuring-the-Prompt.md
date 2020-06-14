# Configuring the Prompt
[Colors](#Colors)


[Special Characters](#Special-Characters)


[Special Variables](#Special-Variables)

The Prompt is configured through the "CMDPrompt" Environment Variable.

It Defaults to:

`#14 BetterCMD #2 {user}@{hostname}-#13 {dirWin}#1 > `

Result:

`BetterCMD User@hostname-C:\Users\User> `
## Colors
Color Codes: [Colors](https://docs.microsoft.com/en-us/dotnet/api/system.consolecolor?view=netcore-3.1)
### Foreground Colors
Foreground Colors are defined using .NET 3.1 ConsoleColors prefixed by a #, followed by a Whitespace.

Example:

`#0 Black#12 Red#10 Green`

Result:

**(Black)Black (Red)Red (Green)Green**

Default Color is White.
***

### Background Colors
Background Colors are defined using .NET 3.1 ConsoleColors prefixed by a *, followed by a Whitespace.

Example:

`*0 Black Background*12 Red Background*10 Green Background`

Result:

**(Black bg)Black Background (Red bg)Red Background (Green bg)Green Background**



Default Background Color is Black.
***
## Special Characters
Some Characters are used for defining Colors or other things.

To use Those in your Prompt prefix them with a `~`.

To use `~` itself simply use `~~`.

***

## Special Variables
To use Special Variables surround the variable with {}.

Example:

`{dirWin}`

Result:

**C:\Users\WinUser**

***

### List of Special Variables

|  Variable  | Name              | Description                              |
|:----------:|-------------------|------------------------------------------|
|   {user}   | User Name         | The name of the current logged in user.  |
|  {dirWin}  | Directory Windows | The current directory in Windows style.  |
|  {dirLin}  | Directory Linux   | The current directory in Linux style.    |
| {hostname} | Hostname          | The Hostname of the computer.            |