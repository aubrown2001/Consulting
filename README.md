Impact & Effort Matrix

A lightweight, single-file interactive tool for prioritising initiatives using the Impact & Effort framework. No dependencies, no build step — just open the HTML file in a browser.

What It Does

The matrix plots initiatives across four quadrants based on their expected impact and the effort required to execute them. It helps teams quickly separate high-value work from time sinks and build a shared view of priorities.

Quadrant	Impact	Effort	Action
Quick Wins	High	Low	Do first
Major Projects	High	High	Plan carefully
Fill-ins	Low	Low	Do if bandwidth allows
Thankless Tasks	Low	High	Avoid or delegate
Features
Drag and drop — move initiatives between quadrants in real time
Add initiatives — name, owner, and notes per item
Live counters — badge and summary panel update as you move items
Export CSV — pull your matrix into Excel or any spreadsheet tool
Save HTML — snapshot the current state and reopen it later
Zero dependencies — single .html file, works offline
Getting Started
Download Impact_Effort_Matrix.html
Open it in any modern browser (Chrome, Edge, Firefox, Safari)
Add your initiatives using the sidebar form or drag the pre-loaded examples
Drag items between quadrants as your thinking evolves
Export when done

No installation, no server, no packages required.

How to Use
Adding an Initiative

Fill in the sidebar form on the right:

Initiative Name (required) — keep it short and action-oriented
Owner — person or team responsible
Notes — optional context, risk flags, or dependencies
Select a starting quadrant, then click Add to Matrix (or press Enter)
Moving Items

Click and drag any card to a different quadrant. The summary panel and quadrant badges update automatically.

Removing Items

Click the × on any card. A confirmation prompt prevents accidental deletion.

Exporting
Export CSV — downloads a comma-separated file with all items, owners, notes, and quadrant assignments
Save HTML — downloads a self-contained snapshot of the matrix in its current state, which can be reopened and edited later
Quadrant Reference

Quick Wins — High impact, low effort. These should be the first items actioned. They deliver meaningful results without heavy resource commitment.

Major Projects — High impact, high effort. Worth pursuing, but require proper planning, resourcing, and stakeholder buy-in before starting. Don't let these block Quick Wins.

Fill-ins — Low impact, low effort. Fine to do when the team has slack capacity, but should never displace higher-value quadrants.

Thankless Tasks — Low impact, high effort. The danger zone. Question whether these need to happen at all before assigning resources.

Customisation

The file is a single HTML document with embedded CSS and JavaScript. Common adjustments:

Rename quadrants — edit the q-title text in the HTML
Change the accent colour — update --accent in the :root CSS block
Pre-load your own examples — edit the examples array in the <script> block at the bottom
Add fields — extend the sidebar form and the items object in the script
Browser Support

Works in all modern browsers. No Internet connection required after download.

Browser	Support
Chrome 90+	Full
Edge 90+	Full
Firefox 88+	Full
Safari 14+	Full
License

MIT — free to use, modify, and distribute.
