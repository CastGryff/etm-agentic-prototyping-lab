---
theme: default
title: "Agentic Prototyping with Open Design and Coding Agents"
info: |
  Student-facing Slidev deck for a two-day learning lab using Open Design, Claude Code, and Codex.
drawings:
  persist: false
mdc: true
class: lab-deck
wakeLock: false
preloadImages: false
routerMode: hash
colorSchema: light
fonts:
  sans: Inter
  mono: "JetBrains Mono"
---

<section class="hero-slide">
  <div class="hero-copy">
    <p class="kicker">Two-Day Learning Lab</p>
    <h1>Agentic Prototyping</h1>
    <p>Learn the tools on Day 1. Use them on Day 2 to turn an ordinary object into a working landing page.</p>
  </div>
  <div class="hero-art">
    <div class="browser-frame">
      <div class="browser-top"><span></span><span></span><span></span></div>
      <div class="product-page">
        <div class="product-visual"></div>
        <div class="product-lines">
          <b></b><b></b><b></b>
        </div>
        <button>Preview</button>
      </div>
    </div>
    <div class="flow-chip one">Learn</div>
    <div class="flow-chip two">Design</div>
    <div class="flow-chip three">Code</div>
  </div>
</section>

<!--
This is the whole-workshop opening, before the Day 1 teaching section begins.
-->

---

# Goal of This Learning Lab

<ul class="teaching-list outcome-list">
  <li><strong>Overall goal:</strong> understand how AI tools move from answering questions to helping us design and build something real.</li>
  <li><strong>End of Day 1:</strong> understand the core ideas and have Open Design plus one coding agent installed, connected, and tested.</li>
  <li><strong>End of Day 2:</strong> work as a team to design, build, and present a landing page for an ordinary object.</li>
</ul>

---

# Quick Room Check

<section class="question-slide">
  <p class="kicker">Question 1 of 3</p>
  <h2>Have you used ChatGPT, Claude, Gemini, or another LLM before?</h2>
</section>

<!--
Use this to calibrate the room before teaching. It should be a conversation, not a test.
-->

---

# Quick Room Check

<section class="question-slide">
  <p class="kicker">Question 2 of 3</p>
  <h2>What have you used an LLM for before?</h2>
</section>

---

# Quick Room Check

<section class="question-slide">
  <p class="kicker">Question 3 of 3</p>
  <h2>When did an LLM not work well for you?</h2>
</section>

---

# Agentic Tools Check

<ul class="teaching-list">
  <li><strong>Have you used a coding agent?</strong> Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, etc.</li>
  <li><strong>Have you heard the terms MCP, tools, or skills?</strong></li>
  <li><strong>Have you used an AI design tool?</strong> Open Design, Figma AI features, v0, Lovable, or similar.</li>
  <li><strong>How was your experience?</strong></li>
</ul>

---

# What We Will Go Through

<ol class="teaching-list compact">
  <li><strong>Day 1 foundations:</strong> what LLMs are, how agents use tools, and why checking matters.</li>
  <li><strong>Tool concepts:</strong> coding agents, MCP, skills, Open Design, and how these pieces connect.</li>
  <li><strong>Setup:</strong> install or access Claude Code, Codex, and Open Design; understand login and API-key paths.</li>
  <li><strong>Day 2 comparison:</strong> build the same landing page with a coding agent alone, with Superpowers, and with Open Design.</li>
  <li><strong>Showcase:</strong> present all three versions, what changed, and what still required human judgment.</li>
</ol>

---

# Tools We Will Use

<ul class="teaching-list">
  <li><strong>LLMs:</strong> the base models that read context and generate answers, plans, copy, and code.</li>
  <li><strong>Claude Code or Codex:</strong> coding agents that work inside a project folder and can edit real files.</li>
  <li><strong>Superpowers:</strong> a general development workflow built from reusable skills.</li>
  <li><strong>Open Design:</strong> design-specific skills, systems, visual directions, and web artifacts.</li>
  <li><strong>MCP and skills:</strong> ways capabilities and repeatable processes get connected to agents.</li>
  <li><strong>Browser preview:</strong> the final judge for whether the page actually works and fits.</li>
</ul>

---

# What the Final Product Looks Like

<div class="mock-page">
  <div class="mock-hero">
    <div>
      <p class="kicker">Hero</p>
      <h2>Product name + promise</h2>
      <span>Clear action</span>
    </div>
    <div class="mock-product"></div>
  </div>
  <div class="mock-row">
    <div>Benefit</div>
    <div>Detail</div>
    <div>Proof</div>
  </div>
  <div class="mock-cta">Final call to action</div>
</div>

<p class="under-note">Start with one ordinary object. End with three comparable versions and one final browser-viewable landing page.</p>

---

# Example: A Finished Open Design Website

<figure class="full-site-example">
  <img src="./assets/open-design-landing-example.png" alt="Editorial landing page generated with Open Design">
  <figcaption>
    <strong>A real Open Design-generated landing page</strong>
    <a href="https://open-design.ai/plugins/example-open-design-landing/example">Open the interactive example</a>
  </figcaption>
</figure>

---
layout: section
---

<div class="section-mark">Day 1</div>
<h1>Tool Foundations</h1>
<p>Understand the basic concepts first. Then setup and Day 2 workflow will make more sense.</p>

---

# Goal of Day 1

<ul class="teaching-list">
  <li><strong>Understand the basics:</strong> what an LLM is, what it can do, and why it still makes mistakes.</li>
  <li><strong>Understand agents:</strong> how a chat model becomes more useful when it can execute tools.</li>
  <li><strong>Understand the tools:</strong> Claude Code, Codex, MCP, skills, and Open Design.</li>
  <li><strong>Get ready for Day 2:</strong> install, connect, and know the workshop workflow before building.</li>
</ul>

<p class="under-note">You do not need to know HTML or memorize commands. Your job is to describe the goal, inspect the result, and make decisions.</p>

<!--
This is the agenda slide. Keep it plain and direct. The point is not to sell the tools; it is to show students what knowledge Day 1 gives them before the build lab.
-->

---

# What Is an LLM?

<div class="llm-explainer">
  <div class="llm-card">
    <span>Input</span>
    <b>Prompt + context</b>
    <p>What you type, upload, paste, or attach.</p>
  </div>
  <div class="llm-arrow">-></div>
  <div class="llm-card hot">
    <span>Model</span>
    <b>Pattern predictor</b>
    <p>Uses training and context to choose the next small piece of text.</p>
  </div>
  <div class="llm-arrow">-></div>
  <div class="llm-card">
    <span>Output</span>
    <b>Text, code, plan</b>
    <p>A generated answer, not a guaranteed truth.</p>
  </div>
</div>

<!--
Introduce LLMs without overloading the audience. They need enough to understand why prompting and checking matter: the model generates plausible output from context, and plausible is not the same as correct.
-->

---

# How an LLM Generates a Sentence

<div class="token-demo">
  <div class="token-context"><span>Starting text</span><b>I want to go to</b></div>
  <div class="token-step">
    <span>1</span><p><b>I want to go to</b></p>
    <div><em class="picked">New 28%</em><em>the 24%</em><em>Paris 12%</em><em>a 9%</em></div>
  </div>
  <div class="token-step">
    <span>2</span><p><b>I want to go to New</b></p>
    <div><em class="picked">York 72%</em><em>places 7%</em><em>Orleans 5%</em><em>Zealand 4%</em></div>
  </div>
  <div class="token-step">
    <span>3</span><p><b>I want to go to New York</b></p>
    <div><em class="picked">this 31%</em><em>. 18%</em><em>with 12%</em><em>next 9%</em></div>
  </div>
  <div class="token-step">
    <span>4</span><p><b>I want to go to New York this</b></p>
    <div><em class="picked">weekend 44%</em><em>summer 20%</em><em>year 11%</em><em>time 7%</em></div>
  </div>
  <div class="token-result"><span>Repeat until the sentence ends</span><b>I want to go to New York this weekend.</b></div>
</div>

<p class="under-note">The percentages are illustrative. The important idea is that the model chooses one token, adds it to the context, and predicts again.</p>

---

# What LLMs Are Good At

