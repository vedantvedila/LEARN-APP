# LEARN-APP
Repository about my app for IT
LEARN-APP — Local-to-Global AI, Coding & Olympiad Learning Ecosystem


1. Core Mission & Target Milestones

• Mission: Empower learners across local communities (in India and globally) to increase their self-IT valuation, master coding and IT Olympiads, build real apps, websites, and AI models, and communicate seamlessly with AI in 15+ international and Indian languages.
• Design Philosophy: Eco-friendly, low-bandwidth, battery-saving UI (nature-inspired sage green, warm off-white, OLED dark mode, lightweight SVGs, zero intimidating tech jargon).
• 2-Year Execution Milestones (2026–2028):
	1. Launch a polished, accessible app on the Google Play Store (<15 MB offline-first build) and reach 5,000+ organic downloads with ₹0 ad/travel budget.
	2. Pair this flagship engineering platform with a practical book ("Coding in Life") as a unified portfolio for 100% Need-Blind / Full-Ride global university admissions (MIT, Harvard, Princeton, Yale, Stanford, Toronto Lester B. Pearson, NUS/NTU).

2. Device Reachability & 24/7 Offline-First Architecture

• Cross-Platform Adaptive Layout (Single Codebase via React/Next.js + Capacitor or Flutter):
	• Android Version (Play Store): Thumb-friendly bottom bar, touch/tap logic blocks, voice-first ("Tap to Speak") input for non-typists, optimized for budget 2 GB–4 GB RAM phones.
	• PC Version (Web PWA / Desktop): Split-screen workspace (AI tutor/lesson on the left, live code editor & game canvas on the right) with WASD/keyboard shortcuts.
• 24/7 Offline Availability vs. Online-Only Services:
	• Available 24/7 Offline: All 15 Olympiad courses, instructed-value lessons, diagnostic mock quizzes, logic puzzles, mini task-games, genre game builders, personal progress boards, and avatar upgrades run 100% locally (IndexedDB / SQLite).
	• Paused Only When Offline or When Free Quotas Reset: Live Leaderboard rank syncing, live AI Mentor chat, and Online Co-Op rooms. Offline quiz results queue locally and auto-sync upon reconnection.

3. Onboarding, Privacy, Parent Linking & 90-Day Restore Vault

• Guest-First ("Lazy Registration"): Users start learning immediately with zero login wall; a calm notification reminds them login is optional and only needed to sync across devices.
• Zero-Login Local Save: Automatic device storage (IndexedDB / localStorage) + 1-tap Download Backup File (.json) and Magic QR / 6-Word Recovery Code (signed with an HMAC/SHA-256 checksum to prevent tampering).
• Track-Specific Login Rules:
	• Kids (Under 13): 100% Login-Free Forever (no Gmail required). Uses Nickname + 4-Picture PIN or Teacher Group Code. Zero personal data collected.
	• Linked Parent Account: Parents download the app, sign in with Gmail, link via their child's 6-character Family Code, accept Parental Guidelines, set daily study reminders, and view early-vs-latest test growth and leaderboard standing.
	• Teens & Adults (13+): Optional 1-tap Google (Gmail) Sign-In for cloud sync and live Co-Op rooms.
	• Adult IT Skill Evaluation Track: "Try Before You Sign In" Free Trial (sample IT check + prototype builder without login) → 1-tap Gmail Sign-In to unlock full diagnostic report, save projects, and generate verified certificates.
• 90-Day (3-Month) Grace Vault & Progress Reinstall: Signed-in profiles remain safely archived in the cloud for 90 days after uninstalling (and Guest .json / QR save files never expire), allowing instant restoration upon reinstalling.

4. The 3 Core Age-Rated Tracks & AI Personas


Track 1: Kids (Ages 7–12) — IT & Coding Olympiads

• Style: Playful, zero-jargon storytelling using everyday metaphors.
• Features:
	• Free Instructed-Value lessons (step-by-step guided clues stored locally at ₹0 cost).
	• Embedded Mini Task-Games inside Olympiad sessions (Eco-Robot Path, Seed Sorter, River Bridge Guard, Solar Lamp Switches).
	• Covers 15 Top Olympiads across 3 tiers:
		• Tier 1 (Local & School Foundation): SOF NCO, Unified Council UCO, SilverZone iIO, CREST CCO, Bebras — includes dedicated training sessions and comprehensive knowledge tests.
		• Tier 2 (National & Global Coding): ZIO, ZCO, USACO, ACSL, CCC.
		• Tier 3 (Elite Finals): INOI, IOI, APIO, EGOI, IOAI.
	• 3 Diagnostic Placement Mock Quizzes (Foundation Explorer, Algorithmic Builder, Olympiad Challenger) available 24/7 with instant bracket rank and AI Post-Quiz Mistake Coach.

Track 2: Teens & University/Graduate Learners (Ages 13+) — AI Building, Dev & Exams

• Style: Respectful, Socratic senior-engineer mentor (hints over spoilers).
• Two Specialized Modes:
	1. Examiner-Perspective AI Evaluator (Exam Track): Grades code/solutions on a transparent 10-point rubric (edge cases, Big-O complexity, cleanliness) calibrated across 3 Academic Levels: School Level, University / Undergraduate Level, and Graduate / Research Level.
	2. Daily Micro-Project Studio (Non-Exam Builder Track — e.g., Class 10): 15-minute daily app/AI build challenges with AI tool/code recommendations + 1-click Google Colab / Kaggle notebooks to train custom AI models on free cloud GPUs.
