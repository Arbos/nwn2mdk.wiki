# What is a multipart placeable?

In NWN2, a placeable can be made of several parts. One part must be the **main part** and the other parts are the **attached parts**. Each part is stored in his own MDB file. The attached parts must be named same as the main part followed by an underscore and a two digit number that starts with **01** for the first attached part. For example, the placeable **Chest (01 Medium)** is composed of the following parts:

- **Main part**: PLC_ML_CHESTM01.MDB
- **Attached part**: PLC_ML_CHESTM01_01.MDB

# Why we need multipart placeables?

We need multipart placeables in order to apply a different animation curve to each part. For example, the main part of a chest and the attached part have different animations when opening or closing. The main part is always idle while the attached part isn't.

# Converting animated multipart placeable from NWN2 to FBX

**TO BE DONE**

# Converting animated multipart placeable from FBX to NWN2

**TO BE DONE**