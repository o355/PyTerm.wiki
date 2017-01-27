I'm opening up the opportunity to make programs for PyTerm. However, they will need to be in the "PyTerm standardized form" as a program. Here's the basics to making a program.

**Quick note: This document is based off of PyTerm 2's API scheme. For PyTerm 1 applications, please follow the other page elsewhere.**

**This page is incomplete. There's A LOT to type here.**

# API Requirements

PyTerm has a few main requirements for making your own program.

## Mandatory variables

When making your own program, you'll need a few mandatory variables.

### The Slug Name
The first is your program name, in a shortened, "slug" like format.

If my program was called "Super Amazing Game 2", I'd make the slug-like name `superamazinggame2`. Long names like such aren't ideal, but are acceptable, at the least. This slug-like name: `sag2` would be much more acceptable, as it's shorter.

### The Version Variable
Second, is your program's version number, as a global variable. All version variables end up always looking like such:
`slugname_ver = "versionnumber"`

Confused? It's okay. Let's say I have a program called "Weather Machine", with the slug `weathermachine`, and it's on version 2.1. My global version variable for such would be:
`weathermachine_ver = "2.1"`

If my version number was instead something like `20170101`, the global variable would be:
`weathermachine_ver = "20170101"`

It's important to know that when your program is launched, the mandatory header will pose the version number defined in your global variable as:
`Launching program: Your Program Name (version versionnumberhere)`

In Weather Machine's case, with the 20170101 version, it'll look like this:
`Launching program: Weather Machine (version 20170101`



## The header and the footer

Based off of the names of HTML's header and footer, these lines of c

## External program calls

Any program that has more than 10 lines of code (excluding headers/footers) must be in an external program. A program like this one:

```
HEADER > print("Launching program: Shutdown PyTerm (version " + shutdown_ver + ")")
HEADER > print("")
         print("Shutting down...")
         cmd = ""
         sys.exit()
```
Is OK to not have it called externally, as it's only a few lines of code. However, larger programs MUST be called externally.

When it comes to your file structure, your program will have a place in the "assets" folder. If my program name was "testtest", my own folder for that program would be `assets//testtest`.

When calling programs externally, your program should end up looking a lot like this:
```
HEADER >       print("Launching program: Setup PyTerm (version " + setup_ver + ")")
HEADER >       print("")
EXTERNAL CALL> exec(open("assets//essential//setup.py").read())
FOOTER >       continue
```


 