Had Fun Building Anything Lately?

Let me tell you why I built InsightViewer.

I’ve always loved knowledge graphs, Neo4j, and tools like Browser and Bloom. They make exploring connected data both powerful and intuitive. But there’s a catch — Bloom only works with the Enterprise edition, which is out of reach for many of us. And while Browser is great for developers, it’s not designed for end users.

So, I decided to build something that fills the gap.

🧠 Introducing InsightViewer

InsightViewer is a lightweight, flexible visualization tool that complements Neo4j Browser and Bloom. It’s designed to make knowledge graphs more accessible, interactive, and fun to explore — without requiring an Enterprise license.

During development, I realized that knowledge graphs are everywhere. They’re not just about data — they’re about connecting ideas. Here are a few ways you can use InsightViewer:

🏢 Represent business applications as knowledge graphs

💻 Map out the entire software development lifecycle

📚 Visualize and organize everything you learn

🌐 Beyond Nodes and Edges

Every visualization has its limits. Sometimes you need to add a bit more context — text, visuals, or links. That’s why InsightViewer lets you attach HTML content directly to nodes.
This turns each node into a dynamic container for deeper insights, unlocking endless possibilities for combining structure and storytelling.

✨ Key Features

🔍 Neo4j Integration – Connects directly to your Neo4j database for live data exploration

🕸️ Interactive Graphs – Powered by vis-network, offering smooth zoom, drag, and highlight interactions

🧩 HTML-Enhanced Nodes – Attach descriptions, images, or links to graph nodes

⚙️ Customizable Views – Adjust layout, colors, and display options to fit your workflow

🌍 Browser-Based UI – Built for accessibility; no Enterprise edition required

🧱 Tech Stack

Backend: Flask (Python)

Database: Neo4j

Frontend: vis-network + HTML5

Environment: Docker + Ubuntu

Language: Python 3

💡 Why I Built It

InsightViewer started as a side project — a way to combine my curiosity for knowledge graphs with my need for a more approachable visualization tool.
Over time, it evolved into a platform where I can see ideas connect, whether they’re about business logic, learning materials, or code architecture.

🎬 Enough Talk. Let’s View the Insight and Have Fun.

Clone it, run it, and start exploring your data the visual way.

License

InsightViewer is licensed under the [GNU Affero General Public License v3.0 or later](https://github.com/rcm72/insightviewer/wiki/LICENSE)
.

This means you are free to use, modify, and share it — but if you make it available
to others over a network (for example, as a hosted web service), you must also
make your modified source code available to those users.

It also uses:

Neo4j Community Edition (GPLv3)

vis-network (MIT/Apache-2.0)

CKEditor 5 Community (GPL-2.0+)