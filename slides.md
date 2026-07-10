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
  <li><strong>Day 2 workflow:</strong> pick an object, define an angle, generate a design direction, build a prototype, and QA it.</li>
  <li><strong>Showcase:</strong> present what was built, what changed, and what the team learned.</li>
</ol>

---

# Tools We Will Use

<ul class="teaching-list">
  <li><strong>LLMs:</strong> the base models that read context and generate answers, plans, copy, and code.</li>
  <li><strong>Claude Code or Codex:</strong> coding agents that work inside a project folder and can edit real files.</li>
  <li><strong>Open Design:</strong> design agent/workspace for creating visual directions and web artifacts.</li>
  <li><strong>MCP and skills:</strong> ways tools and repeatable workflows get connected to agents.</li>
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

<p class="under-note">Start with an ordinary object. End with a browser-viewable landing page your team can explain.</p>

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

<p class="under-note">MCP gives the agent access. Skills tell the agent how to use that access well.</p>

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
    <li><strong>For Day 2:</strong> it gives each team a stronger visual starting point and a place to refine it before and during implementation.</li>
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

<p class="under-note">Remember the relationship, not every term: model + tools + process + design guidance -> a page the team can inspect.</p>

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
  <div><span>01</span><b>Pick a random object</b></div>
  <div><span>02</span><b>Find a product angle</b></div>
  <div><span>03</span><b>Design with Open Design</b></div>
  <div><span>04</span><b>Build with a coding agent</b></div>
  <div><span>05</span><b>Show the landing page</b></div>
</div>

<p class="under-note">Groups will work around one screen: one person drives, everyone reviews prompts and output.</p>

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
  <li><strong>9:00-9:25:</strong> briefing, workflow, team habits, and today's finish line.</li>
  <li><strong>9:25-9:45:</strong> form four teams, draw objects, and complete the product brief.</li>
  <li><strong>9:45-10:30:</strong> Open Design walkthrough, then create and review the design direction.</li>
  <li><strong>10:30-11:45:</strong> coding-agent walkthrough and Build Round 1; get a simple page opening locally.</li>
  <li><strong>Around 11:45:</strong> lunch for 30-45 minutes; the exact return time will be announced.</li>
  <li><strong>Return-1:25:</strong> Build Round 2; finish the page, browser QA, and prepare the demo.</li>
  <li><strong>1:25-1:50:</strong> four team demos, five minutes each, with transition time.</li>
  <li><strong>1:50-2:00:</strong> reflection, resources, and close.</li>
  <li><strong>2:00-3:00 optional:</strong> open studio, troubleshooting, extra iteration, or longer demos.</li>
</ol>

<!--
The core agenda finishes by 2:00 PM. The final hour is useful when available, but no team should need it to complete the required prototype and demo.
-->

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

# Why AI Frontends Look Generic

<ul class="teaching-list">
  <li><strong>Generic brief:</strong> "make a modern landing page" produces generic audience, copy, and layout.</li>
  <li><strong>No visual reference:</strong> the agent falls back to familiar gradients, cards, dashboards, and stock patterns.</li>
  <li><strong>No hierarchy:</strong> asking for everything at once makes every section compete for attention.</li>
  <li><strong>No browser evidence:</strong> the agent may edit valid code without seeing clipping, weak scale, or a poor first screen.</li>
  <li><strong>No finish line:</strong> endless "make it better" turns create decorative churn instead of a clearer product story.</li>
</ul>

---

# Inputs That Improve Frontend Work

<ul class="teaching-list">
  <li><strong>A specific product brief:</strong> audience, situation, pain, promise, proof, CTA.</li>
  <li><strong>A visible reference:</strong> Open Design artifact, screenshot, real product page, or named visual direction.</li>
  <li><strong>A skill or design system:</strong> a saved process and rules for typography, color, spacing, imagery, and tone.</li>
  <li><strong>Build constraints:</strong> static HTML/CSS, responsive behavior, required sections, and one creative moment.</li>
  <li><strong>Acceptance checks:</strong> first screen, phone layout, readable copy, working CTA, no clipping or overlap.</li>
