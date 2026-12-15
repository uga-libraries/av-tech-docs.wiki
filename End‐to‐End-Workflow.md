## Intake & Record Creation
Interviews typically arrive on SD/microSD cards (from Zoom audio recorders or video cameras) along with a physical folder. This folder should contain the interviewee release form, interviewer agreement form, and any sticky notes noting required edits.

1. **Airtable Record:** The OH AV Technician (or project lead) creates the record. Ensure the restriction status is logged immediately. Input the interviewee name, location, date, and interviewer name. *(Adding the interviewer allows Airtable to auto-generate the title).*
2. **Priority:** Records default to `Normal` (processed chronologically). Project coordinators can flag them as `Expedited` to move them to the front of the queue.

## Ingest
[Reference the File Location Guide](https://github.com/uga-libraries/av-tech-docs/wiki/oral-history-file-locations)

Use rsync to ingest all raw audio and video files directly from the external storage device to the Digital Hub `russell` share: `/OHM/BMA-OHP/1-Accessions/`. 
*   Organize by the Russell ID. 
*   **Restricted:** If restricted, place inside the restricted accession directory and append the word "restricted" to the folder and all files. 

*Be sure to eject the external device before disconnecting it or removing the SD card.*

## Create Draft & Delivery

### Create Draft
Create a draft folder within `2-Drafts/`. Follow the [Editing Guide](https://github.com/uga-libraries/av-tech-docs/wiki/editing-oral-history-interviews) to trim, apply the hard limiter/normalization, and strip out destructive edits (FERPA content, full birthdates, requested cuts). 

*   **Video:** Create a Premiere Pro project in the draft folder. (Creating Adobe proxy files is highly recommended for speed).
*   **Audio:** Create an Audition multitrack session in the draft folder.

Export an `.mp4` draft for video, or a mono `.mp3` for audio. Save it to the draft folder (do not place it in `3-Access_Copies` yet).

### Send Draft (7-Day Review)
1. Upload the `.mp3` or `.mp4` draft to the departmental Google Drive in a folder named with the interview's **Display ID**.
2. Set permissions to **"Anyone with the link"**.
3. Paste the URL into the **Drive Link** field in Airtable.
4. In the OH AV Technician interface, review the auto-generated **Draft Delivery Email**. Click to send. This emails the interviewee and CCs the internal project coordinator.
5. **Approval:** The interviewee has **7 days** to review. If no response is received, it is considered approved. If they request edits, incorporate them and resend. *Note: If edits impact the historical record, loop in the OH Coordinator/Russell Director for diplomatic negotiation.*

## Final Files & Transcription

Once the draft is approved, export the final **Access Copy** (to `3-Access_Copies/`) and **Preservation Copy** (to `6-Preservation/`). Reference the [File Specifications Guide](https://github.com/uga-libraries/av-tech-docs/wiki/Oral-History-File-Specifications).

### Creating Whisper Transcript
1. Take the mono access `.mp3` (even for video, use an `.mp3`) and upload to the UGA Whisper instance. Leave "Diarization - Speakers" blank.
2. Download the resulting `.json` file.
3. Run the local Python script to clean the `.json` into a working `.txt` file.

### Add to Aviary & Assign
1. Create a new OHMS record in Aviary. 
2. Upload the cleaned Whisper `.txt`.
3. Upload an unlisted copy of the media to **YouTube** (for video) or **Kaltura** (for audio). Paste the standard URL into Aviary (do not use embed codes).
4. Assign the transcript in Airtable using the **Person Assigned to Transcript** field (typically a Student Assistant).

### Authenticate & Create Notes
The assigned student authenticates the transcript in Aviary, correcting text and adding speaker names. Using their knowledge from close-listening, they will draft a **Biographical Note** and a **Scope Note**. The Scope Note functions as an abstract and keyword repository.

### Process Authenticated Transcripts
Once authenticated, the OH AV Technician downloads the `.txt`, `.vtt`, and `.srt` files from Aviary. 
1. Append `_auth` to the filenames.
2. Move them to the `4-Transcripts/` folder on Hub.
3. For video, run the VTT splitter script: `python3 OH_split_vtt_2lines.py <file.vtt> <file_split.vtt>`

## Create Access Records (CollectiveAccess)
The **Metadata Archivist** (or trained Technician) creates two linked records in CollectiveAccess:
*   **Digital Object Record:** Represents the file.
*   **Work Record:** Represents the intellectual content.

**Airtable & CA Integration:**
1. Ensure the Biographical Note, Scope Note, Whisper transcript, and Authenticated transcript are all attached to the Airtable record.
2. In CollectiveAccess, paste the Biographical Note on top, add a line break, and paste the Scope Note below it into the **Description** field of the **Work Record**.
3. Upload the Access Copy media to the Digital Object Record (use bulk upload for large videos). 
4. Attach the `.txt` transcript to the object, and upload the `_split.vtt` as the closed caption file. *(For SSOH/TPGA, also upload the split VTT to the public YouTube video).*

## Preservation (ARCHive)

This phase is typically handled by the Audiovisual Systems Archivist.

1. **Mezzanine Checksum:** Verify the preservation `.wav` or `.mov` is in `6-Preservation/` on Hub. Run the `md5-maker.py` script on the folder to generate `.md5` checksum sidecars.
2. **Arrange AIP:** We package Oral History media and metadata into separate Archival Information Packages (AIPs) to match historical Russell conventions.
    * Create a top-level folder.
    * Create individual AIP folders named by Display ID with suffixes (e.g., `RBRL425TPGA-015_media` and `RBRL425TPGA-015_metadata`).
    * Generate a `metadata.csv` at the root with columns: `department` (russell), `collection` (e.g., RBRL425), `folder` (exact folder name), `APE_ID` (full ID), `title` (e.g., RBRL425TPGA-015_smith_media), and `version` (usually 1).
3. **Tar & Ingest:** Run the `av_ape` script (`python3 [path_to_script] [path_to_top_level_folder]`). This generates tarred files. Rsync these tarred files to the ARCHive ingest server and set up the ARCHive job pointing to the manifest.
4. **Cleanup:** 
    * If the interview was ingested to Hub >1 month ago, clear the physical SD card.
    * **CRITICAL:** Delete all working files for this interview from `1-Accessions/` and `2-Drafts/`. Because these folders may contain unedited FERPA/sensitive content that was destructively removed from the final assets, they must be securely deleted. Retain only `3-Access_Copies/`, `4-Transcripts/`, and `6-Preservation/`.