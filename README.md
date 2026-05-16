PostPilot

A Reddit-native intelligent community guidance platform that helps users successfully adapt to subreddit expectations before they post.

Overview

PostPilot is a proactive moderation and onboarding experience built for Reddit using Devvit. Instead of relying on post removals after submission, PostPilot guides users through community expectations in real time — helping them understand rules, formatting requirements, subreddit culture, participation readiness, and posting confidence before they hit submit.

The platform transforms moderation from a reactive enforcement system into a guided onboarding experience that improves both user confidence and community health.

⸻

Core Mission

Reddit communities often suffer from the same cycle:

1. Users misunderstand subreddit expectations
2. Posts get removed
3. Moderators repeat explanations
4. Users become frustrated
5. Community quality declines

PostPilot solves this by acting as an intelligent community copilot that educates users while they compose posts.

⸻

Key Features

Guided Posting Flow

Users create posts through a structured, community-aware experience that adapts to subreddit expectations.

Includes:

* Guided onboarding
* Post type selection
* Smart composer
* Live validation feedback
* Community education prompts
* Submission confidence scoring

⸻

Community Readiness System

Helps users understand whether they are prepared to post in a community.

Signals:

* Karma awareness
* Participation history
* Account maturity
* Posting readiness
* Community familiarity

Example Feedback

“This community typically expects some participation history before posting.”

⸻

Rule Validation Engine

Pre-validates posts against subreddit-specific requirements before submission.

Validation Examples

* Flair checks
* Required attachment validation
* Formatting enforcement
* Banned phrase detection
* Character count requirements
* Title quality checks

⸻

Community Culture Guidance

PostPilot teaches users how communities behave, not just what the rules say.

Examples

* “Detailed explanations tend to perform better here.”
* “Users in this subreddit usually include screenshots.”
* “Short titles are often removed in this community.”

⸻

Live Submission Confidence

A dynamic confidence engine updates while users type.

Includes

* Confidence score
* Submission readiness
* Improvement recommendations
* Real-time educational nudges

Example:

84% Likely To Pass Moderation

⸻

Moderator Configuration Dashboard

Moderators can customize onboarding and validation behavior for their communities.

Moderator Controls

* Rule configuration
* Guidance tone
* Posting thresholds
* Validation settings
* Community templates
* Readiness scoring sensitivity

⸻

Product Philosophy

PostPilot is designed to feel like:

* A welcoming guide
* A confidence-building assistant
* A Reddit-native onboarding experience
* Calm and educational

PostPilot should never feel like:

* A punishment engine
* A robotic moderation bot
* An aggressive enforcement dashboard

⸻

User Experience Principles

Positive Moderation

Instead of:

Rule violation detected.

Use:

Adding screenshots may improve approval chances.

⸻

Progressive Guidance

Users should receive contextual help progressively rather than overwhelming rule dumps.

⸻

Emotional Safety

Reduce posting anxiety and fear of embarrassment.

⸻

Community Personality

Every subreddit should feel unique and preserve its own culture.

⸻

MVP Scope

Included

* Guided Posting Flow
* Community Readiness System
* Rule Validation Engine
* Community Culture Guidance
* Submission Confidence Engine
* Moderator Dashboard
* Smart Community Templates

Excluded

* Full AI moderation automation
* Heavy analytics infrastructure
* Standalone Reddit client features
* Enterprise moderation suites

⸻

Tech Stack

Frontend

* React
* Devvit Client Components
* Mobile-first UI architecture

Backend

* Node.js
* Devvit Server APIs
* Validation services
* Guidance processing layer

Storage

* Devvit KV Store
* Redis-compatible persistence

⸻

Intelligence Architecture

Layer 1 — Rule Engine

Handles:

* Formatting validation
* Required fields
* Flair checks
* Banned phrases

⸻

Layer 2 — Community Readiness Engine

Handles:

* Karma awareness
* Participation readiness
* Account age guidance
* Community trust heuristics

⸻

Layer 3 — Guidance Layer

Transforms technical moderation checks into human-friendly educational messaging.

This is the emotional UX layer of the product.

⸻

Optional AI Layer

Optional lightweight AI assistance:

* Title improvement suggestions
* Formatting improvements
* Clarity enhancement
* Post structure guidance

No heavy AI dependency required.

⸻

Project Structure