</ul>

---

# Landing Page Blueprint

<ol class="teaching-list compact">
  <li><strong>Hero:</strong> product name, one-sentence promise, visible product cue, and primary CTA.</li>
  <li><strong>Benefits:</strong> three audience-specific reasons the object matters.</li>
  <li><strong>Details:</strong> features, materials, or workflow that make the promise believable.</li>
  <li><strong>Proof:</strong> quote, metric, comparison, use case, test, or visual before/after.</li>
  <li><strong>One creative section:</strong> the team invents one section that could only belong to this product.</li>
  <li><strong>Final CTA:</strong> repeat one action after the visitor understands the value.</li>
</ol>

---

# The Creative Section

<ul class="teaching-list compact">
  <li><strong>Choose your situation:</strong> let the visitor select a use case and reveal a matching benefit.</li>
  <li><strong>Object anatomy:</strong> show an exploded view or labeled diagram of the ordinary object.</li>
  <li><strong>Before / after:</strong> compare the annoying moment with the improved version.</li>
  <li><strong>A ridiculous test:</strong> demonstrate strength, silence, speed, portability, or mess resistance.</li>
  <li><strong>Personality moment:</strong> add one playful interaction, line of copy, animation, or visual surprise.</li>
  <li><strong>Constraint:</strong> it still has to support the product story and work on a phone.</li>
</ul>

---

# Example: Cable Organizer

<div class="example-split">
  <div class="object-card">Cable organizer</div>
  <div>
    <h2>For engineering students with messy lab benches.</h2>
    <p>Keeps cables visible, labeled, and ready for debugging.</p>
    <button>Organize your bench</button>
  </div>
</div>

<p class="under-note">Creative section: drag a cable into the correct labeled channel and watch the bench become readable.</p>

---

# The Working Loop

<p class="bridge-line">The first output is material for the next decision, not the finish line.</p>

<ol class="teaching-list compact">
  <li><strong>Intent:</strong> say what the team wants and why it matters for the audience.</li>
  <li><strong>Output:</strong> let the tool create a design, page, or suggested change.</li>
  <li><strong>Review:</strong> compare the result against the brief and the rendered browser view.</li>
  <li><strong>Improve:</strong> give one specific correction based on what the team observed.</li>
  <li><strong>Checkpoint:</strong> decide whether to continue, simplify, hand off, or prepare the demo.</li>
</ol>

---
layout: section
---

<div class="section-mark">Day 2 / Design</div>
<h1>Make the Direction Visible</h1>
<p>Use these slides when teams begin Open Design. They are working references, not part of the opening lecture.</p>

---

# Open Design: Step by Step

<ol class="teaching-list compact">
  <li><strong>Start from the brief:</strong> bring object, audience, situation, pain, promise, tone, proof, and CTA.</li>
  <li><strong>Create one team project:</strong> keep this object's outputs and follow-ups together.</li>
  <li><strong>Choose a useful skill or design system:</strong> use a landing-page workflow and a visual direction that fits the audience.</li>
  <li><strong>Ask for a direction:</strong> request a buildable page concept, not an imaginary production platform.</li>
  <li><strong>Open the rendered preview:</strong> judge the real artifact before asking for changes.</li>
  <li><strong>Revise once or twice:</strong> stop when the direction is clear enough to build.</li>
</ol>

---

# Open Design: The Click Path

