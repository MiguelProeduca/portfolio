---
order: 4
tabLabel: "ai"
title: One AI product, two users
cardTitle: "SUPER EDU & AGC"
cardSub: "AI for teachers and students."
heroLinks:
  - { label: "SUPER EDU", type: "Project", hash: "part-2--students-study" }
  - { label: "AGC", type: "Project", hash: "part-1--teachers-create" }
kicker: AI product
tag: AI product · Prodi
summary: Teachers create a course with AI. Students study it with AI.
lead: I designed both sides of Prodi, UNIR's AI tool. Teachers use it to generate the content of a whole course; students use it to study that content. The shared challenge was letting AI help without adding complexity, for two users with opposite needs.
meta:
  - { label: "Products", value: "AGC (teachers) · Study viewer (students)" }
  - { label: "Brand", value: "Prodi" }
  - { label: "Platforms", value: "Desktop and mobile" }
  - { label: "Status", value: "Student viewer in pilot" }
company: "Prodi"
year: "2025"
cover: "/work/ai-cover.jpg"
coverPosition: "right"
hero: "Teacher workspace and student viewer side by side"
---

## Part 1 · Teachers create

A teacher generates the full content of a course with AI, in two phases:

1. **Course definition:** a brief, a summary and a syllabus.
2. **Topic development:** for each topic, teaching notes, an extended summary, content, references and an optional deep-dive section. Plus a video plan with scripts, and activities.

Every piece goes through review: the head of studies approves it or asks for changes.

## My role

The product rules were defined by the team: the state model and the review flows. My job was to make them understandable: organise the information, keep processes consistent, and make something complex feel simple.

- **One pattern for every step:** default view, AI assistant open or closed, editing states. Learn one step and you know them all.
- **A stepper in the header** showing both phases and where the teacher is.
- **A topic sidebar** with the status of each section, a collapsed version with numbers only, and topics locked until it's their turn.
- **Readable states:** six internal states shown as five, with names a teacher understands.

<figure>
  <div class="placeholder">[Diagram · state model: pending, generated, editing, in review, changes requested, completed]</div>
  <figcaption>Fig. 02 · Every piece of content follows the same state cycle</figcaption>
</figure>

## The brief and the AI assistant

The brief is what the teacher gives the AI before generating anything: read-only academic data, the students' prior knowledge, the number of topics with a recommended value, the course focus, mandatory topics, optional sections and reference sources.

Next to it, an **AI assistant** offers actions like "Ask me questions and write the context". The AI doesn't only generate the course: it also helps the teacher write the brief, by interviewing them.

## Part 2 · Students study

With the content approved, students study it in a viewer that also generates study tools from it: summary, podcast, concept map, practice (flashcards, true or false, quizzes, mini cases) and an assistant.

The question was where those tools live relative to the content: next to it, instead of it, or on top of it.

## Exploration

- **Idea 1, next to the content.** A "What do you want to do?" menu opens each tool in a side panel, beside the topic.
- **Idea 2, instead of the content.** A side navigation groups the topic and the tools. Choosing a tool replaces the content.

Both already included asking the AI about selected text: the student highlights a passage and asks about it.

<figure>
  <div class="placeholder">[Early ideas next to the final design]</div>
  <figcaption>Fig. 03 · From fixed panels to AI on demand</figcaption>
</figure>

## The decision

I argued for the early ideas, especially the side panel: it let students read and use a tool at the same time.

The team chose the simplest option: more familiar to students, closer to the brand and lighter on the interface. My job became making that option work without losing what was good in the first ideas. Using AI without leaving the text stayed, through contextual actions instead of fixed panels.

## The final design

The content leads and the AI shows up when the student asks for it.

<figure>
  <img src="/work/ai/home.webp" alt="Course home with progress, study tools and syllabus" loading="lazy" />
  <figcaption>Fig. 04 · Course home: progress, tools and syllabus</figcaption>
</figure>

- **A course home** with the syllabus, progress and the study tools available.
- **A centred reading column.** The topic fills the screen with no fixed panels around it; a quiet index on the right shows where the student is.

<figure>
  <img src="/work/ai/reading.webp" alt="A topic open in the viewer, centred reading column with tools in the header" loading="lazy" />
  <figcaption>Fig. 05 · Reading, with nothing around it</figcaption>
</figure>

- **Tools in the topic header.** Podcast, summary and concept map open as layers over the content.

<figure>
  <img src="/work/ai/podcast.webp" alt="Topic podcast open as a layer over the content" loading="lazy" />
  <figcaption>Fig. 06 · The podcast, a layer over the topic</figcaption>
</figure>

- **Actions on selected text.** Highlighting a passage lets the student ask for an example, take notes or ask the AI. Notes stay marked in the text; questions open the assistant with the passage already quoted.

<figure>
  <img src="/work/ai/text-action.webp" alt="Selected passage with the See example action" loading="lazy" />
  <figcaption>Fig. 07 · Actions on selected text</figcaption>
</figure>
<figure>
  <img src="/work/ai/assistant.webp" alt="Prodi assistant open on the right with the passage quoted" loading="lazy" />
  <figcaption>Fig. 08 · The assistant, with the passage already quoted</figcaption>
</figure>
<figure>
  <img src="/work/ai/notes.webp" alt="A note on a passage of the topic" loading="lazy" />
  <figcaption>Fig. 09 · Notes on the text</figcaption>
</figure>

- **Practice in a dropdown:** quiz questions, mini case studies, true or false and flashcards.

<figure>
  <img src="/work/ai/practice.webp" alt="Practice menu with quiz, mini cases, true or false and flashcards" loading="lazy" />
  <figcaption>Fig. 10 · Practice, one click away</figcaption>
</figure>

- **On mobile**, the same logic: the header holds the tools and highlighting starts with a long press on the text.

<figure>
  <img src="/work/ai/mobile.webp" alt="Three viewer screens on mobile: topic, highlighting and chat" loading="lazy" />
  <figcaption>Fig. 11 · The viewer on mobile</figcaption>
</figure>

## Result

The student viewer is in pilot, used by real students. It was handed to engineering in phases, on desktop and mobile, and everything is built on the multi-brand design system, including the assistant's chat input.