<ul class="teaching-list">
  <li><strong>Writing and rewriting:</strong> drafts, summaries, translations, tone changes, and structured notes.</li>
  <li><strong>Explaining and comparing:</strong> break down a concept, compare options, or suggest a plan.</li>
  <li><strong>Finding patterns in context:</strong> connect information across a prompt, document, image, or conversation.</li>
  <li><strong>Generating code as text:</strong> draft HTML, CSS, JavaScript, commands, and explanations.</li>
  <li><strong>Working quickly across many possibilities:</strong> produce alternatives that a person can inspect and refine.</li>
  <li><strong>Still not guaranteed correct:</strong> useful output must be checked against the source, the goal, or the real result.</li>
</ul>

---

# Where Chat-Only LLMs Stop

<div class="chat-before-agent">
  <div class="surface-window chat-surface">
    <div class="surface-top"><span></span><span></span><span></span></div>
    <div class="chat-lines">
      <b>You ask</b>
      <p>Build this landing page and make sure it works on a phone.</p>
      <b>Chat can answer</b>
      <p>It can draft code or describe steps, but it cannot inspect and change your local project by itself.</p>
    </div>
  </div>
  <ul class="teaching-list compact">
    <li>It only sees the context you paste, upload, or attach.</li>
    <li>It cannot automatically inspect the correct project folder.</li>
    <li>It cannot run commands, change files, or observe errors.</li>
    <li>It cannot open the finished page and confirm what rendered.</li>
    <li>It may still sound confident when the answer is incomplete.</li>
  </ul>
</div>

<p class="bridge-line">To move from answering to doing, the model needs tools and a way to use them.</p>

---

# From Chatbot to Agent

<div class="agent-upgrade">
  <div>
    <span>Chatbot</span>
    <b>Answers with text</b>
    <p>Explains, drafts, rewrites, and critiques from the context you provide.</p>
  </div>
  <div class="upgrade-plus">+</div>
  <div>
    <span>Tools</span>
    <b>Can take actions</b>
    <p>Search, read files, run commands, call APIs, use browsers, inspect outputs.</p>
  </div>
  <div class="upgrade-equals">=</div>
  <div>
    <span>Agent</span>
    <b>Works in a loop</b>
    <p>Decides what to do next, uses tools, observes results, and revises.</p>
  </div>
</div>

<!--
This is the central conceptual transition. An agent is not smarter because of a different magic brain; it becomes more useful because it can act through tools and observe results.
-->

---

# What Tool Use Adds

<ul class="teaching-list">
  <li><strong>It can read the actual project:</strong> files, docs, errors, screenshots, and previous work.</li>
  <li><strong>It can search for missing context:</strong> project files, docs, web references, or examples.</li>
  <li><strong>It can run checks:</strong> builds, previews, scripts, tests, and browser inspections.</li>
  <li><strong>It can edit real files:</strong> HTML, CSS, JavaScript, documentation, and configuration.</li>
  <li><strong>It can use connected tools:</strong> APIs, MCP servers, local apps, and design artifacts.</li>
  <li><strong>The tradeoff:</strong> because it can act, humans must set scope and review the output.</li>
</ul>

<!--
This slide is deliberately visual and simple. It gives students a vocabulary for what "agentic" means without naming every product.
-->

---

# What Is a Coding Agent?

<div class="split-figure">
  <ul class="teaching-list compact">
    <li><strong>The LLM is the reasoning engine, but it is not the whole product.</strong></li>
    <li>A coding agent wraps the model in a <strong>harness</strong> that manages files, terminal commands, permissions, context, and history.</li>
    <li>The harness lets the model inspect a project, make changes, observe results, and continue from what happened.</li>
    <li>That surrounding system is why Claude Code and Codex can do more than a chat window with a code answer.</li>
  </ul>
  <div class="harness-figure">
    <div><span>Model</span><b>Reason about the task</b></div>
    <div><span>Harness</span><b>Collect context, choose tools, manage permissions</b></div>
    <div><span>Environment</span><b>Files, terminal, browser, connected services</b></div>
  </div>
</div>

<!--
Connect the abstract agent idea to tools they will actually use. A coding agent is different from chat because it is operating in the workspace.
-->

---

# Prompt, Context, and Harness Engineering

<div class="engineering-layers">
  <div>
    <span>1</span>
    <p><strong>Prompt engineering</strong> improves the request for this turn: the outcome, scope, constraints, and definition of done.</p>
  </div>
  <div>
    <span>2</span>
    <p><strong>Context engineering</strong> controls what the model can see: files, examples, prior decisions, references, and errors.</p>
  </div>
  <div>
    <span>3</span>
    <p><strong>Harness engineering</strong> designs the surrounding system: tool selection, permissions, memory, checkpoints, verification, and recovery.</p>
  </div>
</div>

<p class="under-note">A better prompt helps one request. Better context and a better harness improve the whole working process.</p>

---

# From a Vague Request to a Useful Task

<div class="request-comparison">
  <div class="request-vague">
    <span>Vague request</span>
    <blockquote>"Make this website better."</blockquote>
    <p>The agent has to guess the audience, which files may change, what "better" means, and how the result should be checked.</p>
  </div>
  <div class="request-useful">
    <span>Useful request</span>
    <blockquote>"Read the current <code>index.html</code> and <code>style.css</code>. Improve only the hero for bike commuters. Keep every existing section. Make the product, promise, and CTA visible on the first screen. Check laptop and phone views, then report what changed."</blockquote>
  </div>
</div>

<p class="under-note"><strong>Reusable formula:</strong> outcome + context + constraints + checks.</p>

<!--
Read the useful request once, then point out its four parts. This turns prompt engineering into a repeatable habit instead of a vocabulary word.
-->

---

# Coding Agents We Will Use

<div class="logo-board tool-choice-board">
  <div><img src="./assets/anthropic.svg" alt="Anthropic logo"><span>Claude Code</span></div>
  <div><span class="logo-mark">OpenAI</span><span>Codex</span></div>
</div>

<p class="under-note">You only need one working coding-agent path for Day 2, but knowing both helps you compare workflows.</p>

<!--
Introduce the product names after the category. These are examples of coding agents, not unrelated tools.
-->

---

# Claude Code: The Working Harness

<div class="split-figure">
  <ul class="teaching-list compact">
    <li><strong>Terminal-first:</strong> start <code>claude</code> inside the project folder and keep a working conversation there.</li>
    <li><strong>Project context:</strong> it reads files as needed and can follow persistent project instructions in <code>CLAUDE.md</code>.</li>
    <li><strong>Tools and permissions:</strong> it can edit files, run commands, use MCP servers, and ask before sensitive actions.</li>
    <li><strong>Session control:</strong> commands such as <code>/model</code>, <code>/context</code>, <code>/compact</code>, and <code>/rewind</code> manage long work.</li>
    <li><strong>Recovery:</strong> checkpoints and rewind make it easier to redirect a turn without starting over.</li>
  </ul>
  <div class="agent-terminal claude-terminal">
    <div class="surface-top"><span></span><span></span><span></span></div>
    <pre>$ claude
&gt; Read the brief and current page.
  Improve the hero; keep each section.
  Open the preview and check mobile.
I will inspect, edit, and verify.</pre>
  </div>
</div>

<!--
Keep this operational. It should explain what the commands do, not just list them.
-->

---

# Codex: The Working Harness

<div class="split-figure">
  <ul class="teaching-list compact">
    <li><strong>CLI or desktop app:</strong> open a folder, attach visual references, and keep the task connected to real files.</li>
    <li><strong>Controlled execution:</strong> sandbox and permission settings determine what Codex may read, write, run, or access.</li>
    <li><strong>Tools and extensions:</strong> it can use the terminal, browser, skills, plugins, and MCP connections available to the session.</li>
    <li><strong>Built-in review:</strong> <code>/review</code> asks for a separate pass over the changes before presentation.</li>
    <li><strong>Session control:</strong> <code>/model</code>, <code>/permissions</code>, <code>/status</code>, and saved sessions keep work manageable.</li>
  </ul>
  <div class="agent-terminal codex-terminal">
    <div class="surface-top"><span></span><span></span><span></span></div>
    <pre>$ codex
&gt; Use this design reference and brief.
  Update the page and run the preview.
  Check laptop and phone sizes.
I will inspect the files before editing.</pre>
  </div>
</div>

<!--
This mirrors Claude Code but stays specific to Codex. Emphasize starting in the correct folder.
-->

---

# Why Coding Agents Are Useful

