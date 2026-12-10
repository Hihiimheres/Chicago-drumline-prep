# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Fellow drummers and the drumline community (primary); brands, gig-bookers and collaborators; future lesson students and their parents once lessons reopen. Mostly on phones. Not band directors as a primary audience.

## Product Purpose
A drummer's public portfolio: playing clips, honest progress over time and background, so people can follow along, reach out, and trust the drummer for future lessons. Success is repeat visits, messages, and eventually reopened lessons.

## Positioning
Learned inside HBCU bands (Alabama State, Florida A&M band camps), plays all four drumline instruments (snare, tenors, bass, cymbals), and shows progress in public rather than a polished highlight reel.

## Operating Context
Static site on GitHub Pages at bostondrumming.com (Cloudflare DNS). Owner edits one HTML file. Contact is email (Boston.drumming@icloud.com). Lessons (Stripe, Formspree, Google Sheet booking) are switched off but must be restorable via `CONFIG.lessonsEnabled`.

## Capabilities and Constraints
Single `index.html`, Tailwind built to `assets/site.css` (`npm run build:css`), no framework. Clips embed from YouTube by video ID. Existing Stripe subscribers need the "Manage my plan" link. Keep booking code intact but hidden. Bump `site-version` meta, `?v=` and `version.txt` together on every publish.

## Brand Commitments
Name "Boston Drumming Co."; tagline "Learn. Practice. Play."; logo mark in `brand/`. Existing look is ember red/orange on near-black; the owner asked for a from-scratch redesign, so the look is open.

## Evidence on Hand
Logos, intro/outro videos and flyer in `brand/`. No playing videos, reviews, gig photos or measured tempo milestones yet: do not fabricate any. Placeholders must be clearly marked.

## Product Principles
1. Honest progress beats polish; never invent claims or proof.
2. The playing is the product: clips lead, copy supports.
3. Phone first, fast, readable at a glance.
4. Owner can update it by editing a small content list.
5. Lessons can return without rebuilding.