postpilot/
│
├── apps/
│   ├── client/                     # Devvit + React frontend
│   │   ├── components/
│   │   │   ├── onboarding/
│   │   │   ├── composer/
│   │   │   ├── confidence/
│   │   │   ├── validation/
│   │   │   └── shared/
│   │   │
│   │   ├── screens/
│   │   │   ├── CommunityReadiness/
│   │   │   ├── PostTypeSelection/
│   │   │   ├── SmartComposer/
│   │   │   ├── ValidationPanel/
│   │   │   ├── SubmissionConfidence/
│   │   │   └── ModeratorDashboard/
│   │   │
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── styles/
│   │   └── main.tsx
│   │
│   └── server/                     # Backend services
│       ├── api/
│       ├── middleware/
│       ├── routes/
│       ├── services/
│       ├── validation/
│       ├── readiness/
│       ├── guidance/
│       ├── templates/
│       └── index.ts
│
├── packages/
│   ├── shared-types/               # Shared TS interfaces
│   ├── ui-system/                  # Shared design system
│   ├── rule-engine/                # Validation logic
│   ├── confidence-engine/          # Confidence scoring system
│   └── community-intelligence/     # Guidance + onboarding logic
│
├── docs/
│   ├── architecture/
│   ├── ux/
│   ├── moderation-flows/
│   └── onboarding-strategy/
│
├── assets/
│   ├── icons/
│   ├── illustrations/
│   ├── mockups/
│   └── branding/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── scripts/
│   ├── seed-templates/
│   ├── mock-community-data/
│   └── local-dev-tools/
│
├── .env.example
├── package.json
├── turbo.json
├── tsconfig.json
├── README.md
└── LICENSE

⸻

Core Application Flow

User Flow

Step 1 — Open Guided Posting

User selects:

Create Guided Post

Step 2 — Community Readiness

User sees:

* Posting expectations
* Karma guidance
* Participation recommendations
* Community personality tips

Step 3 — Select Post Type

Examples:

* Question
* Discussion
* Help Request
* Showcase
* Marketplace Listing

Step 4 — Smart Composer

System provides:

* Live validation
* Formatting guidance
* Title feedback
* Community suggestions
* Readiness updates

Step 5 — Submission Confidence

User receives:

* Confidence score
* Improvement suggestions
* Readiness summary

Step 6 — Submit

Improved post gets submitted.

⸻

Moderator Flow

Step 1 — Install PostPilot

Moderators add the app to their subreddit.

⸻

Step 2 — Choose Community Template

Examples:

* Tech Support
* Marketplace
* Creative Community
* Meme Community
* Discussion Community

⸻

Step 3 — Configure Guidance

Moderators configure:

* Rules
* Validation behavior
* Guidance tone
* Readiness thresholds

⸻

Step 4 — Activate Guided Posting

Community members now receive onboarding assistance before posting.

⸻

Design System

Visual Identity

Inspired by:

* Linear
* Notion
* Discord

⸻

Design Language

UI Style

* Rounded cards
* Floating guidance panels
* Soft shadows
* Smooth transitions
* Spacious layouts
* Progressive disclosure

Color Palette

* Soft dark neutrals
* Warm orange accents
* Calm blue guidance tones
* Gentle success greens

Avoid

* Harsh moderation reds
* Enterprise dashboard aesthetics
* Aggressive warning interfaces

⸻

Competitive Advantage

Most moderation tools focus on:

* Enforcement
* Automation
* Analytics
* Moderation dashboards

PostPilot focuses on:

* Community adaptation
* Emotional UX
* Posting confidence
* Educational onboarding
* Moderator empathy

⸻

Demo Strategy

Demo Narrative

1. Show confused new Reddit user
2. Show onboarding experience
3. Show live guidance
4. Show confidence scoring
5. Show improved submission
6. Show moderator relief

Core Demo Message

“PostPilot helps users successfully adapt to communities before moderators need to intervene.”

⸻

Long-Term Vision

PostPilot can evolve into:

* Reddit’s onboarding infrastructure
* A universal community guidance layer
* A healthier participation system for online communities
* Intelligent social onboarding infrastructure

⸻

Final Identity

PostPilot is not just a moderation tool.

It is:

“A Reddit-native intelligent community guidance experience that teaches users how to successfully belong inside communities before they post.”
