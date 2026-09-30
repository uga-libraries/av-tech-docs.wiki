## Ingest

### Folder and File Structure
[Reference the File Location Guide](https://github.com/uga-libraries/av-tech-docs/wiki/oral-history-file-locations)

In DPHub, the oral history folder structure follows two key different eras of management. Until the fall of 2025, Russell Library managed their working folders in DPHub for the Oral History program and interviews. Some of these folders and files were migrated from various digital locations prior to the deployment of DPHub. 

Create an accession folder in the top-level 1-Accessions directory if the interview is not restricted. If the interview is restricted, create the accession folder in the restricted accession directory. Be sure to append the word "restricted" to the end of the folder name and subsequent ancillary file names for all restricted interviews. It is critical to indicate the restricted status on all folders and files related to the restricted interview.

### Transfer

Use rsync to ingest video files to the Brown Media accession folder located in Hub from the external storage device. Copy over audio files to this same folder. 

Be sure to eject the external device before disconnecting it or removing the SD card. 

## Create Draft

### Create and Send a Draft

Create a draft folder with the same nomenclature as the accession folder. Take added measure to ensure restricted interview folders and files, appended with "restricted", are contained within the restricted folder within the 2-Drafts folder. Follow the [OH GitHub Editing Guide](https://github.com/uga-libraries/av-tech-docs/wiki/editing-oral-history-interviews) to normalize audio and trim as needed. Use the [Audio Cleanup](https://github.com/uga-libraries/av-tech-docs/wiki/Audio-Cleanup-in-Audition:-Hard-Limiter,-Amplify,-&-Noise-Reduction) processing guide as needed.

When creating video drafts in Adobe Premiere Pro, it is ideal to create Adobe mp4 'proxies' to edit, which should be saved in the same folder as the draft project file. These proxies are not the same as an access copy and allow for proxy editing in Adobe, which allows for faster editing. This is usually the first thing I do after importing the AVCHD files into the Adobe Premiere Pro project--create the Adobe proxies. Then, you can toggle the proxy editing button on and off as needed. When not using proxies, the computer may run too slowly to edit. 

There may be content that the AV OH Tech identifies as a potential risk to release publicly. This information should be flagged to the OH Program Head or to the Director of Russell, depending on who is responsible for the interview.

### Destructive Content Edits
Some information we will need to remove per request or as a measure to protect information. Since we can't easily make destructive edits on the original accession files, we needed to determine how to handle removal of content that is sensitive for any given reason. This includes full birthdates, FERPA content, requested content to be removed, etc. These edits are removed for the access copy and the preservation copies. Once the media has been placed in ARCHive, and we have the preservation copies on DPHub, the accession and draft folders can be deleted. The copy needed going forward is the preservation and access copies. 

### Sending a Draft

Use Adobe Premiere Pro for creating drafts of video files, and use Adobe Audition for creating drafts of audio files. Follow the file specifications in GitHub for Oral History files. Be sure to make any edits initially requested by the interviewer. Export an .mp4 draft for video, or an .mp3 file for audio, and save to the appropriate draft folder. This is not yet an access copy, so do not put the file in the access copy folder, maintain draft files in the draft folder. Name the file appropriately with the object identifier and appending "restricted" as needed.

Be sure that all sensitive information is not included in the draft (e.g., full birthdates, FERPA restricted information, etc.).

Once a draft is created, this generally is reviewed by the narrator by sending an email with a temporary Google Drive link to the narrator. 

If the narrator requests edits, incorporate these edits and generate a new draft for narrator review by overwriting the original draft. All edits should be noted in Airtable for the record. 

Once the draft is approved by the narrator, or the review window has passed, proceed to create an access copy of the interview.

## Create Access Copy 

### Creating an Access Copy

[Follow the File Specification Guide](https://github.com/uga-libraries/av-tech-docs/wiki/Oral-History-File-Specifications)

Access copies are saved at the top-level access folder with the exception of restricted copies, which are saved in the Access Copies Restricted folder. Create an access copy of the approved draft by running the .mp4 proxy script on the final video draft. Be sure the script is configured to output the access copy in the 3-Access_Copies directory. For video, also export an .mp3 file from the draft Adobe Premiere Pro project file and save it to the access copy folder.

For audio interviews, export an .mp3 from the original project file to the appropriate access copy folder. 

For both video and audio, be sure to follow the Oral History File Specifications listed in GitHub. 

## Generating Whisper Transcript

### Creating Whisper Transcript

For video, use the access copy .mp3 file and upload this to the UGA Whisper. Follow the Whisper guidelines in GitHub. 

For audio, use the access copy and upload to the UGA Whisper. 

Follow the Whisper instructions to export the json from Whisper, process the json, and add the record to Aviary.

## Create Aviary Record & Assign

### Add the media to Aviary

Reference the transcript process: [Upload in Aviary](https://github.com/uga-libraries/av-tech-docs/wiki/oral-history-transcription#quick-pass-in-aviary)

For video, we can use an unlisted YouTube link from the Russell YouTube account to link media as host, video and copy/paste the link for the unlisted YouTube media. This will allow the media to play alongside while someone is authenticating the transcript.

For audio, we can use an unlisted Kaltura link from the Russell Kaltura account to link media to play while authenticating a transcript. 

Both the YouTube and Kaltura media should not be made public even when the transcript authentication is complete. Once the transcript is complete and downloaded, the unlisted media on Kaltura and YouTube can be deleted. The exception to this is for media in the SSOH and TPGA oral history interviews. Only the SSOH and TPGA interviews are published on YouTube _in addition_ to publication on Collective Access.

## Authenticate Transcript & Create Biog & Scope Note

### Authenticate Transcripts

Brown Media manages the authentication of new interviews. Follow the [BMA OH Transcription Process Guidance](https://github.com/uga-libraries/av-tech-docs/wiki/oral-history-transcription). 

### Create Biog & Scope Note

Use the context from the authenticated transcript and/or recent knowledge of running through the authentication process to create both a biographical note about the narrator and a scope note about what is discussed in the interview. The scope note is treated as a blend of a traditional abstract and space to place keywords for findability.

## Process Authenticated Transcripts

### Process Authenticated Transcripts

Once transcripts are authenticated, for video files, export the srt, vtt, and txt files from Aviary to your local computer. For audio files, export the txt files from Aviary to you local computer. Rename these files accordingly, and append "_auth", indicating the files are the authenticated versions.

Move (mv) these files to the transcript folder on hub and run the vtt splitter script on the vtt files for video. Be sure the output directory is set to the transcript folder on Hub. Run the vet splitter script (rename the new file with _split as noted: python3 <script> <file.vtt><file_split.vtt>

## Upload Access Copy

### Upload Access Copy

Use the access copy in the access copies folder in Hub. The .mp3 files generated from the video files are only used for Whisper and not uploaded for public access. Video files follow the bulk upload to Collective Access procedure as they are too large to upload otherwise. 

Add the metadata (e.g., biog and scope note, etc.) to the record in Collective Access. Add the media to the record. Then, add the authenticated transcript txt file on the edit object screen in Collective Access. Once that is saved, add the split vtt file to the media full-record view in the upload caption space. There might be a file already in that field, so remove this and save before attempting to upload the authenticated split vtt. 

For SSOH and TPGA interviews, these are uploaded to YouTube for access by default unless it is a restricted interview. As long as there were no edits during the transcript authentication process to remove sensitive content, the original unlisted version can be made public after ensuring the metadata fields are correct, comments are turned off, and the video is linked to the correct playlist. Review the metadata from another public YouTube video in the collection as needed. Upload the authenticated split vtt file as the subtitles/caption file in YouTube and make the video public. Add the YouTube link to Airtable. 


_NOTE: if the OH Audiovisual Technician is to create records in Collective Access, contact Mary Miller, KC, or Thomas May for training._

## Create Preservation Copy

### Create Preservation Copy

The final version of the draft should be used to create the preservation copy; we do not keep content that was requested to be removed. Follow the preservation [file specifications](https://github.com/uga-libraries/av-tech-docs/wiki/Oral-History-File-Specifications) to create the preservation copy and place the preservation copy in the preservation folder on DPHub.


