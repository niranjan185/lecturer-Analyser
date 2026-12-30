# Lecture analyzer

A single-page study tool that accepts lecture material and displays a generated summary and interactive quiz. The browser tracks answers and shows a score as you work through the questions.

## Explore the interface

Open [lecture_analyzer_ready.html](lecture_analyzer_ready.html) in a browser. Try the YouTube URL, image and PDF inputs. The input handlers, Gemini request and quiz renderer all live in this file.

## AI integration

The checked-in API key is a placeholder, so a fresh copy can display the interface but cannot generate results as configured. For a hosted version, send requests through a server that keeps credentials private. Never commit a real key to browser code.

Use material you have permission to share with the provider. Check generated answers against the original lecture.