<div class="benefit-grid">
  <div><b>They know the workspace</b><span>They can inspect files instead of guessing from pasted snippets.</span></div>
  <div><b>They can do tedious edits</b><span>They can wire repeated sections, fix CSS, and update docs.</span></div>
  <div><b>They can iterate on errors</b><span>They can read build failures and try a correction.</span></div>
  <div><b>They can check output</b><span>They can run previews, builds, screenshots, and review prompts.</span></div>
</div>

<!--
This is the positive case. Make it clear why students should care before moving into risks.
-->

---

# Where Coding Agents Break

<ul class="teaching-list">
  <li><strong>Wrong context:</strong> it starts in the wrong folder or misses the brief, image, or existing file.</li>
  <li><strong>Vague scope:</strong> "make it better" invites broad changes and generic decisions.</li>
  <li><strong>Plausible mistakes:</strong> code can look convincing while using the wrong API, package, or assumption.</li>
  <li><strong>Weak frontend judgment:</strong> working code may still look generic, crowded, clipped, or off-brand.</li>
  <li><strong>No real verification:</strong> editing files is not the same as opening the page and checking the result.</li>
  <li><strong>Too much or untrusted access:</strong> permissions, MCP servers, skills, or plugins can expose data or change more than intended. Use workshop-approved sources.</li>
</ul>

<!--
Name the practical failure modes before discussing connections. These are the risks students must manage during Day 2.
-->

---

# The Tool Connection Problem

<ul class="teaching-list">
  <li><strong>Built-in tools only cover part of the work:</strong> a coding agent may understand local files and terminal commands, but not every outside app or data source.</li>
  <li><strong>Every external connection used to be custom:</strong> Open Design, documents, browsers, and databases each needed different integration code.</li>
  <li><strong>The same work was repeated:</strong> every agent product had to build and maintain its own version of each connection.</li>
  <li><strong>Available actions were hard to discover:</strong> the agent needed a clear list of what a connected tool could actually do.</li>
  <li><strong>MCP was created as a shared connection standard:</strong> one consistent way for an AI client to discover and call outside capabilities.</li>
</ul>

<!--
This is the direct transition into MCP. The issue here is integration, which is different from the judgment and verification failures on the previous slide.
-->

---

# Why MCP Exists

<div class="mcp-horizontal">
  <div><span>Before</span><b>Custom connector for every tool</b></div>
  <div class="mcp-cable">MCP</div>
  <div><span>After</span><b>Shared way to connect tools</b></div>
</div>

<p class="bridge-line">MCP is like a common adapter: it gives AI apps a standard way to connect to outside tools and data.</p>

<!--
Keep MCP simple. Students do not need protocol details. They need the "common adapter" reason for why MCP appeared.
-->

---

# MCP in Plain English

<div class="mcp-sequence">
  <div><span>1</span><p><strong>The coding agent contains an MCP client.</strong> It connects to an MCP server provided by another tool.</p></div>
  <div><span>2</span><p><strong>The client asks what is available.</strong> The server describes named tools, resources, and the inputs they accept.</p></div>
  <div><span>3</span><p><strong>The agent calls one capability.</strong> Example: <code>get_current_artifact</code> or <code>export_design_prompt</code>.</p></div>
  <div><span>4</span><p><strong>The server returns a structured result.</strong> The agent reads it, decides what to do next, and continues the task.</p></div>
</div>

<p class="under-note">MCP is not the model and not the workflow. It is the agreed connection between an AI client and an outside capability.</p>

<!--
This makes MCP concrete before moving to skills. MCP gives access to tools and data; skills tell the agent how to use a workflow.
-->

---

# MCP Connects Tools. Skills Teach a Process.

<div class="contrast-panel compact-contrast mcp-skill-bridge">
  <div>
    <h2>MCP gives access</h2>
    <p>The agent can ask Open Design for the current artifact, export a prompt, or call another exposed action.</p>
  </div>
  <div>
    <h2>A skill gives instructions</h2>
    <p>The agent learns how to review the hero, compare it with the brief, check mobile fit, and report what should change.</p>
  </div>
</div>

<p class="bridge-line">A connection does not provide taste, order, or quality criteria. That is the gap a skill fills.</p>

<!--
This is the bridge from MCP to skills. MCP answers "how can the agent reach the tool?" Skills answer "how should the agent do this kind of work?"
-->

---

# What Are Skills?

<div class="split-figure">
  <ul class="teaching-list compact">
    <li><strong>A skill is a reusable set of instructions for one kind of task.</strong></li>
    <li>It says <strong>when to use it</strong> and what information the agent needs before starting.</li>
    <li>It gives the <strong>steps in order</strong>, including which tools or references should be used.</li>
    <li>It defines the <strong>quality checks</strong> and the format of the final output.</li>
    <li>It may include examples, templates, scripts, and assets so the agent does not begin from a blank prompt every time.</li>
  </ul>
  <div class="skill-plain-example">
    <p><strong>Without a skill:</strong><br>"Please review this page."</p>
    <p><strong>With a skill:</strong><br>Use the saved landing-page review process, the same checks, and the same report format every time.</p>
  </div>
</div>

<!--
Students should understand skills as a playbook first. The file/folder details are secondary and only there to make the idea concrete.
-->

---

# What a Skill Looks Like

<div class="prompt-card skill-snippet">

```md
---
name: landing-page-review
description: Review a rendered landing page against its brief.
---

Inputs:
- Product brief and target audience
- Rendered page, URL, or screenshots

Process:
1. Open the page at laptop and phone sizes.
2. Compare promise, hierarchy, proof, and CTA with the brief.
3. Record clipping, generic choices, and broken interactions.

Output: Keep / Fix / Check again
Success: no clipping; promise and CTA are clear.
```

</div>

<!--
This should make skills feel concrete. They are a way to preserve a good process so the agent does not start from scratch every time.
-->

---

# Why Skills Matter

<div class="contrast-panel compact-contrast">
  <div>
    <h2>Without a skill</h2>
    <p>The agent guesses the workflow from your prompt. It may skip steps, forget the audience, or give advice in the wrong format.</p>
  </div>
  <div>
    <h2>With a skill</h2>
    <p>The agent follows a saved playbook: expected inputs, order of work, quality checks, and output shape.</p>
  </div>
</div>

<p class="under-note">On Day 2, Superpowers will be our example of a general workflow skill before we add design-specific support.</p>

<!--
This is the bridge into Open Design. Open Design benefits from skills because design work needs a repeatable process, not just free-form generation.
-->

---

# Why Skills Help Open Design

<ul class="teaching-list">
  <li><strong>Design has many hidden decisions:</strong> layout, tone, typography, spacing, imagery, motion, and hierarchy.</li>
  <li><strong>Skills turn those decisions into a workflow:</strong> brief -> direction -> artifact -> critique -> revision.</li>
  <li><strong>Design systems add a contract:</strong> colors, type, voice, components, and brand rules.</li>
  <li><strong>The result is easier to build:</strong> the coding agent gets a clearer artifact instead of a vague idea.</li>
</ul>

<!--
This slide explains why skills are especially useful for Open Design. It prepares students for the Open Design section without making Open Design feel random.
-->

---

# What Is Open Design?

<div class="split-figure wide-figure">
  <ul class="teaching-list compact">
    <li><strong>Open Design is a design-focused workspace built around coding agents.</strong></li>
    <li>Claude Code, Codex, or another agent remains the general engine that reads and writes the files.</li>
    <li>Open Design adds design skills, templates, design systems, visual references, live preview, and critique tools.</li>
    <li>The output is not only a picture: it creates real local artifacts such as HTML pages, prototypes, decks, images, and video.</li>
  <li><strong>For Day 2:</strong> it is the third round, adding design-specific context after the agent-only and Superpowers versions.</li>
  </ul>
  <figure class="online-shot">
    <img src="./assets/open-design-home.png" alt="Open Design home screen">
    <figcaption>Open Design home screen</figcaption>
  </figure>
</div>

<!--
Use this as the main Open Design definition slide. The screenshot makes it feel less abstract.
-->

---

# Open Design Workflow

<div class="od-flow five">
  <div><span>1</span><b>Write the brief</b><p>object, audience, promise, tone, page goal</p></div>
  <div><span>2</span><b>Choose guidance</b><p>skill or template, design system, references</p></div>
  <div><span>3</span><b>Generate the artifact</b><p>real HTML and assets rendered in the preview</p></div>
  <div><span>4</span><b>Review and refine</b><p>critique hierarchy, specificity, mobile fit, and details</p></div>
  <div><span>5</span><b>Continue or export</b><p>keep editing in Open Design or open the files with a coding agent</p></div>
