# Operation Phantom Swipe
## Part 2 — Electronic Evidence Collection Simulation

---

## 2.1 Devices Seized

| Exhibit | Description | Seizure Location |
|---|---|---|
| **A** | ATM skimmer unit — card-slot overlay + pinhole camera + BT/GSM data module + onboard flash | ATM lobby, Branch 1, South Delhi |
| **B** | Suspect's Android phone — contains fraud app, SMS logs, chat logs, GPS cache | Suspect's residence, South Delhi |

Simulated data sets for each exhibit are provided in
`evidence/exhibit-A-skimmer/` and `evidence/exhibit-B-phone/`, representing
what a forensic acquisition would yield (raw dump, extracted logs,
configuration data, and a metadata log for photographic evidence).

---

## 2.2 Evidence Handling Procedure

**1. Isolation at point of seizure**
- Exhibit A (skimmer) was powered down and placed directly into a
  static-shielded evidence bag to prevent remote wipe or tampering.
- Exhibit B (phone) was placed in **airplane mode**, then into a
  Faraday bag, to sever it from network/cloud commands (remote wipe,
  encryption re-lock) before acquisition.

**2. Write-blocking**
- Prior to imaging, Exhibit A's onboard flash was connected only through a
  **hardware write-blocker** so the acquisition process cannot alter the
  source medium — any interaction is strictly read-only at the hardware
  level. This preserves the original data state and the integrity of
  subsequent hash verification.
- For Exhibit B, acquisition follows standard mobile-forensics practice:
  a validated forensic tool performs a logical/physical extraction over a
  cable connection using a **verified read-only interface mode**;
  no data is written back to the device during extraction.

**3. Imaging / extraction**
- Exhibit A: onboard flash dumped bit-for-bit to `skimmer_raw_dump.bin`;
  parsed capture records exported to `captured_tracks.csv`; device
  configuration and pairing metadata exported to `device_config.txt`.
- Exhibit B: application manifest/permissions extracted to
  `fraud_app_manifest.txt`; SMS database exported to
  `harvested_sms_log.json`; messaging app export to
  `courier_chat_log.txt`; location cache to `gps_coordinates.csv`.

**4. Hashing (integrity verification)**
- Immediately after acquisition, a **SHA-256 hash** was generated for every
  extracted file (see §2.4). This hash is recorded on the chain-of-custody
  form and in the exhibit log at the moment of acquisition.
- Hashes are re-verified at every subsequent access (transfer to analyst,
  copy to workstation, before report writing) — any mismatch would indicate
  the copy is no longer forensically sound and must be re-acquired from a
  verified source.
- Working copies only are analysed; the original media / first forensic
  image is never opened directly, to preserve an unaltered master copy for
  court production.

**5. Documentation**
- Every seizure, transfer, and access event is logged on the
  chain-of-custody form (§2.3), signed and timestamped, with no gaps in
  custody permitted.

---

## 2.3 Chain of Custody Form

**Case No.:** OPS-2026-014 — Operation Phantom Swipe
**Investigating Unit:** Cyber Crime Cell (simulated)

### Exhibit A

| Field | Detail |
|---|---|
| Exhibit ID | OPS-2026-014-A |
| Description | ATM skimmer unit (overlay, camera, BT/GSM module, flash storage) |
| Date/Time of Seizure | 18-Mar-2026, 18:40 IST |
| Location of Seizure | ATM lobby, Branch 1, South Delhi |
| Seized By | Investigating Officer (IO-1) |
| Witnesses (Panchas) | Panch Witness 1, Panch Witness 2 |
| Sealed/Bagged | Yes — tamper-evident bag, seal no. TE-00187 |
| Initial Hash (SHA-256, `skimmer_raw_dump.bin`) | `7ead02401a4bfa96dfd2122897d5f099bcf409be578c6e50702ee2aba62364b0` |

| Date/Time | Released By | Received By | Purpose | Signature |
|---|---|---|---|---|
| 18-Mar-2026 18:40 | Scene (Panch witnesses) | IO-1 | Seizure | ✍ |
| 19-Mar-2026 09:15 | IO-1 | Forensic Lab Custodian | Transport for imaging | ✍ |
| 19-Mar-2026 10:00 | Lab Custodian | Forensic Analyst-1 | Write-blocked imaging & hashing | ✍ |
| 19-Mar-2026 14:30 | Forensic Analyst-1 | Evidence Locker | Return to secure storage | ✍ |

### Exhibit B

