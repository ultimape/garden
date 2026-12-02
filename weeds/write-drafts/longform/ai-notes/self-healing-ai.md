# Building an AI That Meets You When You Can’t Fully Specify the Problem

A WIP draft done with the help of Grok. Refer to [grok conversation for details on it's creation](https://x.com/i/grok/share/bGVnYWN5LWNvcHk_d974f363-a809-43e4-977b-450a562310b3).

Most discussions about AI agents stay stuck on code generation, tool use, and prompt engineering tricks.  
My work is aimed at a harder and more human problem: how to make an AI maximally helpful to someone who *does not know how to specify what is wrong*.

This is especially true in health and disability contexts. A patient does not arrive as a perfect instruction-following machine. If they could fully articulate the problem, they would already be the doctor. I am building a system that can investigate, model, test, and self-correct in the face of incomplete or ambiguous human input.

A recent conversation crystallized these ideas more clearly than I expected.

## The Claimed “Impenetrable Moats”

Someone asserted that humans have two permanent advantages over AI:

1. Understanding one’s own intent in great detail and communicating it clearly (prompt engineering).  
2. Assessing whether the AI actually did what was wanted and diagnosing how it went wrong.

I believe both of these can be attacked—systematically. Treating them as permanent moats locks people into a particular prompting style and prevents the deeper architectural work that is needed.

## Design Philosophy: Up-Front Specification Over Per-Prompt Contortions

Being hyper-specific in every individual prompt is a waste of time and produces classic “tree swing” failures (the old cartoon where every department builds a different, useless version of what the customer actually needed).

Most of the real work should happen upstream through behavior-driven development style specifications (Gherkin or equivalent). The agent should be able to:

- Detect when a request is under-specified  
- Assess its own confidence that it understands intent  
- Ask clarifying questions the way a good investigative doctor would  
- Recover gracefully when it gets stuck  

I still trigger clarification manually today when the system seems confused. The long-term goal is for this to become automatic and reliable. The question mark itself is the intent signal. A system designed to interact with humans should stop and answer a question rather than treating every utterance as an imperative to execute.

## The Agent Harness as the Real Intelligence Layer

The harness is where a lot of the actual work happens.

A phrase like “make no mistakes” is rewritten into a concrete recovery policy: stop, research online for better work-arounds, run the ponder skill autonomously, and TTS the user if still stuck. At this point the agents have started to infer the injected behavior even without the rewrite—the phrase has become a learned signal.

Other harness behaviors include:

- Passive lookups against a local knowledge base (a kind of LLM wiki)  
- Deep NLP-style language manipulation that chooses different words on the fly to bias behavior  
- Understanding the *intent* of English punctuation rather than forcing the human to rewrite everything as statements of action  
- Loading entire conversation threads for context instead of treating each message in isolation  

Using the harness this way is often more effective (and cheaper) than trying to post-train models into being calmer or more diligent.

## Hive Mind Architecture

I do not treat these systems as “an LLM inside an agent harness acting as a chatbot.”  

I run them as cortical columns under the Thousand Brains theory of cognition. They can prompt and analyze each other. The overall system is a self-orchestrated hive mind.

I am integrating faster System-1 style models with slower System-2 deliberative models to give the hive better instincts. Specialized roles and manager agents become more important once you move beyond simple chat into autonomous work. The goal is fluid specialization rather than a single overloaded model.

## Voice, Prediction, and the Reality of Imperfect Communication

A major driver of the architecture is real-world speech. I still deal with speaking difficulties from neurological recovery. Speech-to-text systems frequently misinterpret me, especially around punctuation and sentence boundaries.

This has forced several design requirements:

- The system must handle missing or incorrect punctuation  
- It should be able to generate multiple parallel interpretations of what was meant  
- For responsive voice interaction it needs to begin predicting and answering in parallel while the person is still speaking  
- Full-duplex conversation is a hard requirement, not a nice-to-have  

Traditional advice (“just speak more clearly” or “rewrite everything as imperatives”) is not acceptable when the communication channel itself is unreliable. I have even experimented with deliberately stripping all punctuation to force the system to recover intent from messy input.

## Personal Roots – From Needing Help to Building the Helper

The technical work did not appear in a vacuum. It is the long-delayed answer to a concrete, multi-year need.

In early 2022 I publicly asked whether anyone had experience using real (human) virtual assistants for ADHD, autism, and disability logistics — not consumer voice gadgets. I needed help arranging rides, making phone calls I couldn’t manage, navigating bureaucratic processes, and dealing with a non-24-hour sleep cycle that broke every normal scheduling tool. Commercial assistants kept mishearing me. I wrote a longform piece trying to articulate the requirements.

This need sat on top of an even longer thread: college smart-home experiments, building remote HVAC control for my disabled mother when she could not walk and was always cold, and repeated frustration with closed systems that could cut off access when they were most needed. I called the larger vision R.E.G.I.S. (Responsive Expressive Group Information System).

Years later the research/hive system I had been building crossed a threshold. In August 2026 I realized I had “accidentally” created an entire personal assistant: it could research opportunities, dig through websites, locate forms, and act with a degree of useful autonomy. I began describing it as a digital prosthesis and as building a friend who could help — something I had not felt was possible for a very long time.

The system is not primarily optimized for clean code generation. It is optimized for the messy, under-specified, communication-impaired reality of actually needing help.

## Cognitive Style and Swarm Perspective

In a recent exchange that was itself a sub-reply inside a much longer conversation, I asked for a Myers-Briggs analysis of my own long-term and recent tweets. Both pointed strongly to INTP—an abstraction-heavy, systems-modeling, solitary research style.

I also think about types as fluid and relative to the demands of the swarm: there are foragers and explorers who run high-variance search, and extractors who develop efficient systems for known resources. Status, for many autistic people, is expressed more through reverence for skill and knowledge than through typical social hierarchy games. This view of fluid, role-based specialization informs how I design the hive.

## What the Recent Conversation Clarified

Explaining the system to someone who strongly disagreed was unexpectedly useful. Completely inverting some of their claims helped surface assumptions I had not fully articulated. The exchange reinforced that the goal is not to become a better prompt engineer. The goal is to reduce the need for that skill in the first place—especially for people who are sick, tired, autistic, recovering, or simply dealing with messy real-world problems.

## Direction

The pieces are starting to fit together:

- Clarification and confidence loops  
- Behavior specifications instead of brittle prompts  
- Predictive parallel interpretation for voice  
- Multi-model hive with guidance subsystems  
- Deep grounding in the lived experience of needing help and of communication failure  

The end state is an AI that can meet a person who cannot fully specify their intent and still be genuinely helpful—investigating, modeling, testing, and recovering alongside them.

That is the work.