</div>

<!--
This is the practical Open Design loop. Do not say "generate and accept." The artifact must be inspected and handed off.
-->

---

# Open Design Example

<div class="split-figure wide-figure">
  <div class="prompt-card mini-prompt prompt-lines">
    <p><strong>Task</strong>Create a landing page for a compact umbrella.</p>
    <p><strong>Audience</strong>Bike commuters who need one-handed use.</p>
    <p><strong>Promise</strong>Stay dry without slowing down.</p>
    <p><strong>Direction</strong>Practical, urban, reliable; show the product in use.</p>
    <p><strong>Required</strong>Hero, three benefits, proof, product detail, CTA, and one unexpected section.</p>
  </div>
  <figure class="online-shot">
    <img src="./assets/open-design-studio.png" alt="Open Design prototype studio">
    <figcaption>Prototype studio: code, preview, files</figcaption>
  </figure>
</div>

<!--
Keep the example small. This is not yet the full Day 2 build; it shows the kind of prompt students will write.
-->

---

# Put the Pieces Together

<ol class="teaching-list compact">
  <li><strong>The LLM reasons and generates:</strong> it works from the context it receives, but it can still make plausible mistakes.</li>
  <li><strong>Claude Code or Codex provides the harness:</strong> files, terminal commands, permissions, history, and a loop for acting and checking.</li>
  <li><strong>MCP connects outside capabilities:</strong> it gives the agent a shared way to reach another tool or source when needed.</li>
  <li><strong>A skill supplies the process:</strong> steps, examples, constraints, and quality checks for a repeatable kind of work.</li>
  <li><strong>Open Design adds design guidance:</strong> design skills, systems, references, artifact preview, critique, and refinement.</li>
  <li><strong>The team still decides:</strong> people choose the direction, inspect the rendered page, correct it, and explain the result.</li>
</ol>

<p class="under-note">Day 2 makes this visible: agent only -> add a general process -> add design-specific guidance -> compare the pages.</p>

<!--
This distinction prevents confusion. Open Design and coding agents are related, but not the same tool.
-->

---

# Inside a Project Folder

<div class="folder-map">
  <div>
    <span>Terminal</span>
    <b>Open it</b>
    <p>On a Mac, press <strong>Command + Space</strong>, type <strong>Terminal</strong>, and press Return. The Terminal is a text-based way to run commands.</p>
  </div>
  <div>
    <span>Folder</span>
    <b>Find the project</b>
    <p><code>pwd</code> prints the current folder. <code>ls</code> shows its files. <code>cd folder-name</code> moves into another folder.</p>
  </div>
  <div>
    <span>Agent</span>
    <b>Start it here</b>
    <p>Claude Code or Codex uses the folder where it starts as project context. Confirm the folder before asking it to edit anything.</p>
  </div>
</div>

<!--
Make "inside a project" concrete before showing install commands. Many students will confuse the app with the folder it is operating on.
-->

---

# What Is Inside a Simple Web Project?

<div class="file-anatomy">
  <div><code>index.html</code><b>Page content and structure</b><p>Headings, sections, images, links, buttons, and the order of the page.</p></div>
  <div><code>style.css</code><b>Appearance and layout</b><p>Color, typography, spacing, responsive behavior, and what changes at phone width.</p></div>
  <div><code>script.js</code><b>Optional behavior</b><p>Interactions and dynamic changes. A simple landing page may not need this file.</p></div>
  <div><code>assets/</code><b>Supporting files</b><p>Product images, icons, fonts, video, and other media used by the page.</p></div>
</div>

<p class="under-note"><strong>The loop:</strong> the agent edits files in the folder -> the browser renders them -> the team judges the browser result.</p>

<!--
Students do not need to learn HTML syntax here. They only need a mental map of what the files do before an agent starts creating them.
-->

---

# Claude Code: Install and Start

<ul class="teaching-list compact command-list">
  <li><code>curl -fsSL https://claude.ai/install.sh | bash</code> installs Claude Code on macOS, Linux, or WSL.</li>
  <li><code>cd path/to/project</code> moves your terminal into the project folder.</li>
  <li><code>claude</code> starts an interactive Claude Code session in that folder.</li>
  <li>On first use, choose subscription sign-in or the API-key path provided for the workshop.</li>
  <li><code>claude "explain this project structure"</code> sends a one-shot task from the terminal.</li>
  <li><code>/init</code> can create a starter instruction file for this project folder.</li>
  <li><code>/doctor</code> checks install and runtime issues when setup feels broken.</li>
</ul>

<!--
This is the Claude Code setup tutorial slide. Keep it operational and command-first.
-->

---

# Codex: Install and Start

<ul class="teaching-list compact command-list">
  <li><code>curl -fsSL https://chatgpt.com/codex/install.sh | sh</code> installs Codex CLI on macOS or Linux.</li>
  <li><code>cd path/to/project</code> moves your terminal into the project folder.</li>
  <li><code>codex</code> starts the Codex terminal interface in that folder.</li>
  <li><code>codex login</code> opens the ChatGPT sign-in path; API-key sign-in is shown on the access slides.</li>
  <li><code>/init</code> creates a small instruction file for this project folder.</li>
  <li><code>/status</code> shows the current model, directory, permissions, and session settings.</li>
  <li><code>/review</code> asks a second pass to inspect the current changes.</li>
</ul>

<!--
This is the Codex setup tutorial slide. Keep the commands short enough for students to copy.
-->

---

# Open Design: Install and Start

<ol class="teaching-list compact">
  <li><strong>Download and open the desktop app:</strong> start at <code>open-design.ai</code>.</li>
  <li><strong>Create or open a project:</strong> the project keeps the conversation, design files, and generated artifacts together.</li>
  <li><strong>Choose an execution mode in Settings:</strong> use a detected local agent such as Claude Code or Codex, or choose API mode.</li>
  <li><strong>If using API mode:</strong> choose Anthropic, OpenAI, Google, Azure, or another supported provider and paste the matching key.</li>
  <li><strong>Choose a skill and design system:</strong> for Day 2, start with a web or landing-page skill and a visual direction.</li>
  <li><strong>Send a small test brief:</strong> confirm that text streams, files appear, and the artifact renders in the preview.</li>
</ol>

<!--
Show Open Design as a practical setup path, not only a concept. Mention both GUI and MCP because teams may use either.
-->

---

# Choose an Access Path

<ul class="teaching-list">
  <li><strong>If you already have a supported subscription:</strong> use the normal sign-in flow for Claude Code or Codex.</li>
  <li><strong>If you do not have a subscription:</strong> the instructor will provide a temporary workshop API key privately.</li>
  <li><strong>Claude Code CLI:</strong> accepts Anthropic API access through <code>ANTHROPIC_API_KEY</code>.</li>
  <li><strong>Codex CLI and desktop app:</strong> both support ChatGPT sign-in or an OpenAI API key for local work.</li>
  <li><strong>Open Design:</strong> can use an installed local agent or a provider API key entered in Settings.</li>
  <li><strong>Use only the assigned path:</strong> subscription usage and API usage follow different accounts and billing.</li>
</ul>

<!--
The user specifically asked for API method, not only login. Emphasize privacy and one access path at a time.
-->

---

# API-Key Setup by Tool

<div class="access-steps">
  <div><span>Claude Code CLI</span><p>In a private terminal, run <code>export ANTHROPIC_API_KEY="..."</code>, then start <code>claude</code>. Use <code>/status</code> to confirm the active credential.</p></div>
  <div><span>Codex CLI or app</span><p>CLI: <code>printenv OPENAI_API_KEY | codex login --with-api-key</code>. Desktop app: choose <strong>Sign in another way</strong>, enter the key, and continue.</p></div>
  <div><span>Open Design</span><p>Open <strong>Settings -> Execution mode</strong>, choose the provider API mode, paste the matching key, save it, and send a small test prompt.</p></div>
</div>

<p class="under-note">Never put a key in a prompt, project file, screenshot, GitHub, shared note, or slide. Workshop keys are temporary and should not be reused elsewhere.</p>

---

# Tool Check: Does Everyone Have One Working Path?

<ul class="teaching-list checklist">
  <li>Open Design opens and can create or open a project.</li>
  <li>Claude Code or Codex starts inside a test folder.</li>
  <li>Subscription login or the workshop API key is accepted.</li>
  <li>A small test prompt returns a response without an authentication error.</li>
  <li><strong>Pause here:</strong> ask for help now before we move into commands and the final readiness test.</li>
