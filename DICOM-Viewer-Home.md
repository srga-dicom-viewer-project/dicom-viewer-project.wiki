# Links 

[Trello Board](https://trello.com/b/XyImPIjY/kanban-board)


# User Needs

- I need to view medical images in my browser
     - Notes: 
	    - use of DICOM formated medical images. 
	    - NIfTI format is a nice to have if it's easy to get it to work 

- I need to log into the web app 
     - Notes: 
	    - we'll use this to get familar with state management and navigation in React

- I need as many features in the web app as possible as compared to desktop DICOM viewers.
     - Notes:
	    - this user need is purposefully vague because we need more information. We must research DICOM viewers and understand their features so we can define what a "good enough" feature set will be for the web

# Technical Constraints

- Software should be written in JavaScript using React

- Note: Once React is complete we should modify our demo to use python/VTK/etc. This will help us understand how these two technologies compare to each other and help us make a decision.


# Key Features 

- Easily scroll through images using my mouse wheel (Priority=High) 

- Be able to zoom and out on a slice (Pr=High)
- Adjust brightness (Pr=Med)
- View slices as a 3-d model (Pr=?)
     - Notes:
         - This may be where NIfTI or VTK shines

# User Stories 

- As a doctor, I need to log into the application using my credentials. Why? So that unauthorized users cannot use the application.

- As a doctor, I want to upload a folder of DICOM files to be displayed. Why? So that I can do my work.

- As a doctor, I want to easily flip through slices of my patient's medical image. Why? This helps me do my work quickly.

- As a doctor, I want to be able to zoom in and out of a slice that I'm viewing. Why? Zooming in helps me see better detail so I can figure out what's wrong with my patient.

- As a doctor, I want to change the brightness and contrast of the slices I am looking at. Why? This helps see features in the images that are otherwise difficult to spot.

**Spikes**

- Download medical imaging viewers and do a show and tell of features. 
     - Notes 
          - E.g., Slicer, Microdicom

# Story Points 

| Points | Size | Description |
|--|--|--|
| 1  | xtra small | Basic item. No risk. Syntax error. Small Fix. You know what needs to get done to fix  |
| 2  | small      | Slighly riskier. Could be a small add-on to a feature. Some risk. Don't expect it to take long |
| 3  | medium  	| "Normal task". Creating a basic feature. Has moving parts. Many acceptance criteria. |
| 5  | large 		| Big task, more like a section that can be broken down. E.g., creating a login sign up. Many more moving parts that can be broken down into  |
| 8  | xtra large | Entire applicaition or part but it's more known. Lots of risk. "String of sections" |
| 13 | xxlarge    | Entire application. Very complicated lots of risk. |
