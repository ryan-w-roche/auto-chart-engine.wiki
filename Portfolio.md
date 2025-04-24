# Introduction
ACE addresses the slow, labor-intensive process of charting custom songs for Clone Hero. Traditional manual charting requires individual note placement by hand, which makes creating accurate, high-quality charts for multiple songs extremely time-consuming. By developing an engine that automatically isolates drum tracks from MIDI files and extracts precise note data, ACE eliminates much of that manual work. This not only accelerates the charting workflow, letting creators produce dozens of charts in the time it once took to do one, but also ensures that each chart faithfully mirrors its original MIDI composition.

# Requirements
## Functional requirements
### Splitting
* As a system, I want to separate drum tracks from other instruments so that I can isolate specific sounds for analysis.
* As a system, I want to backup the drum files every time a new song is split so the data is not lost
* As a system, I want to store all split drum files so they can be accessed throughout the charting process
* As a developer, I want to validate the split drums file to the full song so that sounds are accurate
* As a system, I want to produce a drum track file with minimal external noise so that the sounds are accurately represented.
* As a system, I want to isolate the drum sounds from other instruments so that I can optimize hardware resource usage and reduce overall file noise.
* As a system, I want to produce a viable output so the next system can translate to a Clone Hero required file

### Translating
* As a developer, I want to continuously update the tool so it can improve its accuracy.
* As a developer, I want to test the tools chart outputs against existing charts for quality assurance.
* As a system, I want to provide detailed error logs when processing fails so that the developer is able to take appropriate action.
* As a system, I want to validate final outputs against existing charts for accuracy reports so that they can be used to determine the tool's accuracy.

### Uploading
* As a system, I want to provide analysis to ensure the notes match the sound output for accurate representation
* As a system, I want to ensure that the output file is compatible with Clone Hero's requirements so the song is playable.
* As a system, I want to provide informative error messages so the user understands why the process failed.
* As a system, I want to provide real-time progress so the user is informed of the progress and estimated completion time.
* As a system, I want to output files in acceptable formats such as chart and midi so that I can accurately recognize the time signatures
* As a user, I want to export generated charts directly into Clone Hero so that it can be played.
* As a developer, I want to offer a set of instructions so the users can understand how to use the Auto-chart Engine

## Non-functional Requirements
* As a system, I want to ensure that all data produced by the tool is securely stored and backed up after each time it produces a new file so that data is not lost.
* As a system, I want to log and backup generated charts so that they can be used for future model analysis.
* As a system, I want to refine the process to ensure it produces at least an 80% accurate chart based on existing validated charts so that it can be accurately demonstrated

# Approach
## Technologies
* Python
* Jupyter Notebooks
* Mido
* Amazon S3
* GitHub
* Moonscraper
* Clone Hero

## Industry Best Practices
ACE adhered to the N-tier architecture pattern to ensure clear separation of concerns. The design included a dedicated presentation layer, business layer, data access layer, and data layer. This structure promotes maintainability, scalability, and testability in accordance with industry best practices.

## Deployment
ACE is available on PyPi.org through [here](https://pypi.org/project/auto-chart-engine/). This allows ACE to be installed on any python environment with the command `pip install auto-chart-engine`

# New Technologies
The two technologies newly mastered during development were the Mido library and Twine. The Mido library served as the primary tool for extracting all necessary MIDI data and converting it into a .chart file. It was selected for its reliable note detection capabilities and intuitive ease of use. Twine handled the package upload to PyPi.org, and was chosen because it’s the endorsed standard for publishing to PyPi.

# Technical Approach
## Overall Pipeline
![ACE Pipeline](https://github.com/user-attachments/assets/793f03fc-b016-4081-be1a-0d81fcc4950b)
1. Extracts only the drum channel from any MIDI file (collecting absolute timestamps, filtering channel 9 events and tempo/meta messages, then rewriting them into a new MIDI).
2. Maps each drum note number into Clone Hero lanes and cymbals, converts MIDI ticks → chart ticks (with tempo changes as sync events), builds the plain-text .chart sections (song metadata, sync track, events, expert drums).
3. Saves all files to designated AWS S3 buckets:<br>
![S3_Bucket](https://github.com/user-attachments/assets/d397abb5-c886-4b2f-8511-eda39e270b21)
4. Converts the MIDI file back into a .ogg file
5. Builds the output folder with `notes.chart` and `song.ogg` that can be directly input into Clone Hero

## Logical Solution Architecture
The below image describes the internal architecture of the project:<br>
![Logical Solution](https://github.com/user-attachments/assets/7da3c8c2-6c70-43d4-9cb9-af50564e09fa)

## Physical Solution Architecture
The below image describes the physical aspects of the project throughout development:<br>
![Physical Solution](https://github.com/user-attachments/assets/46773f35-7bb9-4657-a550-79cc51f8b38c)

# Risks and Challenges
## Risks
* Uncertainty of note accuracy after retrieval
* Song data availability

# Challenges
* Beats per minute changes: The real song changes BPMs at varying paces in comparison to the MIDI
    * Solved by converting the original MIDI to a .ogg file which allows the drummer to hear accurate note sounds
* Accurate not mapping: Ensuring that all sounds are accurately mapped from genre to genre
    * Solved by creating a large dictionary of every drum midi sound so they are accurately captured
* Calculation of note placement: Understanding how clone hero reads in each note at a specific time within the song
    * Solved through creating a conversion calculation that accurately mapped the tick of the note in relation to the MIDI

# Outstanding Issues
* Only few real songs can be used as the audio when playing the song due to the aforementioned BPM differences
* Note triplets, which are impossible note patterns, are occasionally (but rarely) generated due to the robust note mapping