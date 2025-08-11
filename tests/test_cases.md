# Manual Test Plan

This document outlines the manual tests based on the project plan's success criteria.

## Scenario A: Analyze Image via Public URL

1.  **Action**: In the Puch AI chat, invoke the tool with a public URL of a real photograph.
    -   *Example Prompt*: `Can you check if this photo is real? https://some-website.com/real-photo.jpg`
2.  **Expected Result**: The tool returns a response indicating a high probability for "a real photograph".

## Scenario B: Analyze Image via Direct Upload

1.  **Action**: In the Puch AI chat, upload an AI-generated image file and invoke the tool.
    -   *Example Prompt*: `What about this one I just uploaded?`
2.  **Expected Result**: The tool returns a response indicating a high probability for "a computer-generated image".

## Edge Case: Invalid URL

1.  **Action**: Invoke the tool with a broken or non-existent URL.
2.  **Expected Result**: The server returns a clear JSON error message, e.g., `{"error": "Could not load image from URL: ..."}`.
## Edge Case: Non-Image File

1.  **Action**: Upload a non-image file (e.g., a PDF or TXT file).
2.  **Expected Result**: The server should gracefully handle the error when trying to process the file from the URL provided by Puch AI, returning a clear JSON error.
