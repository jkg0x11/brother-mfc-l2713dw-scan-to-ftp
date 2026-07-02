# Brother MFC-L2713DW Scan to FTP Unlock via Maintenance Mode 74

This documents a confirmed working way to expose the Scan to FTP profile page on a Brother MFC-L2713DW by changing the machine's maintenance-mode spec code.

Tested on:

- Model: Brother MFC-L2713DW
- Region: Australia
- Original spec code: `0606`
- Firmware shown in maintenance export: `V`
- Result: `Scan -> Scan to FTP Profile` appeared in the web UI after switching to `0A40`

## Important Warning

This is not an official Brother-supported setting. Maintenance function `74` changes the machine's country/region/model behaviour bundle. It can reset settings and can temporarily remove features if you choose the wrong code.

Before changing anything, write down your original code. For this tested Australian MFC-L2713DW, the original code was:

```text
0606
```

That code restored the machine to its original Australian MFC-L2713DW behaviour.

## What Worked

Changing the spec code from:

```text
0606
```

to:

```text
0A40
```

enabled the `Scan -> Scan to FTP Profile` page in the printer's web UI.

The service manual table lists:

- `0606` as MFC-L2713DW Australia
- `0A40` as MFC-L2715DW Asia/Singapore

Brother's online documentation lists Scan to FTP support for MFC-L2715DW-class models, but not MFC-L2713DW.

## What Not To Use

Do not use:

```text
0340
```

That code corresponds to a non-wireless MFC-L2715D-style configuration. On the tested MFC-L2713DW, it made the Wi-Fi light turn off and removed the Wi-Fi menu.

It was recoverable by changing the code again, but it is the wrong target if you need Wi-Fi.

## Entering Maintenance Mode

From the printer panel:

1. Press `Menu`.
2. Press `Start`.
3. Press the `Up` arrow four times.
4. The LCD should show `MAINTENANCE`.

## Reading the Current Code

1. From `MAINTENANCE`, press `7`, then `4`.
2. The current four-character spec code appears.
3. Write it down before changing anything.

## Entering the Working Code

To enter:

```text
0A40
```

use:

1. `0`
2. Hold `#` and press `1` to enter `A`
3. `4`
4. `0`

On the tested unit, simply pressing `#` then `1` did not work; it entered `1`. Holding `#` while pressing the number was required.

Before saving, confirm the screen shows exactly:

```text
0A40
```

Then:

1. Press `Start` / `Mono Start`.
2. The display should show `PARAMETER INIT`.
3. It should return to `MAINTENANCE`.
4. Enter `99` to reboot.

## After Reboot

The network settings may be reset. Reconnect Wi-Fi if needed.

Then open the printer's web UI in a browser:

```text
http://<printer-ip>
```

Look under:

```text
Scan -> Scan to FTP Profile
```

Configure a profile for FTP and then test from the printer panel.

## Side Effects Observed

After switching to `0A40`, the tested printer still reported itself as `Brother MFC-L2713DW` in the maintenance CSV export. The maintenance export was byte-for-byte identical before and after the change.

One behaviour changed: the panel default mode appeared to favour Fax instead of Copy. This can usually be softened via:

```text
Menu -> General Setup -> Mode Timer
```

Set Mode Timer to `Off` if you want the printer to stay in the last-used mode.

## Recovery

If something goes wrong, re-enter maintenance mode and set function `74` back to your original code.

For the tested Australian MFC-L2713DW:

```text
0606
```

Then press `Start` / `Mono Start`, wait for `PARAMETER INIT`, and enter `99` to reboot.

## References

- Brother service manual table for this model family: https://www.manualslib.com/manual/1582425/Brother-Dcp-7090.html?page=321 and https://www.manualslib.com/manual/1582425/Brother-Dcp-7090.html?page=322
- Brother Scan to FTP setup documentation: https://support.brother.com/g/s/id/htmldoc/mfc/cv_mfcl2750dw/asoce/html/GUID-7EA67390-7BD6-4943-AF55-5E9E5343353B_54.html
- Brother Scan to FTP supported-model page that omits MFC-L2713DW but includes MFC-L2715DW: https://support.brother.com/g/s/id/htmldoc/mfc/cv_mfcl2750dw/asoce/html/GUID-7419FF05-85B0-4691-B9D7-BF09A01FAB6D_53.html
