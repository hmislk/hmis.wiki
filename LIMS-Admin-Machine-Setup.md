# Machine Setup

A **machine** (or analyzer) record in the LIMS represents a physical laboratory instrument. Each machine record stores the instrument's name, the analyzer model (used by the middleware to send and receive messages in the correct format), and the department it belongs to. Machine records must be created before investigation items can be mapped for automation.

---

## Accessing Machine Management

Go to **Administration → Manage Lab Services → Manage Analyzers tab → Analyzers** (or **Administration → Manage Lab Services → Manage Analyzers tab → Analyzers**).

The screen lists all machines currently registered in the system.

---

## Adding a New Machine

1. Click **Add Machine**.
2. Fill in the following fields:

| Field | Description |
|---|---|
| **Name** | A descriptive name for this instrument (e.g., "Sysmex XS-500i — Haematology", "Dimension EXL — Chemistry") — include the department so staff can distinguish instruments of the same model |
| **Short Name / Code** | Abbreviated identifier (e.g., "SYS1", "DIM-CHEM") |
| **Analyzer** | Select the analyzer model from the dropdown. This tells the middleware which message format to use when communicating with this instrument. See the supported analyzer list below. |
| **Department** | The lab department or section where this instrument is located |
| **Institution** | The institution (hospital or lab branch) this machine belongs to |
| **Description** | Optional notes (e.g., serial number, installation date, vendor contact) |

3. Click **Save**.

---

## Supported Analyzer Models

The following analyzer models are supported in the LIMS. Select the matching model when creating the machine record:

### Haematology
| Model | Protocol |
|---|---|
| Sysmex XS Series (XS-500i, XS-800i, XS-1000i) | ASTM / HL7 |
| Mindray BC-5150 | HL7 |
| Swelab Lumi | HL7 |
| HumaCount 5D | HL7 |
| Celltac MEK | ASTM |

### Clinical Chemistry
| Model | Protocol |
|---|---|
| Dimension Clinical Chemistry System (ExL, RxL, Xpand) | ASTM |
| Gallery Indiko | HL7 |
| IndikoPlus | HL7 |
| SmartLyte Plus | HL7 |
| HumaStar 600 | HL7 |
| XL-200 | HL7 |
| HumaLyte | ASTM |
| Selectra Pro XL | ASTM |

### Immunoassay / Specialty
| Model | Protocol |
|---|---|
| Maglumi X3 HL7 | HL7 OUL_R22 |
| Mindray CL-1000i | HL7 |
| BioRad D-10 (HbA1c) | ASTM |
| TOSOH AIA-360 | ASTM |
| BA 400 | HL7 |

> **Note:** If your analyzer model is not in this list, contact the HMIS support team. Any analyzer that provides an interfacing manual (HL7 or ASTM) can be integrated.

---

## After Creating a Machine

Once a machine is created:

1. Map investigation items to this machine. For each parameter the analyzer reports, open the investigation item and set **Data Entry Method = Automated** and **Machine = [this machine]**. See [Analyzer Automation Mapping](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Analyzer-Automation).
2. Configure the middleware to connect to this machine's IP address and port. See [Analyzer Middleware](https://github.com/hmislk/hmis/wiki/LIMS-Analyser-Middleware).

---

## Editing or Retiring a Machine

- To **edit**: open the machine record and update the fields. Changes apply to future results; historical data is not affected.
- To **retire**: mark the machine as inactive. Investigation items linked to this machine will stop receiving automated results. Manually re-link each affected item to a replacement machine.

---

[Back to LIMS Administration](https://github.com/hmislk/hmis/wiki/LIMS-Administration)
