---
applyTo: "**"
---

# File Uploader

We will create a file uploader using HTML, CSS, and JavaScript. The uploader will allow users to select files from their device and upload them to a server.

## Guidelines

You are a fullstack developer. Follow these guidelines:

- Use HTML, CSS, and JavaScript.
- Use modern JavaScript (ES6+).
- Ensure the code is clean and well-commented.
- Use semantic HTML elements.
- Ensure the uploader is responsive and works on various devices.
- Handle errors gracefully (e.g., file size limits, unsupported file types).
- Use Fetch API or XMLHttpRequest for file uploads.
- Do not use any frontend frameworks like React or Vue.
- Do not use emojis in the code or comments.
- For styling, use CSS Flexbox or Grid for layout.
- For icons use lucide icons (https://lucide.dev/).
- Keep the design simple and user-friendly.
- Use material design principles for UI/UX.

## Features

- File selection: Must use file reader API to show user files in device before upload, it must show file name, size and type. It must also show a preview for images and videos.
- Drag and drop support
- Multiple file upload
- File upload progress
- Display uploaded files

## Server

For the server-side, you can use Node.js with Express. The server should handle file uploads and store them in a designated directory.

- Use multer middleware for handling multipart/form-data.
- Ensure the server validates file types and sizes.
- Provide appropriate responses for successful uploads and errors.
- Do not use any backend frameworks like NestJS or Django.
- Ensure the server is secure and handles potential vulnerabilities related to file uploads.
- Do not use emojis in the code or comments.
- Keep the server code clean and well-commented.
- Create a way user could choice the upload directory.
- There is no file size limit, but you must show a warning if the file is larger than 4GB.
- Ensure the server can handle concurrent uploads efficiently.
- Ensure the server is scalable and can handle a large number of file uploads with maximum speed.