</ul>

---

# Basic Commands: Session Control

<div class="command-table">
  <div><code>/model</code><span>Choose the model. In Codex, this can also include reasoning effort when available.</span></div>
  <div><code>/effort</code><span>Claude Code: adjust reasoning effort. Higher effort is slower but better for harder changes.</span></div>
  <div><code>/compact</code><span>Summarize earlier conversation to free context during a long session.</span></div>
  <div><code>/context</code><span>Claude Code: inspect what is filling the context window.</span></div>
  <div><code>/status</code><span>Check model, access path, permissions, and session state.</span></div>
</div>

<!--
Separate session-control commands from project-control commands so the reference slide stays readable.
-->

---

# Basic Commands: During Work

<div class="command-table">
  <div><code>/mcp</code><span>Inspect MCP servers and confirm Open Design or other tools are connected.</span></div>
  <div><code>/init</code><span>Create a small instruction file so the agent remembers how this project should be handled.</span></div>
  <div><code>/review</code><span>Codex: run a separate review pass before the team presents the result.</span></div>
  <div><code>Esc Esc</code><span>Claude Code: rewind to an earlier checkpoint; <code>/rewind</code> opens the same control.</span></div>
  <div><code>/clear</code><span>Claude Code: start fresh on a new task. In Codex, use <code>/new</code>.</span></div>
</div>

<!--
This slide gives students friendly controls during work. Avoid Git/repo language; the audience needs project and review habits.
-->

---

# When the Agent Goes the Wrong Direction

<ol class="teaching-list compact">
  <li><strong>Stop the current action:</strong> use the tool's stop or interrupt control before it makes more changes.</li>
  <li><strong>Ask for a report:</strong> "Do not edit anything else. List the files changed and summarize what you did."</li>
  <li><strong>Inspect the evidence:</strong> confirm the folder, open the page, and identify the first incorrect change.</li>
  <li><strong>Recover:</strong> rewind to an earlier checkpoint, undo the incorrect change, or start a clean task if the context is confused.</li>
  <li><strong>Continue narrowly:</strong> describe one observed problem, one desired result, and what must stay unchanged.</li>
</ol>

<div class="recovery-prompt"><strong>Useful redirect:</strong> "The hero changed correctly, but the other sections were removed. Restore those sections, keep the new hero, and show me the preview before changing anything else."</div>

<!--
This is the recovery procedure students should use during Day 2. Demonstrate it once instead of expecting them to remember individual commands.
-->

---

# Five-Minute Readiness Test

<ol class="teaching-list compact">
  <li><strong>Make a safe test folder:</strong> <code>mkdir agent-lab-test</code> and then <code>cd agent-lab-test</code>.</li>
  <li><strong>Start one agent:</strong> run <code>claude</code> or <code>codex</code>.</li>
  <li><strong>Give one tiny task:</strong> "Create an <code>index.html</code> page that says Setup works. Tell me how to preview it."</li>
  <li><strong>Inspect the files:</strong> ask what changed and confirm the file exists in the test folder.</li>
  <li><strong>Open the result:</strong> follow the preview instruction and verify the words appear in a browser.</li>
</ol>

<p class="under-note">If this works, the student has completed the full Day 2 loop once: folder -> agent -> file -> browser.</p>

---

# Day 2 Preview

<div class="day2-preview">
  <div><span>01</span><b>Write one product brief</b></div>
  <div><span>02</span><b>Build with the agent only</b></div>
  <div><span>03</span><b>Add Superpowers</b></div>
  <div><span>04</span><b>Add Open Design</b></div>
  <div><span>05</span><b>Show three versions</b></div>
</div>

<p class="under-note">The object and brief stay the same. Each round changes one layer of support so the difference is easier to see.</p>

<!--
This connects fundamentals and setup to the workshop. It should be simple and easy to remember.
-->

---

# Setup Check Before Day 2

<ul class="teaching-list checklist">
  <li><strong>Open Design:</strong> can you open the app or use the web path?</li>
  <li><strong>Claude Code or Codex:</strong> can you run at least one coding agent inside a project folder?</li>
  <li><strong>API access:</strong> do you know whether you are using login, <code>ANTHROPIC_API_KEY</code>, or <code>OPENAI_API_KEY</code>?</li>
  <li><strong>Local preview:</strong> can you open a project in a browser and refresh changes?</li>
  <li><strong>Safety:</strong> do not paste keys into prompts, slides, screenshots, GitHub, or shared docs.</li>
</ul>

<!--
This is the practical readiness slide after the tutorials.
-->

---

# Day 1 Links

<div class="link-grid compact-links">
  <a href="https://open-design.ai">open-design.ai</a>
  <a href="https://github.com/nexu-io/open-design">nexu-io/open-design</a>
  <a href="https://code.claude.com/docs/en/authentication">Claude Code auth</a>
  <a href="https://code.claude.com/docs/en/commands">Claude commands</a>
  <a href="https://developers.openai.com/codex/cli">Codex CLI docs</a>
  <a href="https://developers.openai.com/codex/cli/slash-commands">Codex commands</a>
  <a href="https://console.anthropic.com/settings/keys">Anthropic API keys</a>
  <a href="https://platform.openai.com/api-keys">OpenAI API keys</a>
</div>

---

# Questions + Setup Clinic

<div class="handoff-stage">
  <div>
    <p class="kicker">End of Day 1</p>
    <h2>Stay until one path works.</h2>
  </div>
  <ul class="teaching-list compact">
    <li>Open Design opens and can start a project.</li>
    <li>Claude Code or Codex starts inside a folder.</li>
    <li>Login or API access is confirmed with <code>/status</code>.</li>
    <li>The five-minute readiness page opens in a browser.</li>
    <li>Ask for individual help before leaving.</li>
  </ul>
</div>

<!--
Pause the formal presentation here. Work through the room one student at a time and verify a complete path before Day 2.
-->

---

<section class="hero-slide">
  <div class="hero-copy">
    <p class="kicker">Day 2 Build Lab</p>
    <h1>Agentic Prototyping</h1>
    <p>Pick an object. Design a landing page. Build it with a coding agent. Show the result.</p>
  </div>
  <div class="hero-art">
    <div class="browser-frame">
      <div class="browser-top"><span></span><span></span><span></span></div>
      <div class="product-page">
        <div class="product-visual"></div>
        <div class="product-lines">
          <b></b><b></b><b></b>
        </div>
        <button>Launch</button>
      </div>
    </div>
    <div class="flow-chip one">Object</div>
    <div class="flow-chip two">Design</div>
    <div class="flow-chip three">Code</div>
  </div>
</section>

<!--
Day 2 is the hands-on build day.
-->

---

# Today's Goal

<div class="statement-grid">
  <div class="statement-card hot">
    <p class="kicker">Start with</p>
    <h2>An ordinary object</h2>
  </div>
  <div class="statement-arrow">-></div>
  <div class="statement-card cool">
    <p class="kicker">End with</p>
    <h2>A working product landing page</h2>
  </div>
</div>

<p class="under-note">Four teams of two will define the product, create a visual direction, build the page, check it in a browser, and present what they learned.</p>

---

# Day 2 Schedule

<ol class="teaching-list compact">
  <li><strong>9:00-9:20:</strong> form teams, draw an object, define the angle, and complete one product brief.</li>
  <li><strong>9:20-9:45:</strong> Round 1 - build directly with Claude Code or Codex.</li>
  <li><strong>9:45-10:00:</strong> one-minute baseline shares and quick discussion.</li>
  <li><strong>10:00-10:15:</strong> install or enable Superpowers and start a clean second folder.</li>
  <li><strong>10:15-11:00:</strong> Round 2 - use the same brief with Superpowers.</li>
  <li><strong>11:00-11:20:</strong> compare Versions 1 and 2, then share what changed.</li>
  <li><strong>11:20-12:00:</strong> lunch for about 40 minutes; the exact return time will be announced.</li>
  <li><strong>12:00-1:25:</strong> Open Design walkthrough and Round 3 final build.</li>
  <li><strong>1:25-1:45:</strong> browser QA and final comparison preparation.</li>
  <li><strong>1:45-2:20:</strong> four team demos and closing discussion. Open studio can continue until 3:00.</li>
</ol>

---

# Teams