<div class="od-clickthrough">
  <figure class="online-shot od-ui-shot">
    <img src="./assets/open-design-studio.png" alt="Open Design Studio showing project files and a rendered prototype preview">
    <figcaption>Studio: conversation, project files, and rendered artifact</figcaption>
  </figure>
  <ol class="teaching-list compact">
    <li><strong>Home:</strong> start one project and name it after the team's object.</li>
    <li><strong>Skill:</strong> choose a prototype or landing-page workflow.</li>
    <li><strong>Design system:</strong> choose one visual direction that fits the audience.</li>
    <li><strong>Brief:</strong> paste the completed worksheet and generate the first artifact.</li>
    <li><strong>Studio:</strong> open Preview and Files; judge the rendered artifact, not only the chat.</li>
    <li><strong>Continue:</strong> revise in the same project, or save/open the source with the coding agent.</li>
  </ol>
</div>

<p class="under-note">The interface may move slightly between versions. The stable workflow is: choose guidance -> send brief -> preview -> revise -> save or continue.</p>

<!--
Use this slide for orientation, then show the same path live in Open Design. Keep a screenshot available in case the live demo is unavailable.
-->

---

# Reference: Open Design Prompt

<div class="prompt-card">

```text
Create a landing-page direction for:
Object: [ordinary object]
Audience: [specific audience]
Situation / pain: [annoying moment]
Promise: [before / after change]
Tone: [practical / playful / technical / calm / etc.]
Proof: [why the claim feels believable]
CTA: [single visitor action]

Include one creative section specific to this product.
Keep the result implementable as responsive HTML/CSS.
```

</div>

---

# After the First Open Design Output

<ol class="teaching-list compact">
  <li><strong>Name what is working:</strong> product signal, visual style, hierarchy, page structure, or useful copy.</li>
  <li><strong>Name what is weak:</strong> generic audience, unclear promise, clutter, clipped text, weak CTA, or hard-to-build detail.</li>
  <li><strong>Write one correction:</strong> describe the observed problem and the outcome you want.</li>
  <li><strong>Repeat once or twice:</strong> stop when the page has a clear direction, not when it feels perfect.</li>
  <li><strong>Choose the handoff path:</strong> continue from its files or pass the artifact to a separate coding project.</li>
</ol>

---

# Open Design Review Checklist

<ul class="teaching-list">
  <li><strong>Five-second message:</strong> can someone identify the object, audience, and promise immediately?</li>
  <li><strong>Page structure:</strong> are hero, benefits, details/proof, creative section, and final CTA present?</li>
  <li><strong>Visual fit:</strong> do type, color, imagery, spacing, and tone support this audience?</li>
  <li><strong>Buildability:</strong> can the direction be reproduced or continued with straightforward HTML/CSS?</li>
  <li><strong>Risk:</strong> what is generic, clipped, overdecorated, unreadable, or likely to fail on a phone?</li>
</ul>

---

# Open Design Follow-Ups

<ul class="teaching-list compact">
  <li><strong>Message:</strong> "The audience is too generic. Make this unmistakably for bike commuters."</li>
  <li><strong>Hero:</strong> "Show product, promise, CTA, and a hint of the next section on the first screen."</li>
  <li><strong>Style:</strong> "Make it practical and urban, not luxury or fashion-oriented."</li>
  <li><strong>Copy:</strong> "Replace filler claims with concrete benefits and one believable proof point."</li>
  <li><strong>Creative section:</strong> "Add an interaction that demonstrates the product instead of another card row."</li>
  <li><strong>Buildability:</strong> "Simplify decoration while keeping the hierarchy, type, color, and product signal."</li>
</ul>

---

# Two Paths Out of Open Design

<div class="contrast-panel compact-contrast">
  <div>
    <h2>Continue from the artifact</h2>
    <p>Open Design already produces real files. Link or open the artifact source and ask the coding agent to continue from the existing HTML/CSS.</p>
  </div>
  <div>
    <h2>Hand off the direction</h2>
    <p>Start a clean team folder and pass the artifact name, URL or screenshot, product brief, sections, and constraints. MCP can expose the live artifact when connected.</p>
  </div>
</div>

<p class="under-note">Choose one path. Do not rebuild from memory while leaving the selected design behind.</p>

---

