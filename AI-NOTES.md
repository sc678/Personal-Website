# AI Notes

## Tools I used
I primarily used an OpenAi agent for generating code snippets, structuring the website outline, and troubleshooting issues. Roughly 40% of the code (HTML structure and CSS styling) came from the AI, while the remaining 60% was manually written based on my own preferences.

## What it got right
The AI quickly generated a clean HTML structure, CSS styling, and a basic layout for the website. This saved me from starting from scratch and allowed me to focus on customization.

## What it got wrong  ← the biggest section
Failure #1: Website Breaking During Setup
- I asked the AI to provide a simple, functional website structure that I could run locally.
- The AI provided a basic index.html file and a styles.css file, but the website didn’t render correctly when I opened it in my browser. The layout was broken, and some elements were misaligned.
- The AI didn’t account for the need to properly link the CSS file to the HTML. 
- I inspected the website and saw errors indicating that the CSS file wasn’t loading. 
- I double-checked the file structure and ensured that the styles.css file was in the same directory as index.html and properly linked.
- I manually adjusted the CSS to fix the layout issues.

Failure #2: Formatting Issues
- I asked the AI to format the website content in a clean, professional way.
- The AI provided a basic structure, but the formatting was inconsistent. For example, some sections had proper spacing, while others were cramped or misaligned.
- The AI’s output was generic and didn’t account for my specific preferences or the need for visual consistency.
- I previewed the website and noticed that the spacing between sections was uneven, and some text was harder to read than others.
- I manually adjusted the CSS to ensure consistent spacing, fonts, and alignment.
- I added margins and padding to create a more balanced layout.
- I tested the website on different screen sizes to ensure the formatting worked across devices.

## What I had to understand myself
I had to learn how to correctly link external files to the HTML. The AI provided the basic structure, but I had to troubleshoot why things weren’t loading. While the AI provided a solid foundation, I had to manually adjust the design, spacing, and content to match my vision.

## What I'd do differently
In future projects, I’ll explicitly ask the AI to provide the correct file paths for images, CSS, and other assets. I’ll also double-check these paths myself.