<div class="team-grid">
  <div>
    <p class="kicker">8 people</p>
    <h2>4 teams of 2</h2>
    <p>Small enough that both people stay active and can trade the keyboard naturally.</p>
  </div>
  <div>
    <p class="kicker">Working style</p>
    <h2>One screen, two voices</h2>
    <p>Talk first, drive one tool at a time, and review every output together.</p>
  </div>
</div>

---

# How Teams Work

<ol class="teaching-list compact">
  <li><strong>Decide together:</strong> agree on object, audience, pain, promise, and CTA before opening a tool.</li>
  <li><strong>Say the intent:</strong> explain what the next output should accomplish and why.</li>
  <li><strong>One person drives:</strong> one person types or clicks while the other watches the story and result.</li>
  <li><strong>Stop after each output:</strong> choose accept, revise, simplify, or hand off before sending another prompt.</li>
  <li><strong>Rotate at checkpoints:</strong> switch after the brief, selected design, first working page, and QA.</li>
  <li><strong>Prepare the demo evidence:</strong> keep the brief, key prompt, artifact reference, working preview, and one correction ready on the team laptop.</li>
</ol>

---

# Random Object Draw

<div class="object-bank">
  <span>desk lamp</span>
  <span>doorstop</span>
  <span>lint roller</span>
  <span>ice cube tray</span>
  <span>tape dispenser</span>
  <span>lunchbox</span>
  <span>umbrella</span>
  <span>plant pot</span>
  <span>extension cord</span>
  <span>shower squeegee</span>
  <span>whiteboard marker</span>
  <span>folding stool</span>
</div>

<p class="under-note">Draw quickly. A strange combination of object and audience is useful because the lesson is creating the angle, not finding a perfect product.</p>

---

# Object Selection Rules

<ul class="teaching-list">
  <li><strong>Choose quickly:</strong> the object is raw material, not the project itself.</li>
  <li><strong>Keep it physical:</strong> ordinary objects are easier to visualize and turn into page sections.</li>
  <li><strong>Narrow broad categories:</strong> "phone" is too broad; "alarm clock for deep sleepers" gives the team somewhere to start.</li>
  <li><strong>Add one twist:</strong> choose a specific audience, situation, material, constraint, or personality.</li>
  <li><strong>Prototype the story:</strong> this is not a manufacturing plan and the claims do not need to survive a board meeting.</li>
</ul>

---

# Find the Angle

<ul class="teaching-list">
  <li><strong>Audience:</strong> who exactly is this for?</li>
  <li><strong>Situation:</strong> when and where does the annoying moment happen?</li>
  <li><strong>Pain:</strong> what is inconvenient, slow, embarrassing, messy, or unreliable?</li>
  <li><strong>Promise:</strong> what changes after using the product?</li>
  <li><strong>Personality:</strong> should it feel practical, playful, technical, calm, premium, or strange?</li>
  <li><strong>Proof + action:</strong> what makes the promise believable, and what should the visitor do?</li>
</ul>

---

# Angle Examples

<ul class="teaching-list compact">
  <li><strong>Doorstop -> student podcasters:</strong> a silent weighted stop that prevents surprise interruptions.</li>
  <li><strong>Lint roller -> black-clothes commuters:</strong> a pocket-sized reset before class, work, or a date.</li>
  <li><strong>Ice cube tray -> home baristas:</strong> coffee-shaped cubes that keep iced drinks strong instead of watery.</li>
  <li><strong>Tape dispenser -> small online shops:</strong> one-handed packing for crowded kitchen-table businesses.</li>
  <li><strong>Lunchbox -> hospital nurses:</strong> leakproof meals that survive long shifts and tiny shared fridges.</li>
  <li><strong>Whiteboard marker -> tutors:</strong> bold color, low odor, and a cap that cannot quietly disappear.</li>
</ul>

---

# Product Brief Worksheet

<div class="prompt-card code-prompt">

```text
Object:
Audience:
Situation:
Pain:
Promise:
Tone:
Proof:
CTA:
Must show on page:
```

</div>

<p class="under-note">Do not open Open Design until both teammates can explain these lines in plain language.</p>

---

# What We Are Comparing

<div class="day2-preview">
  <div><span>01</span><b>One product brief</b></div>
  <div><span>02</span><b>Agent only</b></div>
  <div><span>03</span><b>Agent + Superpowers</b></div>
  <div><span>04</span><b>Agent + Open Design</b></div>
  <div><span>05</span><b>Three-version demo</b></div>
</div>

<p class="under-note">This is not a competition between models. Each team keeps its agent and brief stable so the workflow difference is visible.</p>

---

# Comparison Rules

<ul class="teaching-list">
  <li><strong>Same product brief:</strong> object, audience, pain, promise, tone, proof, CTA, and required sections stay the same.</li>
  <li><strong>Same agent and model:</strong> a team may use Claude Code or Codex, but should not switch between rounds.</li>
  <li><strong>Clean folder each time:</strong> every version begins separately so old code does not influence the next result.</li>
  <li><strong>No design reference before Round 3:</strong> Open Design is intentionally introduced only in the final round.</li>
  <li><strong>Keep evidence:</strong> save the prompt, screenshot, preview, time used, and one correction for each version.</li>
</ul>

<p class="under-note">This is a classroom comparison, not a scientific benchmark. The goal is to notice what each workflow changes.</p>

---

# Landing Page Requirements

<ol class="teaching-list compact">
  <li><strong>Hero:</strong> product name, one-sentence promise, visible product cue, and primary CTA.</li>
  <li><strong>Benefits:</strong> three audience-specific reasons the object matters.</li>
  <li><strong>Details or proof:</strong> features, materials, workflow, quote, metric, use case, or comparison.</li>
  <li><strong>One creative section:</strong> an interaction or visual idea that could only belong to this product.</li>
  <li><strong>Final CTA:</strong> repeat one clear action after the visitor understands the value.</li>
  <li><strong>Responsive behavior:</strong> readable laptop and phone layouts with no clipping or overlap.</li>
</ol>

---

# Keep the Three Versions Separate

<div class="prompt-card code-prompt">

```text
team-product/
  01-baseline/
  02-superpowers/
  03-open-design/
  brief.txt
```

</div>

<ul class="teaching-list compact">
  <li><strong>Copy the same <code>brief.txt</code> into each round.</strong></li>
  <li>Open the coding agent inside only the folder for the current round.</li>
  <li>Do not copy generated HTML or CSS from an earlier version.</li>
  <li>Keep each preview available so the final comparison is immediate.</li>
</ul>

---

# Before Round 1

<div class="workshop-readiness">
  <section>
    <h2>Each team needs</h2>
    <ul class="teaching-list compact">
      <li>One completed product brief.</li>
      <li>Three clearly named version folders.</li>
      <li>One working Claude Code or Codex path.</li>
      <li>A local browser preview method.</li>
    </ul>
  </section>
  <section>
    <h2>If a tool fails</h2>
    <ul class="teaching-list compact">
      <li>After five minutes blocked, ask for help.</li>
      <li>Use the instructor agent path if access fails.</li>
      <li>Keep the build to static HTML/CSS.</li>
      <li>Nothing needs to be submitted or deployed.</li>
    </ul>
  </section>
</div>

---
layout: section
---

<div class="section-mark">Day 2 / Round 1</div>
<h1>Build with the Coding Agent Only</h1>
<p>Use a reasonable brief and a direct prompt. Superpowers and Open Design are not used yet.</p>

---

# Round 1: Direct Prompt

<div class="prompt-card code-prompt">

```text
Build a responsive static landing page for this product.

[Paste the completed product brief.]

Use index.html and style.css.
Include a hero, three benefits, details or proof,
one product-specific creative section, and a final CTA.
Open or preview the page and tell us what you checked.
```

</div>

<p class="under-note">This is a fair baseline, not an intentionally bad prompt. Every later round starts from this same request.</p>

---

# Round 1: Step by Step

<ol class="teaching-list compact">
  <li><strong>Open <code>01-baseline</code>:</strong> confirm the agent is working inside the correct empty folder.</li>
  <li><strong>Start the same agent and model</strong> the team will use for all three rounds.</li>
  <li><strong>Paste the direct prompt:</strong> include the completed brief without adding a design reference.</li>
  <li><strong>Let it build:</strong> answer only essential questions and allow one specific correction.</li>
  <li><strong>Stop at 25 minutes:</strong> open the page even if the agent says it is unfinished.</li>
  <li><strong>Save evidence:</strong> screenshot the first screen and note what the agent actually checked.</li>