# Add to the Brief Before Coding

<div class="prompt-card code-prompt">

```text
Selected Open Design artifact or screenshot:
Visual choices to preserve:
Creative section to build:
Implementation constraints:
Known issue to correct:
Browser checks required:
```

</div>

<p class="under-note">Keep the original product brief. Add only these decisions after Open Design, then give both parts to the coding agent.</p>

---
layout: section
---

<div class="section-mark">Day 2 / Code</div>
<h1>Turn the Direction into a Working Page</h1>
<p>Return to these slides when teams move into implementation. Use them as references while building and checking.</p>

---

# Coding Agent: Step by Step

<ol class="teaching-list compact">
  <li><strong>Open the correct folder:</strong> use one team folder with a simple name such as <code>lamp-landing-page</code>.</li>
  <li><strong>Start one agent:</strong> run <code>claude</code> or <code>codex</code>; one working path is enough.</li>
  <li><strong>Give it the handoff:</strong> include the brief, selected design, required sections, creative section, CTA, and constraints.</li>
  <li><strong>Ask for a small first build:</strong> static HTML/CSS first; avoid frameworks unless the team has a reason.</li>
  <li><strong>Ask for evidence:</strong> require the file list, preview command, and browser checks.</li>
  <li><strong>Pause after the first output:</strong> inspect the page before asking for visual polish.</li>
</ol>

---

# Reference: Coding Agent Prompt

<div class="prompt-card code-prompt">

```text
Build a responsive static landing page from this handoff packet.

Use index.html and style.css unless you explain why more is needed.
Use the Open Design artifact as the visual direction.
Include hero, benefits, details/proof, one creative section, and final CTA.
Preserve product-specific copy; avoid generic startup language.
Check laptop and phone layouts in the browser.

Before finishing, report files changed, preview command, and what you checked.
```

</div>

---

# Local Preview: Step by Step

<ol class="teaching-list compact">
  <li><strong>Run the preview command:</strong> use the command the agent gives the team.</li>
  <li><strong>Open the browser:</strong> judge the rendered page, not only the source files.</li>
  <li><strong>Check the first screen:</strong> product, promise, CTA, visual cue, and a hint of the next section.</li>
  <li><strong>Check phone width:</strong> no horizontal scroll, overlapping text, tiny controls, or clipped sections.</li>
  <li><strong>Give evidence back:</strong> name what you saw, where it happened, and the result you want.</li>
  <li><strong>Stop when it passes:</strong> complete the definition of done and prepare the demo.</li>
</ol>

---

# Coding Agent Follow-Ups

<ul class="teaching-list compact">
  <li><strong>Layout:</strong> "The hero is too tall. Show the product, CTA, and next section on the first screen."</li>
  <li><strong>Mobile:</strong> "At phone width, stack sections cleanly and keep buttons readable."</li>
  <li><strong>Copy:</strong> "The benefits are generic. Rewrite them for [specific audience] and situation."</li>
  <li><strong>Visual:</strong> "Keep the Open Design hierarchy and color direction, but simplify decoration."</li>
  <li><strong>Creative section:</strong> "Make the interaction understandable without instructions and usable on touch."</li>
  <li><strong>Evidence:</strong> "Open the preview and report anything clipped, overlapping, missing, or misleading."</li>
</ul>

---

# Coding Agent Pitfalls

<ul class="teaching-list">
  <li><strong>Wrong folder:</strong> stop immediately if the agent is reading or writing outside the team project.</li>
  <li><strong>Huge first request:</strong> ask for a simple complete page before animation, frameworks, or polish.</li>
  <li><strong>Unexplained changes:</strong> ask what files changed and why before approving another broad turn.</li>
  <li><strong>Invented facts or packages:</strong> check claims, dependencies, commands, and links instead of trusting confident wording.</li>
  <li><strong>Secrets in context:</strong> never paste API keys into prompts, files, screenshots, or shared notes.</li>
  <li><strong>"Done" without evidence:</strong> the page is not done until the team sees it work in the browser.</li>
