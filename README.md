# metadata-hackvisor-walkthrough

This repo contains my digital forensics walkthrough for the **Metadata** lab under the **Steganography** module on **Hackviser**, focusing on inspecting and extracting hidden EXIF/IFD0 metadata tags using **ExifTool** in WSL (Ubuntu).

## Metadata

### Scenario:
Metadata may contain important data about the file.

This lab requires a detailed analysis of the metadata of an image file.

To complete the lab, you need to find the image description by looking at the metadata of the file.

Download the lab archive and extract it using the provided credentials:
- **Archive Password (`PASS`):** `hackviser`
- **File MD5 Hash:** `07f57182ccd4eb2e688d9cc7d41a796e`
- **Target File:** `metadata.jpg` (`650 kB`)
- **Tool Used:** `ExifTool` (`v13.50`)

---

## Environment Setup

Before inspecting the image, I launched WSL (Ubuntu) from Windows PowerShell so I could run Linux-native forensics utilities:

```powershell
wsl
```

![Launching WSL from PowerShell](./launch%20wsl.png)

Next, I updated the package repositories and installed `libimage-exiftool-perl` to set up ExifTool:

```bash
sudo apt update && sudo apt install -y libimage-exiftool-perl
```

![Installing ExifTool in WSL](./exiftool%20update.png)

To confirm the installation worked properly, I verified the installed version:

```bash
exiftool -ver
```

![Verifying ExifTool version 13.50](./exiftool%20version.png)

---

## Answer the questions below

### Question 1
**What is the description of the image?**

The first step was to navigate into the extracted lab directory and verify that `metadata.jpg` was present using `ls -lah`:

```bash
cd "/mnt/d/ecdfp/session2.Lab/metadata lab/metadata" && ls -lah
```

![Navigating to the lab directory and listing metadata.jpg](./lab%20directory.png)

#### Inspecting All Metadata Fields
Next, I ran `exiftool` against `metadata.jpg`. Since challenge authors often store clues or flags inside custom, duplicate, or non-standard metadata tags, I used `-a` (allow duplicate tags), `-u` (extract unknown tags), and `-g1` (group output by metadata category) to keep the results clean and complete:

```bash
exiftool -a -u -g1 metadata.jpg
```

![ExifTool output showing Image Description KingArthur](./05-extract-metadata.png)

#### What it does:
This command parses every embedded metadata header inside `metadata.jpg` and organizes the tags into readable categories (`System`, `File`, `JFIF`, and `IFD0`). Looking under the **`---- IFD0 ----`** section revealed the `Image Description` tag directly:

```text
---- IFD0 ----
Image Description               : KingArthur
```

Here is our answer: **`KingArthur`**
