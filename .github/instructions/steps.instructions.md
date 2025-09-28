---
applyTo: "**"
---

# Step-by-step Instructions

We will create a file uploader using HTML, CSS, and JavaScript. The uploader will allow users to select files from their device and upload them to a server.

Always refer to the guidelines below to know what you should do and do it step-by-step in steps guidelines file.

**DO ONLY ONE STEP AT A TIME. WAIT FOR THE USER TO ASK FOR THE NEXT STEP.**
**DO ONLY ONE SUBSTEP AT A TIME. WAIT FOR THE USER TO ASK FOR THE NEXT SUBSTEP.**
**MARK STEP AS DONE WHEN YOU FINISH IT ADDING [COMPLETE] TO IT IN THIS FILE.**

## Steps

1. **Project Setup**: Create a new directory for the project and initialize it with `npm init -y`. Create subdirectories for the client and server code.
2. **HTML Structure**: Create an `index.html` file in the client directory. Set up the basic HTML structure with semantic elements like `<header>`, `<main>`, and `<footer>`. Include a file input element, a drag-and-drop area, and a section to display selected files.
3. **CSS Styling**: Create a `styles.css` file in the client directory. Use CSS Flexbox or Grid to create a responsive layout. Style the file input, drag-and-drop area, and file display section. Ensure the design is simple and user-friendly, following material design principles.

4. **JavaScript Functionality**: Create a `script.js` file in the client directory.

   4.1 - Create a area where is shown the files of user device before upload, it must show file name, size and type. It must also show a preview for images and videos. For it use File Reader API. It will work like a local file explorer. Each file will have a checkbox to select it for upload.
   4.2 - Drag and Drop area: It's another area. Implement drag-and-drop functionality to allow users to drop files into the designated area.
   4.3 - File Upload Progress: Use the Fetch API or XMLHttpRequest to upload files to the server, displaying a progress bar for each file.
   4.4 - Server files display: Create a section to display the list of uploaded files retrieved from the server. Current and old files. It must always read upload directory to show files.

5. **Server Setup**: Create a `server.js` file in the server directory. Set up an Express server and use the multer middleware to handle file uploads. Implement the following functionalities:
   - File Upload Handling: Configure multer to store uploaded files in a designated directory. Create a way for users to choose the upload directory.
   - File Validation: Validate file types and sizes, showing a warning if a file is larger than 4GB.
   - Error Handling: Provide appropriate responses for successful uploads and errors.
   - Concurrent Uploads: Ensure the server can handle concurrent uploads efficiently.
6. **Final Review**: Review the code to ensure it adheres to the guidelines, is clean, and well-commented. Ensure no file exceeds 150 lines; if it does, refactor into multiple files as necessary.