</ul>

---

# Definition of Done

<ul class="teaching-list">
  <li><strong>Story:</strong> product, audience, pain, promise, and CTA are specific and consistent.</li>
  <li><strong>Structure:</strong> hero, benefits, details/proof, creative section, and final CTA are present.</li>
  <li><strong>First screen:</strong> product signal, promise, and CTA are visible without scrolling.</li>
  <li><strong>Responsive:</strong> laptop and phone views have no overlap, clipping, horizontal scroll, or unreadable controls.</li>
  <li><strong>Accessible:</strong> text has readable contrast, images have useful descriptions, and links or buttons have clear labels and visible focus.</li>
  <li><strong>Evidence:</strong> the team can name what Open Design contributed, what the coding agent changed, and one correction.</li>
  <li><strong>Demo ready:</strong> preview URL is open and both teammates know what they will say.</li>
</ul>

---

# Reference: Command Cheat Sheet

<div class="command-table">
  <div><code>pwd / ls / cd</code><span>Confirm the current folder, inspect its files, and move into the team project.</span></div>
  <div><code>claude / codex</code><span>Start one coding agent in the current project folder.</span></div>
  <div><code>/status</code><span>Check model, access path, permissions, context, and session state.</span></div>
  <div><code>/model</code><span>Choose the model and, when available, reasoning effort.</span></div>
  <div><code>/compact</code><span>Summarize a long conversation while keeping the important context.</span></div>
  <div><code>/mcp</code><span>Confirm Open Design or another connected tool is available.</span></div>
</div>

---

# Resources for the Build

<div class="link-grid compact-links">
  <a href="https://open-design.ai">Open Design</a>
  <a href="https://github.com/nexu-io/open-design/tree/main/skills">Open Design skills</a>
  <a href="https://github.com/nexu-io/open-design/tree/main/design-systems">Open Design systems</a>
  <a href="https://code.claude.com/docs/en/overview">Claude Code docs</a>
  <a href="https://code.claude.com/docs/en/skills">Claude Code skills</a>
  <a href="https://developers.openai.com/codex/cli">Codex CLI docs</a>
  <a href="https://developers.openai.com/codex/skills">Codex skills</a>
  <a href="https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design">Responsive design reference</a>
</div>

<p class="under-note">Use references for structure, taste, and process. Do not copy another product's claims or identity.</p>

---

# Before Teams Start

<div class="workshop-readiness">
  <section>
    <h2>Each team needs</h2>
    <ul class="teaching-list compact">
      <li>The brief worksheet, object list, and example page shared by the instructor.</li>
      <li>One clearly named team folder and one Open Design project.</li>
      <li>At least one working coding-agent access path.</li>
      <li>A working local preview ready for the team demo. Nothing needs to be submitted or deployed.</li>
    </ul>
  </section>
  <section>
    <h2>If a tool fails</h2>
    <ul class="teaching-list compact">
      <li>Open Design unavailable: use the supplied reference artifact or screenshot.</li>
      <li>Agent or API unavailable: move to the instructor path or share one working agent.</li>
      <li>Preview unavailable: simplify to static HTML/CSS and ask for the smallest local preview.</li>
      <li>After five minutes blocked: stop troubleshooting alone and ask for help.</li>
    </ul>
  </section>
</div>

<!--
Distribute the brief and examples before teams start. The workshop ends with local demos, not a submission step.
-->

---
layout: section
---

<div class="section-mark">Build Session</div>
<h1>Listening Stops Here</h1>
<p>Choose the object, open the tools, and work the loop together.</p>

---

# Build Round 1: Before Lunch