</ol>

---

# Check the Baseline in the Browser

<ul class="teaching-list checklist">
  <li><strong>Can you identify the object, audience, and promise in five seconds?</strong></li>
  <li><strong>Are the required sections present?</strong></li>
  <li><strong>Does the first screen show the product, promise, and CTA?</strong></li>
  <li><strong>Does it work at phone width?</strong></li>
  <li><strong>What feels generic, missing, clipped, or confusing?</strong></li>
  <li><strong>What did the agent verify, and what did it only claim?</strong></li>
</ul>

---

# Round 1 Share

<div class="handoff-stage">
  <div>
    <p class="kicker">60 seconds per team</p>
    <h2>Show the baseline.</h2>
  </div>
  <ol class="teaching-list compact">
    <li>State the object, audience, and promise.</li>
    <li>Show the first screen and creative section.</li>
    <li>Name one thing that worked.</li>
    <li>Name one problem the direct build did not solve.</li>
  </ol>
</div>

<p class="under-note">Do not fix everything yet. Version 1 must remain visible for the later comparison.</p>

---
layout: section
---

<div class="section-mark">Day 2 / Round 2</div>
<h1>Add Superpowers</h1>
<p>Use the same brief in a clean folder and observe what changes when the agent follows a general development workflow.</p>

---

# What Superpowers Changes

<ul class="teaching-list">
  <li><strong>It may pause before coding:</strong> the agent can ask questions and clarify what should be built.</li>
  <li><strong>It adds a repeatable process:</strong> brainstorming, planning, implementation, review, and verification.</li>
  <li><strong>It makes checks more explicit:</strong> the agent is encouraged to gather evidence before declaring success.</li>
  <li><strong>It does not automatically add design taste:</strong> a stronger process may still produce an ordinary-looking page.</li>
  <li><strong>Our question:</strong> does the workflow improve decisions, completeness, and verification compared with Version 1?</li>
</ul>

---

# Install or Enable Superpowers

<div class="command-table">
  <div><code>Claude Code</code><span>Run <strong>/plugin install superpowers@claude-plugins-official</strong>.</span></div>
  <div><code>Codex App</code><span>Open <strong>Plugins</strong>, find <strong>Superpowers</strong> in Coding, and click <strong>+</strong>.</span></div>
  <div><code>Codex CLI</code><span>Run <strong>/plugins</strong>, search for <strong>Superpowers</strong>, then choose <strong>Install Plugin</strong>.</span></div>
  <div><code>After install</code><span>Start a new agent session inside <strong>02-superpowers</strong>. Restart the app or CLI if the plugin is not discovered.</span></div>
</div>

<p class="under-note">Install only from the official marketplace or <strong>obra/superpowers</strong>. The plugin is installed separately for each coding-agent tool.</p>

---

# Round 2: Same Brief, Clean Folder

<ol class="teaching-list compact">
  <li><strong>Open <code>02-superpowers</code>:</strong> do not copy Version 1 files into it.</li>
  <li><strong>Start the same model:</strong> the only intended change is the added workflow skill.</li>
  <li><strong>Paste the exact Round 1 prompt and brief.</strong></li>
  <li><strong>Answer from the brief:</strong> if the agent asks questions, do not invent a new audience or product direction.</li>
  <li><strong>Let the workflow happen:</strong> notice whether it brainstorms, plans, divides work, reviews, or verifies.</li>
  <li><strong>Stop at 45 minutes:</strong> open the page and save the same evidence as Version 1.</li>
</ol>

---

# What to Notice During Round 2

<div class="contrast-panel compact-contrast">
  <div>
    <h2>Process evidence</h2>
    <p>Questions asked, plan quality, smaller tasks, explanations, review steps, and browser verification.</p>
  </div>
  <div>
    <h2>Page evidence</h2>
    <p>Product clarity, required sections, responsive behavior, creative section, visual hierarchy, and remaining problems.</p>
  </div>
</div>

<p class="under-note">A longer answer is not automatically better. Look for decisions and checks that changed the artifact.</p>

---

# Compare Versions 1 and 2

<div class="command-table">
  <div><code>Before coding</code><span>Did the agent ask useful questions or create a plan?</span></div>
  <div><code>During coding</code><span>Did it work in smaller steps or explain more clearly?</span></div>
  <div><code>Verification</code><span>Did it actually open and inspect the result?</span></div>
  <div><code>Completeness</code><span>Which required sections or behaviors improved?</span></div>
  <div><code>Visual quality</code><span>Did the page become more specific, or mainly more organized?</span></div>
  <div><code>Tradeoff</code><span>What improved, and what became slower or more complicated?</span></div>
</div>

---

# Round 2 Share

<div class="handoff-stage">
  <div>
    <p class="kicker">90 seconds per team</p>
    <h2>Show Versions 1 and 2.</h2>
  </div>
  <ol class="teaching-list compact">
    <li>Show both first screens side by side.</li>
    <li>Name one process difference.</li>
    <li>Name one visible improvement or regression.</li>
    <li>Say whether the skill changed design quality, development quality, or both.</li>
  </ol>
</div>

---
layout: section
---

<div class="section-mark">About 40 Minutes</div>
<h1>Lunch Break</h1>
<p>Return at ________. Keep Versions 1 and 2 unchanged and leave both preview instructions noted.</p>

---
layout: section
---

<div class="section-mark">Day 2 / Round 3</div>
<h1>Add Open Design</h1>
<p>Use the same brief again, add design-specific guidance and a visible artifact, then create the final version.</p>

---

# What Open Design Adds

<ul class="teaching-list">
  <li><strong>Design-specific guidance:</strong> skills, templates, design systems, references, and critique.</li>
  <li><strong>A visible direction before final coding:</strong> hierarchy, typography, color, imagery, spacing, and product signal.</li>
  <li><strong>A rendered artifact:</strong> the team can judge a real page instead of describing a style from memory.</li>
  <li><strong>A stronger handoff:</strong> the final coding pass receives the brief plus concrete visual decisions.</li>
  <li><strong>Our question:</strong> what changes when the agent receives domain-specific design context?</li>
</ul>

---

# Open Design: Step by Step

<ol class="teaching-list compact">
  <li><strong>Start from the unchanged brief:</strong> object, audience, pain, promise, tone, proof, CTA, and sections.</li>
  <li><strong>Create one team project</strong> named after the object.</li>
  <li><strong>Choose useful guidance:</strong> a landing-page skill plus a visual direction that fits the audience.</li>
  <li><strong>Generate a buildable artifact:</strong> ask for responsive HTML/CSS rather than an imaginary full platform.</li>
  <li><strong>Open the preview:</strong> judge the real first screen, page structure, and phone fit.</li>
  <li><strong>Revise once or twice:</strong> stop when the visual direction is clear enough for the final build.</li>
</ol>

---

# Open Design: The Click Path

<div class="od-clickthrough">
  <figure class="online-shot od-ui-shot">
    <img src="./assets/open-design-studio.png" alt="Open Design Studio showing project files and a rendered prototype preview">
    <figcaption>Studio: conversation, project files, and rendered artifact</figcaption>
  </figure>
  <ol class="teaching-list compact">
    <li><strong>Home:</strong> start and name one project.</li>
    <li><strong>Skill:</strong> choose a prototype or landing-page workflow.</li>
    <li><strong>Design system:</strong> choose one visual direction for the audience.</li>
    <li><strong>Brief:</strong> paste the completed worksheet and generate.</li>
    <li><strong>Studio:</strong> open Preview and Files; judge the artifact, not only the chat.</li>
    <li><strong>Continue:</strong> revise the artifact or open its files with the coding agent.</li>
  </ol>
</div>

---

# Reference: Open Design Prompt

<div class="prompt-card">

```text
Create a landing-page direction from this product brief:

[Paste the same brief used in Rounds 1 and 2.]

Include hero, benefits, details or proof,
one product-specific creative section, and final CTA.
Choose a visual direction that fits the audience and tone.
Keep the result implementable as responsive HTML/CSS.
```

</div>

---

# Review the Open Design Output

<ul class="teaching-list">
  <li><strong>Five-second message:</strong> can someone identify the object, audience, and promise immediately?</li>
  <li><strong>Visual fit:</strong> do type, color, imagery, spacing, and tone support this audience?</li>
  <li><strong>Page structure:</strong> are the required sections present and clearly ordered?</li>
  <li><strong>Specificity:</strong> what could only belong to this product instead of any startup?</li>
  <li><strong>Buildability:</strong> can the team continue or reproduce the direction with straightforward HTML/CSS?</li>
  <li><strong>One correction:</strong> name the observed problem and the result you want before regenerating.</li>
