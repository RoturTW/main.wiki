## What is a rotur designation

Rotur designations are a small 3 letter string at the start of a username and it required for any Rotur client to communicate with you

## Why use a designation?

So that clients can tell from the username what system a user is using.

## Add your designations list here

Just put in a github issue to say to add it and ill put it below, please dont use a designation that already exists as it could break things

## What can I do with designations?

Using the sample project, (found [here](https://raw.githubusercontent.com/RoturTW/main/main/Implementations/SCRATCH/Rotur_Example_Project.sb3)) you can do a couple cool things using designations

## Blocks that let you do cool stuff with designations

Find all users connected on a specific designation

![Screenshot 2024-06-30 at 10 31 11](https://github.com/RoturTW/main/assets/92952823/678f7061-4a6b-488b-82d1-f0507dfb5adb)

---

Find if a user is connected with a specific designation

![Screenshot 2024-06-30 at 10 33 15](https://github.com/RoturTW/main/assets/92952823/f8fca373-af8e-4df1-a919-531f30f46b18)

---

Find if a user is connected without needing a designation

![Screenshot 2024-06-30 at 10 33 39](https://github.com/RoturTW/main/assets/92952823/6149dfc5-c79f-4b68-aada-2b6de0fbd8fd)

---

## What is the format for a username?

[designation]-[username]

Example:

if i logged into originOS with the username Mist i might end up with the connection id of:

```
ori-Mist§afRs36sew
```
This is because the origin username system gives each client a unique string after their name, so that multiple logins of the same user can all be handled individually

## Designations list
# Implemented Into System Now:

- `sys` - This is reserved for servers and systems

- `rtr` - The designation used for rotur projects, such as the example project

- `ori` - [originOS](https://origin.mistium.com)

# Partially supported:

- `crl` - [Constellinux](https://github.com/ThatBeaverDev/Constellinux)

- `nov` - [novaOS](https://adthoughtsglobal.github.io/Nova-OS/)

# Not Implemented Into System Yet:

- `ove` - [OliveOS (formerly NothingOS)](https://github.com/JustN00ne/NothingOS)

- `flf` - [flufiOS](https://github.com/ThePandaDever/Flufi-OS)