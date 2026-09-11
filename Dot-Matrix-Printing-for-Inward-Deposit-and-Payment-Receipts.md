# Dot-Matrix Printing for Inward Deposit & Payment Receipts

Coop and other sites print inward **deposit** and **payment** receipts on 5×5
continuous stationery using an **Epson LQ-310** impact printer. The normal
browser print path rasterises the page to a bitmap, which prints mushy and
unreadable on an impact head. This page explains the two print options added to
fix that and how to set up the client machine.

## The three print buttons

On the deposit / payment print-preview screen (and their reprint screens):

| Button | What it does | Use when |
|---|---|---|
| **Print** | The existing paper format (POS / 5×5 / A4 as configured). | Laser / inkjet / POS printers. |
| **Print (Dot-Matrix)** | A clean monospace receipt, printed through the normal browser dialog. | LQ-310 with the ESC/P driver set to a native font (see below). Try this first. |
| **Print (Raw Text)** | Downloads a `.prn` file of the receipt as raw text. A small agent on the PC sends it straight to the printer, bypassing the driver. | If **Print (Dot-Matrix)** is still not crisp enough. Matches how standalone billing apps print. |

## Track A — Print (Dot-Matrix): printer & Chrome settings

1. Install the printer with the **Epson LQ-310 ESC/P2** driver (Windows "Add
   Printer" → Epson → LQ-310). Do not use a generic / text-only driver here.
2. **Printer Properties → Printing Preferences → Advanced**:
   - Print Quality = **Draft** or **LQ (Near Letter Quality)** — not "Photo" / "Best".
   - **"Print Text as Graphics" = OFF** (label varies: "Send TrueType as Bitmap =
     No", "Print Mode = Native", "Graphics = Draft").
   - Paper size = custom **5 in × 5 in** (or your form's real length).
   - Paper source = **Tractor / Continuous**.
3. In the **Chrome print dialog** for this printer:
   - Margins = **None**
   - Scale = **100 / Default**
   - **Headers and footers = OFF**
   - **Background graphics = OFF**
   - Set it as the default destination and click **Save**.
4. If the receipt prints over your pre-printed letterhead, set the ConfigOption
   **`Inward Dot Matrix Receipt Preprinted Stationery` = true** (per department)
   and tune **`Inward Dot Matrix Receipt Top Margin Lines`** (default 8) until the
   body clears the pre-printed logo.

## Track B — Print (Raw Text): client-machine setup

The `.prn` file must reach the LQ-310 as **raw bytes**. Pick one option.

### Option 1 — Manual (quick test, no automation)

1. Share the printer (share name e.g. `LQ310`) or note its LPT port.
2. After clicking **Print (Raw Text)**, from a Command Prompt:
   ```
   copy /b "%USERPROFILE%\Downloads\inward-deposit-123.prn" \\localhost\LQ310
   ```
   (or `... \\.\LPT1`). It prints immediately, crisp, with no driver
   rasterisation. Use this to confirm quality before setting up the agent.

### Option 2 — Watched-folder agent (recommended for daily use)

1. Copy `raw-text-print-agent.ps1` (from the repo,
   `developer_docs/printing/raw-text-print-agent.ps1`) to `C:\hmis-print\`.
2. Edit the three settings at the top: `$WatchFolder`, `$PrinterPath`
   (`\\localhost\LQ310` or `\\.\LPT1`), `$FileGlob`.
3. In **Chrome → Settings → Downloads**: set **Location** to `C:\hmis-print\`
   and turn **OFF** "Ask where to save each file".
4. **Task Scheduler → Create Task**:
   - General: "Run whether user is logged on or not" is *not* needed — use
     "Run only when user is logged on".
   - Triggers: **At log on** (of the cashier user).
   - Actions: Start a program —
     `powershell.exe`
     arguments:
     `-NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File "C:\hmis-print\raw-text-print-agent.ps1"`
5. Log off / on. Now **Print (Raw Text)** → file lands in `C:\hmis-print\` →
   agent prints it → file is deleted. Fully hands-off.

### Task Scheduler needs admin rights you don't have

Some cashier PCs won't let a standard account create a Task Scheduler entry. Use a per-user Startup folder launcher instead, no admin rights required anywhere in this path.

Step 1: Save a one-line VBScript as `C:\hmis-print\start-agent-hidden.vbs` that runs `powershell.exe -NoProfile -ExecutionPolicy Bypass -File` against `C:\hmis-print\raw-text-print-agent.ps1` with a hidden window style, using `WScript.Shell.Run` with its last argument set to `0` for hidden and `False` for not waiting.

Step 2: Copy that `.vbs` file into the current user's Startup folder at `C:\Users\<you>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\`.

Step 3: Log off and back on, or double-click `start-agent-hidden.vbs` to start it immediately without waiting for the next log-on. Windows will now launch the agent silently and hidden every time this user logs in, the same end result as the Task Scheduler route in step 4 above, without needing elevation.



## Troubleshooting

| Symptom | Fix |
|---|---|
| Control codes (`←@`, `←x`) printed literally on the page | The transport is stripping / re-encoding 8-bit bytes. Set ConfigOption **`Inward Raw Text Receipt Emit ESC/P Codes` = false** for pure ASCII. |
| Nothing prints, no error | Printer share name / LPT path wrong in the script. Test with the Option 1 `copy /b` command first. |
| `copy /b` fails with "Access is denied" even though the printer is browsable | The account lacks file-share permission on the print queue. Point `$PrinterPath` at the printer's installed connection name instead (Settings > Printers & scanners, e.g. `Deposit on 192.168.x.x`) so the agent sends bytes via the Windows Print Spooler API rather than a raw SMB copy. |
| Prints half the receipt then ejects the whole form | Form length in the driver ≠ your stationery. Set the custom paper size to the real form length; the raw path emits one form-feed at the end. |
| Two copies of the receipt on screen | The dot-matrix preview is meant to be hidden until you print. If it shows, the `Inward Payment Bill Dot Matrix Paper` config is on — that is expected (it makes the monospace receipt the default preview). |
| Body still overlaps pre-printed header | Increase `Inward Dot Matrix Receipt Top Margin Lines` (Dot-Matrix button) or `Inward Raw Text Receipt Top Margin Lines` (Raw Text button). |

## ConfigOption reference

| Key | Type | Default | Scope | Effect |
|---|---|---|---|---|
| `Inward Payment Bill Dot Matrix Paper` | bool | false | global/dept | Makes the monospace receipt the default on-screen preview + plain Print target. |
| `Inward Dot Matrix Receipt Preprinted Stationery` | bool | false | dept-first | Suppress the app's text header; drop the body below pre-printed letterhead. |
| `Inward Dot Matrix Receipt Top Margin Lines` | int | 8 | dept-first | Blank leading lines when the above is true. |
| `Print Barcode on Inward Dot Matrix Receipt` | bool | false | global/dept | Include the (bitmap) barcode. Off for LQ. |
| `Inward Raw Text Receipt Preprinted Stationery` | bool | false | dept-first | Same as its Dot-Matrix twin, for the Raw Text file. |
| `Inward Raw Text Receipt Top Margin Lines` | int | 8 | dept-first | Blank leading lines in the Raw Text file. |
| `Inward Raw Text Receipt Emit ESC/P Codes` | bool | true | global/dept | Wrap the file in ESC/P init + form-feed. Turn off if the transport mangles control bytes. |