</ul>

---

# From Open Design to the Final Build

<div class="contrast-panel compact-contrast">
  <div>
    <h2>Continue from its files</h2>
    <p>Use the Open Design artifact as the starting code inside the final version and ask the coding agent to complete and verify it.</p>
  </div>
  <div>
    <h2>Hand off the direction</h2>
    <p>Open <strong>03-open-design</strong> and provide the artifact, screenshot, preserved choices, brief, sections, and known issue.</p>
  </div>
</div>

<p class="under-note">Choose one path. Do not rebuild from memory while leaving the selected design behind.</p>

---

# Round 3: Coding Agent Prompt

<div class="prompt-card code-prompt">

```text
Build the final responsive landing page from this handoff.

Product brief: [same brief]
Open Design artifact or screenshot: [reference]
Visual choices to preserve: [type, color, hierarchy, imagery]
Known issue to correct: [observed problem]

Include all required sections and the creative section.
Check laptop and phone layouts in the browser.
Report files changed, preview command, and evidence checked.
```

</div>

---

# Round 3: Final Build Steps

<ol class="teaching-list compact">
  <li><strong>Open the final folder or artifact files.</strong></li>
  <li><strong>Give the coding agent both kinds of context:</strong> the unchanged brief and selected visual direction.</li>
  <li><strong>Build a complete simple version first:</strong> preserve the Open Design hierarchy before adding polish.</li>
  <li><strong>Open the browser:</strong> inspect the artifact before sending another broad prompt.</li>
  <li><strong>Make evidence-based corrections:</strong> fix observed problems one at a time.</li>
  <li><strong>Stop at 1:25:</strong> a complete, explainable page matters more than another decorative turn.</li>
</ol>

---

# Browser QA: Step by Step

<ol class="teaching-list compact">
  <li><strong>Open the actual preview:</strong> do not judge only the files or agent summary.</li>
  <li><strong>Check the first screen:</strong> object, promise, CTA, product cue, and a hint of the next section.</li>
  <li><strong>Check the full page:</strong> required sections are present and the story progresses clearly.</li>
  <li><strong>Check phone width:</strong> no horizontal scroll, overlapping text, tiny controls, or clipped sections.</li>
  <li><strong>Check interaction:</strong> buttons, links, hover states, and the creative section behave as expected.</li>
  <li><strong>Give evidence back:</strong> name what you saw, where it happened, and the result you want.</li>
</ol>

---

# Coding Agent Pitfalls

<ul class="teaching-list">
  <li><strong>Wrong folder:</strong> stop if the agent is reading or writing outside the current version.</li>
  <li><strong>Version contamination:</strong> do not copy Version 1 or 2 code into a later round.</li>
  <li><strong>Unexplained changes:</strong> ask what files changed and why before another broad instruction.</li>
  <li><strong>Design drift:</strong> remind the agent which Open Design choices must remain.</li>
  <li><strong>Secrets in context:</strong> never paste API keys into prompts, files, screenshots, or shared notes.</li>
  <li><strong>"Done" without evidence:</strong> the page is not done until the team sees it work in the browser.</li>
</ul>

---

# Definition of Done

<ul class="teaching-list">
  <li><strong>Story:</strong> product, audience, pain, promise, and CTA are specific and consistent.</li>
  <li><strong>Structure:</strong> hero, benefits, details or proof, creative section, and final CTA are present.</li>
  <li><strong>First screen:</strong> product signal, promise, CTA, and a hint of the next section are visible.</li>
  <li><strong>Responsive:</strong> laptop and phone views have no overlap, clipping, horizontal scroll, or unreadable controls.</li>
  <li><strong>Accessible:</strong> readable contrast, clear labels, image descriptions, and visible keyboard focus.</li>
  <li><strong>Comparison ready:</strong> Versions 1, 2, and 3 can all be opened and explained.</li>
</ul>

---

# Quick Reference While Building

<div class="command-table">
  <div><code>pwd / ls / cd</code><span>Confirm the current folder, inspect files, and enter the correct version.</span></div>
  <div><code>claude / codex</code><span>Start the selected coding agent in the current folder.</span></div>
  <div><code>/status</code><span>Check the model, access path, permissions, context, and session state.</span></div>
  <div><code>/model</code><span>Keep the same model across all three rounds.</span></div>
  <div><code>/compact</code><span>Summarize a long conversation while keeping the important context.</span></div>
  <div><code>/plugins</code><span>Open Codex plugin search when installing Superpowers.</span></div>
</div>

---

# Compare All Three Versions

<div class="command-table">
  <div><code>Product clarity</code><span>How quickly can someone understand the object, audience, and promise?</span></div>
  <div><code>Visual direction</code><span>How specific and coherent are hierarchy, typography, color, imagery, and spacing?</span></div>
  <div><code>Development process</code><span>What questions, plans, steps, and reviews happened before completion?</span></div>
  <div><code>Browser evidence</code><span>What was actually previewed, tested, and corrected?</span></div>
  <div><code>Time and effort</code><span>How long did the round take, and how many human corrections were needed?</span></div>
  <div><code>Human judgment</code><span>Which important decisions still came from the team?</span></div>
</div>

---

# Resources for the Build

<div class="link-grid compact-links">
  <a href="https://github.com/obra/superpowers">Superpowers</a>
  <a href="https://open-design.ai">Open Design</a>
  <a href="https://github.com/nexu-io/open-design/tree/main/skills">Open Design skills</a>
  <a href="https://github.com/nexu-io/open-design/tree/main/design-systems">Open Design systems</a>
  <a href="https://code.claude.com/docs/en/overview">Claude Code docs</a>
  <a href="https://code.claude.com/docs/en/skills">Claude Code skills</a>
  <a href="https://developers.openai.com/codex/cli">Codex CLI docs</a>
  <a href="https://developers.openai.com/codex/skills">Codex skills</a>
</div>

<p class="under-note">Use official marketplaces and repositories. Do not install a similarly named plugin from an unknown source.</p>

---

# Prepare the Final Demo

<ul class="teaching-list checklist">
  <li><strong>Open all three versions before your team is called.</strong></li>
  <li><strong>Keep the same brief visible.</strong></li>
  <li><strong>Select one screenshot or first screen from each version.</strong></li>
  <li><strong>Choose one process difference and one visual difference to explain.</strong></li>
  <li><strong>Show one browser problem the team corrected.</strong></li>
  <li><strong>Both teammates know which part they will present.</strong></li>
</ul>

---
layout: section
---

<div class="section-mark">Team Demos</div>
<h1>Show the Three Versions</h1>
<p>Four teams. Five minutes each. Keep every preview open before speaking.</p>

---

# Five Minutes Per Team

<ol class="teaching-list compact">
  <li><strong>0:00-0:40 / Brief:</strong> object, audience, pain, and promise.</li>
  <li><strong>0:40-1:25 / Version 1:</strong> show the direct coding-agent result and its main limitation.</li>
  <li><strong>1:25-2:10 / Version 2:</strong> show what changed after adding Superpowers.</li>
  <li><strong>2:10-3:25 / Version 3:</strong> show the Open Design direction and final working page.</li>
  <li><strong>3:25-4:25 / Comparison:</strong> one process difference, one visual difference, and one correction.</li>
  <li><strong>4:25-5:00 / Takeaway:</strong> what still required human judgment?</li>
</ol>

---

# What You Practiced

<ul class="teaching-list">
  <li><strong>Controlled comparison:</strong> keeping the product brief stable while changing the workflow.</li>
  <li><strong>Direct prompting:</strong> giving a coding agent enough context and constraints to produce a baseline.</li>
  <li><strong>General workflow skills:</strong> observing how Superpowers changes planning, implementation, and verification.</li>
  <li><strong>Design-specific context:</strong> using Open Design to create and communicate a visual direction.</li>
  <li><strong>Browser QA:</strong> correcting the rendered page from evidence rather than agent claims.</li>
  <li><strong>Team judgment:</strong> deciding what to accept, revise, preserve, simplify, and explain.</li>
</ul>

---

# Keep Building

<div class="closing-slide">
  <h2>Same model. Different support.</h2>
  <p>The three versions show what tools, skills, design context, and human decisions each add to the result.</p>
</div>