<div class="handoff-stage">
  <div>
    <p class="kicker">Morning target</p>
    <h2>A page opens locally.</h2>
  </div>
  <ol class="teaching-list compact">
    <li><strong>Finish the brief:</strong> lock object, audience, promise, CTA, and required sections.</li>
    <li><strong>Select one direction:</strong> complete the Open Design review and handoff packet.</li>
    <li><strong>Start the coding agent:</strong> confirm it is working in the correct team folder.</li>
    <li><strong>Build the simple complete version:</strong> prioritize working sections over visual polish.</li>
    <li><strong>Before lunch:</strong> open the page in a browser and save the prompt, artifact, and preview URL.</li>
  </ol>
</div>

<!--
Leave this slide projected when the first work round starts. The morning goal is a working page, not a finished page.
-->

---

# Before Lunch Checkpoint

<ul class="teaching-list checklist">
  <li><strong>The team can say the product story in one sentence.</strong></li>
  <li><strong>One Open Design direction has been selected.</strong></li>
  <li><strong>The handoff packet is complete enough for another person to read.</strong></li>
  <li><strong>The coding agent is working in the correct project folder.</strong></li>
  <li><strong>A browser page opens locally.</strong> If not, simplify immediately and ask for help.</li>
</ul>

<!--
Return to this slide before lunch. It is a recovery checkpoint, not another lecture.
-->

---
layout: section
---

<div class="section-mark">30-45 Minutes</div>
<h1>Lunch Break</h1>
<p>Return at ________. Save the project, leave the preview URL noted, and plug in the laptop before stepping away.</p>

---

# Build Round 2: After Lunch

<ol class="teaching-list compact">
  <li><strong>Reopen the page first:</strong> confirm the preview still works before making more changes.</li>
  <li><strong>Complete the structure:</strong> hero, benefits, details/proof, creative section, and final CTA.</li>
  <li><strong>Run browser QA:</strong> check first screen, laptop width, phone width, copy, controls, clipping, and overlap.</li>
  <li><strong>Make one evidence-based correction:</strong> fix something the team actually observed in the browser.</li>
  <li><strong>Prepare the demo:</strong> keep the page open and agree on who explains each part of the five minutes.</li>
</ol>

<p class="under-note">Required stop: 1:25 PM. A complete, explainable page matters more than another polish turn.</p>

---
layout: section
---

<div class="section-mark">Team Demos</div>
<h1>Come Back Together</h1>
<p>Four teams. Five minutes each. Keep the browser ready before speaking.</p>

---

# Five Minutes Per Team

<ol class="teaching-list compact">
  <li><strong>0:00-0:45 / Object and angle:</strong> what did you draw, who is it for, and what is the promise?</li>
  <li><strong>0:45-1:30 / Design direction:</strong> show the Open Design artifact and name one choice you kept.</li>
  <li><strong>1:30-3:00 / Live page:</strong> open the landing page and show the first screen plus creative section.</li>
  <li><strong>3:00-4:15 / Hard, easy, corrected:</strong> what was difficult, what was unexpectedly easy, and what did the first output get wrong?</li>
  <li><strong>4:15-5:00 / Takeaway:</strong> one prompting, critique, browser-checking, or teamwork habit you would reuse.</li>
</ol>

---

# What You Practiced

<ul class="teaching-list">
  <li><strong>Briefing:</strong> turning a random object into a product story with a specific audience and promise.</li>
  <li><strong>Prompting:</strong> giving tools enough context, constraints, and references to produce a useful output.</li>
  <li><strong>Design review:</strong> checking whether a visual direction carries the story and can be built.</li>
  <li><strong>Agentic coding:</strong> asking an agent to implement, explain, preview, and correct real files.</li>
  <li><strong>Teamwork:</strong> sharing one screen while both people participate in decisions and review.</li>
  <li><strong>Prototyping:</strong> using browser evidence to decide what to improve and when to stop.</li>
</ul>

---

# Keep Building

<div class="closing-slide">
  <h2>The page is the artifact.</h2>
  <p>The reusable skill is the loop: brief -> generate -> inspect -> correct -> explain.</p>
</div>