• Post-Exam 3-Choice Crossroads (e.g., After ZCO / USACO):
	1. Restart & Rebuild: Archives attempt on Growth Board and resets syllabus into targeted weak-topic recovery mode.
	2. Move Forward: Graduates to the next Olympiad tier (e.g., ZCO → INOI, Bronze → Silver) and unlocks advanced builder tools.
	3. Keep & Maintain: Holds current rank safely with light 5-minute daily Prime Puzzles while waiting for official exam results.

Track 3: Adults & Returning Builders (Ages 18+) — Practical Tech & Self-IT Valuation

• Style: Practical, jargon-free Technical Co-Founder in the user's native language.
• Features:
	• Returning User Hub: Opens directly to active projects ("Pick Up Where You Left Off") and recommends next-level skills.
	• Practical IT Skill Evaluation: Audits Digital Productivity, Web/App Creation, and Applied AI (Free Trial → Gmail unlock for full 0–100 score & verified certificate).
	• Website, App & Custom AI Launchpad: Step-by-step guidance to build and deploy real business websites, community apps, or custom domain assistants for ₹0.

5. Genre-Based Game Builder Studio & Community Launchpad

• 5 Dedicated Game Genre Sections (1-Tap Play/Edit Mode, Android & PC Adaptive):
	1. RPG & Story Quests: Top-down tile maps, 15-language branching dialogues, and turn-based coding/math battles.
	2. First-Person & 3D Explorer (FPS / 3D View): Lightweight WebGL/raycasting 3D logic labyrinths, virtual science museums, and non-violent target puzzles.
	3. Puzzle & Olympiad Logic Games: Drag-and-drop grid/rule maker (Blockly for Kids; JS/Python for Teens) exportable to the Community Olympiad Arcade.
	4. 2D Platformer & Endless Runner: Side-scrolling obstacle courses teaching coordinate geometry, velocity, and collision logic.
	5. Strategy & Resource Simulation: Eco-village, farm water, or local shop optimization simulations.
• Community Support & Mission Test Trials:
	• Builders tap "Request Community Support" and define 2–3 Mission Test Trial tasks so players test and rate their app/game inside a safe sandbox before unlocking a Trust-Verified Play Store / Official Redirect Link—helping creators get their very first real downloaders and closed beta testers.
• AI-Verified Community Knowledge Feed: Builders post tutorials and Olympiad tips that pass an automated Examiner AI Fact-Check & Safety Scan (✅ AI Fact-Checked badge) before publishing.

6. Fair-Play 4-Currency Economy & Dual Referral Caps (Zero Pay-to-Win)

No top-ups, no buying points, and no transferring points between accounts:
1. XP & Builder Levels (Level 1 to 50+): Permanent rank progression earned from all quizzes, lessons, and projects. Never spent.
2. Soulbound Courage Points (CP): Earned through persistence, retries, fixing bugs, and testing peers' apps → spent in the Eco-Avatar Shop.
3. Prime Points (PP): Earned exclusively by solving logic, debugging, and algorithmic puzzles → spent to upgrade 4 Eco-Avatar Stats: ⚡ Speed, 🎯 Agility, 🛡️ Strength, and 🌿 Stamina.
4. High-Value Promotion / Share Points (SP) & Dual Caps:
	• Invited Explorer Cap: Awarded immediately to any new learner who joins via a shared referral link.
	• 4-Level Anti-Bot Verification Gate: Once the invited friend completes 4 progressive quiz/puzzle levels, the sharer unlocks 1 High-Value Promotion Point (worth ~150 CP in inventory value: Flagship AI Evaluation Tickets, Major Olympiad Entry Tickets, Priority Showcase Boosts, and Legendary Pioneer Avatars) plus the exclusive Community Ambassador Cap.

7. Community Modes, Events & Hardware Architecture

• Online Co-Op Mode vs. Offline Solo Mode: Age-separated live relay rooms (sticker-only safe chat for kids; AI-moderated pair-coding studios for teens; local language tech circles for adults), with automatic AI Study Partners if a lobby has no human teammate within 15 seconds.
• Leaderboards & Community Moderators: Personal Early-vs-Latest Growth Boards + bracketed leaderboards (Most Improved, Courage Streak, Top Scorers). Top learners earn Moderator & Mentor Points (Peer Helper → Study Circle Guide → Community Moderator).* 
**Low-Resource & Free Cloud Compute Architecture:**
  * **Development & Testing Hardware:** Engineered and tested directly on an **Intel Core i3 10th Gen (4 GB DDR4 RAM) laptop** and a **Samsung Galaxy Tab A7 Lite**—guaranteeing smooth performance on entry-level student devices without expensive hardware.
  * **Free Cloud AI Training & Inference:** Uses **Kaggle Notebooks** (30 hrs/week free NVIDIA T4 GPUs) and **Google Colab** for **Unsloth QLoRA** fine-tuning (**Qwen 2.5 Coder 7B / Gemma 3 9B**), paired with a lightweight **Chroma/Qdrant RAG Knowledge Vault**, **Google Gemini 3.8 Flash** (free tier), and **Sarvam AI**.
