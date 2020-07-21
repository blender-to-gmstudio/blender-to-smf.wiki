# SMF General
A couple of general things about the SMF format.
## Dual Quaternions
SMF stores dual quaternions (referred to as DQs from here on) in an array of 8 elements.

```dq = [xr, yr, zr, wr, xd, yd, zd, wd];```

```identity = [0, 0, 0, 1, 0, 0, 0, 0];```
