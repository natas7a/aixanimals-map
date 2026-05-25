# AI x Animals Map

An interactive, particle-based network visualisation mapping the intersection of artificial intelligence and animal welfare, designed to simplify finding organisations and projects in the field, as well as understanding how they link together.


## Background

I was inspired to start this project after taking part in the **AIxAnimals fellowship** by **Sentient Futures**. The fellowship highlighted the immense complexity and interconnectedness of topics ranging from precision livestock farming and algorithmic ecosystem management to the moral status of digital minds. 

Because this field bridges biology, computer science, policy, and philosophy, it can be incredibly difficult to navigate. I built this tool to help researchers, advocates, and policymakers visualize the landscape, identify neglected urgent gaps, and find out where their specific skills (interventions) can be most useful.

---

## How to Run the Project

**To view the map locally:**
1. Clone this repository or download the ZIP file.
2. Unzip the folder.
3. Double-click on `index.html` to open it in your preferred web browser (Chrome, Firefox, Safari, etc.).
Done!

The code is a mix of D3.js (for the physics of the nodes), HTML5 canvas (to make the nodes have little tiny dots around them, instead of just being plain circles), and normal HTML for the structure of the site.

---

## How to Contribute & Add Nodes

I've been working on this alone, so the likelihood of something having been mislabelled, or certain key nodes missing, is very likely.

For that reason, I welcome any community contrinutions:

### Method 1: The Google Sheet (For Non-Coders)
If you aren't comfortable editing code or submitting a GitHub Pull Request, it's all good! :) All the data powering this map is actively tracked in a public spreadsheet.

**[View the AI x Animals Node Database (Google Sheets)](https://docs.google.com/spreadsheets/d/1S8EaqWXhwZYzLFZrd5Izv4pbC1wNVqXLBYi_njkb3dc/edit?usp=sharing)**

*   **To suggest an addition:** Open the link above and click **"Request Edit Access"** (or simply leave a comment on the sheet). Once your data is in the sheet, I will periodically pull the new rows and update the code myself.

### Method 2: GitHub Pull Request (For Coders)
If you are comfortable with HTML/JavaScript, you can add nodes directly to the code and submit a Pull Request.

Add a new JavaScript object to the `rawNodes` array. It must follow this exact structure:

```javascript
{ 
  id: "n80", // Must be a unique identifier
  label: "New Organization Name", 
  type: "Orgs & Companies", // MUST exactly match one of the menu categories
  horizon: "Short-term", // Either "Short-term", "Long-term", or "All"
  isGap: false, // Set to 'true' if this is an urgent/neglected area
  desc: "A brief, 1-2 sentence description of what this is.", 
  interventions: ["Biology / Vet. Sciences", "Policy / Law / Governance"], // Must match menu filters
  extLink: "https://example.com" // Provide a URL, or leave as "" if none
}
```
**Important:** input is case-sensitive, make sure to write 'Design / Strategy', 'Short-term', etc. etc. If there is a typo, the filter menu will hide your node!

Once you have added the node, you should make sure to link it to at least one other node.

Scroll down to the `rawLinks` array and add a connection between your new node's `id` and an existing node's `id`:

```javascript
{ source: "n80", target: "n5" }
```
*(This tells the physics engine to draw a line between node n80 and node n5).*

---

## Licence

The project itself is my idea, but the basic knowledge of AI and animals I got was acquired through my participation in the Sentient Futures fellowship (would highly recommend!). Certain node names are from the priorities and emerging priorities currently outlined by 80,000 hours on their website. Descriptions (that appear in the sidebar when you click on a node) are for the most part AI-generated for now, I hope to write them up properly in the future. Feel free to fork the project and adapt the code for your own projects if you wish. :D