| Field | Detail |
|---|---|
| Exhibit ID | OPS-2026-014-B |
| Description | Android phone (fraud app, SMS/chat/GPS data) |
| Date/Time of Seizure | 18-Mar-2026, 19:10 IST |
| Location of Seizure | Suspect's residence, South Delhi |
| Seized By | Investigating Officer (IO-1) |
| Witnesses (Panchas) | Panch Witness 1, Panch Witness 2 |
| Sealed/Bagged | Yes — Faraday bag, seal no. TE-00188 |
| Initial Hash (SHA-256, `harvested_sms_log.json`) | `8bd211cc30f8528e5b04a59a96f035cbb1d984164df092d868955765cbeb4bab` |

| Date/Time | Released By | Received By | Purpose | Signature |
|---|---|---|---|---|
| 18-Mar-2026 19:10 | Scene (Panch witnesses) | IO-1 | Seizure | ✍ |
| 19-Mar-2026 09:15 | IO-1 | Forensic Lab Custodian | Transport for extraction | ✍ |
| 19-Mar-2026 10:30 | Lab Custodian | Forensic Analyst-2 | Mobile extraction & hashing | ✍ |
| 19-Mar-2026 15:00 | Forensic Analyst-2 | Evidence Locker | Return to secure storage | ✍ |

---

## 2.4 SHA-256 Hash Values of Acquired Files

Full log: `evidence/hashes/sha256_hashlog.txt`. Summary below (**16 files
hashed** — exceeds the minimum of 5, and now includes the simulated
seizure/gallery photo files alongside the structured logs):

| File | Exhibit | SHA-256 |
|---|---|---|
| `captured_tracks.csv` | A | `bac7374ba9e8729951b4add3ac58a219eb136dd7dd88d87da362c5449903a581` |
| `device_config.txt` | A | `7ace5188fa8a8ca48c0473858d930a12f57e15a7e379c97fbca9693c80ab4ddb` |
| `photo_log.txt` | A | `f3600e7ce0834c01c3828aed274d66f7ced24cde7b5f6918b7b196290b2d6503` |
| `skimmer_raw_dump.bin` | A | `7ead02401a4bfa96dfd2122897d5f099bcf409be578c6e50702ee2aba62364b0` |
| `photos/IMG_A001.jpg` | A | `dab22a00145a7964d1939f1f9a1c8db0a194ee405a13e4f843281793f0bad21d` |
| `photos/IMG_A002.jpg` | A | `53d52ba62d87806e725eef7b5dbadd595d6b8fba50def0673375b1e7ce645348` |
| `photos/IMG_A004.jpg` | A | `89a89a526b78c62405cfe4025f81e74e7fb45edb67efce8595ae929232974c5e` |
| `photos/IMG_A006.jpg` | A | `2a6ea08f00e2262a7d206c31a573a9b106e4ae2318ae302ab8274da68ba2cd79` |
| `courier_chat_log.txt` | B | `227908d85ebf1c3d4c65fc676249d57da324e76112b08952b79ed9065e8c037e` |
| `fraud_app_manifest.txt` | B | `5be4c85b4b4b0049f64dd73f462e701c149d9d5dd4534aa785fa6c629c85324b` |
| `gallery_log.txt` | B | `b4881dbccb9b3987bc41dfa7354794abcd33c2d48f1638c6cad5c2c3aa32d246` |
| `gps_coordinates.csv` | B | `be72f2a98c09bafb64789088e31b2e8dba05be79db6346e9800107d774114fdb` |
| `harvested_sms_log.json` | B | `8bd211cc30f8528e5b04a59a96f035cbb1d984164df092d868955765cbeb4bab` |
| `gallery/IMG_2026-03-11_1.jpg` | B | `17883d079f8bcb2f339a12ae99bb7097e786a5f3f2f78f8809545223404932c7` |
| `gallery/IMG_2026-03-16_1.jpg` | B | `681d019220cf8b09c4e264129882107ef03ab82ad5ea8f6097b3b5e8dded337b` |
| `protected_evidence.zip` (still locked) | B | `bc7aff053eb0ea4f74c660c01bbd479c6fe4b8a3a7fab8675460b627346f11a1` |

The password-protected archive is hashed here **before** any crack attempt
(see Part 4, §4.1), so the pre-crack state is provably preserved
regardless of what the password-recovery process later reveals.

> Note on data authenticity: all card numbers, phone numbers, names,
> coordinates, and image content in the evidence files are **synthetically
> generated for this simulation** and do not correspond to real
> individuals, accounts, or devices. Evidence photos are abstract
> placeholder graphics explicitly labelled "EVIDENCE PHOTO — SIMULATED".

---

*Next: Part 3 — Electronic Media Search and Analysis (artefact extraction,
search strategy, evidence log).*
