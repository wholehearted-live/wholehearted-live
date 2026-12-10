# WholeHearted site — handoff notes (Oct 3, 2026)

## What changed this session
- **New page `/protocol`** — long-form Metabolic Reset funnel modeled on claudiapadron.com/protocol-4409 and andryam.com/protocol.
  - Files: `SRC/pages/protocol.astro`, `SRC/layouts/ProtocolLayout.astro` (logo-only header, no nav, FDA disclaimer footer),
    `SRC/components/ProtocolCTA.astro`, `SRC/components/AsSeenIn.astro`, `SRC/components/LineIcon.astro`.
  - All CTAs → `LINKS.unicity.tryIt` (ufeelgreat.com/c/wholehearted). Sticky CTA bar on mobile.
- **Molly is front and center** across the site (Chris removed): About page rewritten as "Meet Molly" with her full story;
  homepage has a "Hi, I'm Molly" card; protocol page uses a condensed version of her story + commission/results disclosure.
- **Credentials:** Certified Health Coach (program TBD), Functional Nutrition, Pastoral Counselor, BS Family & Child Studies.
- **"As Seen In" scrolling logo banner** — logos in `public/press/` (transparent PNGs). Claims verified by Chris.
- **Line icons** replaced emoji on benefit cards and the site-wide TrustBar ("ER Nurse Reviewed" → "Faith-Centered Coaching").
- **Colors** added to `SRC/styles/global.css`: `--color-clay: #a94f4b`, `--color-blush: #f7eeea`.
- **Homepage hero** primary button → "Start the 90-Day Reset" (/protocol).
- **Event page** error fallback email → hello@wholehearted.live.

## Oct 4 (second machine)
- Repo now on GitHub (private `cbroadlnc/wholehearted-live`); clone lives at `C:\Users\cbroa\code\wholehearted-live` — not in iCloud.
- `/protocol`: new banner `public/protocol-banner.jpg` at top (tagline "Reversing Insulin Resistance" removed from the image — disease claim).
- `/protocol`: "Real People, Real Results" before/after grid, 10 people, photos cropped from their graphics into `public/results/`.
  Summaries deliberately trimmed to weight/inches/energy/sleep/cravings — the original graphics claim diabetes, AFib, depression,
  etc. reversed and people coming off meds; don't add those back. Dr. Kenny + Andrya marked as Unicity distributors (confirm others).
  Permission to use all graphics confirmed by Chris.
- DNS: metabolicmolly.com now points at Netlify (domain aliases added). molly@metabolicmolly.com is Google Workspace (MX smtp.google.com,
  SPF includes Google + LeadConnector + Mailgun, Google DKIM added). GHL sends from `health.metabolicmolly.com` — leave those records.

## Oct 4 launch prep (second machine)
- SEO: search indexing ON (robots.txt allows all + sitemap; home/about/live/shop/protocol index, /app noindex).
  Protocol title/description, 1200x630 share images (og-default.jpg, og-protocol.jpg), Organization + founder schema with sameAs.
- Social links real: facebook.com/MetabolicMolly, instagram.com/metabolicmolly, tiktok.com/@metabolic_molly (footer hides empty links).
- Results data shared in SRC/data/results.ts — used by /protocol and /shop. Shop's sample testimonials (Lisa M., David R., etc.) removed.
- Event page + EventLayout deleted; /event 301s to /protocol/. metabolicmolly.com root 301s to /protocol/, other paths to same path.
- Molly's photo: public/team/molly.jpg (home, about, protocol). Protocol header is now the Metabolic Molly banner.

## Still to do
- [ ] Name for "Community member" (last results photo). Typical-results figure for the disclosure if Unicity provides one.
- [ ] Confirm Netlify HTTPS certificate for metabolicmolly.com is issued.
- [ ] Google DKIM: click "Start authentication" in Admin → Email setup status. Connect molly@ Gmail to GHL (2-way sync).
- [ ] Molly's intro video → set `heroVideo` at top of `protocol.astro` (YouTube/Vimeo embed URL).
- [ ] Health coach certification program name.
- [ ] Consider a more personal headline (e.g., "Molly's 90-Day Metabolic Reset").
- [ ] Submit sitemap in Google Search Console (wholehearted.live/sitemap.xml) after launch.
- [ ] Optional: drop FDA mark from banner (FDA logo policy); keep GMP seal.

## Email plan (decided Oct 3): molly@metabolicmolly.com = Google Workspace inbox + GHL tracking
Current state: root domain is GHL's sending domain (MX → Mailgun, SPF includes leadconnector + mailgun, DMARC p=none).
Order matters so no mail is lost:
1. [ ] Sign up for Google Workspace for metabolicmolly.com (mailbox molly@). Add Google's TXT verification record.
2. [ ] GHL → Settings → Email Services: add dedicated sending subdomain `mail.metabolicmolly.com`, add its DNS records, verify, make default.
3. [ ] Root MX → `smtp.google.com` (remove mxa/mxb.mailgun.org). Root SPF → `v=spf1 include:_spf.google.com ~all`. Add Google DKIM.
4. [ ] Remove old root-domain sending domain from GHL Email Services.
5. [ ] GHL: connect molly@ Google mailbox with 2-way email sync; set Molly's staff email to molly@metabolicmolly.com.
6. [ ] Test send/receive both ways; confirm emails appear on the GHL contact.
Also fix wholehearted.live: MX is split between Google and Mailgun (inbound mail to hello@ may be lost) and it has no DMARC.

## Run locally
npm install && npm run dev   →  http://localhost:4321/protocol

## GoHighLevel — Metabolic Coach AI (updated Oct 4, 2026)
Existing setup (built with A.I.M.): FB/IG comment → public reply → DM → "Metabolic Coach" Conversation AI (auto-pilot);
"PPP No Purchase Follow Up" sends 3 DMs over ~21h after the "sent link" tag. No email follow-up exists yet.
Changes made Oct 4 (saved + tested in the agent's practice chat):
- Prompt replaced with `ghl/metabolic-coach-prompt.txt` (backup of the old one: `ghl/metabolic-coach-prompt-ORIGINAL-2026-10-04.txt`).
  Honest if sincerely asked "real person or bot?"; answers price immediately ($159/mo subscription, $169 one-time);
  SMS consent wording; stricter health rules; no income talk; only Molly's order link https://ufeelgreat.com/c/wholehearted.
- Knowledge Base Trigger added: "Metabolic Molly" KB (was not connected before; bot had invented $179).
- Contact Info actions added: Primary Metabolic Concern, How long struggling. (Name/email/phone are saved natively.)
Still to do:
- [ ] Upload `ghl/approved-answers.txt` to the Metabolic Molly KB. Confirm Balance timing (10–15 min before largest meal).
- [ ] Remove "Great Prompts to build your Unicity business.pdf" from the KB; drop one GLP-1 duplicate; review doctor-leave-behind.
- [ ] Build an email nurture series for "sent link" + not purchased (emails are collected but never used).
- [ ] A2P 10DLC registration before any marketing texts. Fill in agent "Business Name".

## GoHighLevel — Email Nurture (built Oct 4, 2026, DRAFT — not published)
Workflow "Email Nurture - Sent Link, Not Purchased" (folder 1.0 PPP Automations).
Trigger: tag added "sent link". Steps: Email 1 → 2d → Email 2 → 2d → Email 3 → 2d → Email 4 → 3d → Email 5 → 3d → Email 6 → 4d → Email 7 → 5d → Email 8 → Goal.
Goal event: tag added "purchased feel great system" — contact jumps to the goal and stops getting emails.
From: Molly Broad <molly@metabolicmolly.com>. Click tracking on. Copy: `ghl/email-nurture-series.md`; HTML per email: `ghl/emails/` (regenerate with `node ghl/build-email-html.cjs`).
- [x] Test email sent to c.broad.1@hotmail.com and approved.
- Settings: Stop on response ON; send window 8 AM–7 PM in each CONTACT's timezone (audience is worldwide; GHL falls back to account tz = Pacific if unknown), all 7 days. Bot (Conversation AI) is NOT on the Email channel — replies go to Molly (molly@ → Gmail).
- [ ] Reply test: reply to the test email and see whether it lands in Gmail, GHL Conversations, or both.
- [ ] Confirm the bot saves emails to contacts (only 1 of 487 "sent link" contacts had an email as of Oct 4).
- [x] Published Oct 4. Full test passed on c.broad.1@hotmail.com: enrolled → Email 1 sent → purchased tag → goal → removed.
- Replies to these emails land ONLY in GHL Conversations (not molly@ Gmail). Molly should use the LeadConnector app and/or a Gmail alert workflow.
- Backlog: only ~48 engaged contacts have an email (incl. some buyers); ~20k FB/IG contacts have no email and can only be reached via comments/lives or a custom-audience ad (Meta 24h messaging rule).

## Oct 4 evening — follow-up gap found and fixed
- "A.I. Sent Link" workflow has NO trigger and no runs in 60+ days → nothing has tagged "sent link" since ~early Sept, so
  "PPP No Purchase Follow Up" (3 DMs) and the email series never fired. Tell A.I.M.; DM follow-up still depends on that tag.
- Email Nurture now has a 2nd trigger: Contact changed → Email has changed (fires when the bot captures an email).
  Allow re-entry OFF (prevents double enrollment). Timezone = contact timezone. Stop on response ON.
- Chris bulk-added the 184 non-buyer contacts with email (5:41 PM PDT Oct 4). Email 1 executed for all; 0 skipped.
  A few are junk addresses (e.g., squarespace / Google no-reply) — remove from workflow/contacts.
- Note: buyer exclusion on the new trigger isn't possible in the trigger filter; buyers who get tagged later exit via the Goal.
- Fix for "sent link": Metabolic Coach now has a bot action "Trigger a Workflow: Tag sent link" → runs "A.I. Sent Link"
  (adds tag "sent link") every time the bot sends https://ufeelgreat.com/c/wholehearted. That re-enables PPP No Purchase
  Follow Up (DMs) and the email series' original trigger.
- Stage tags in Email Nurture: after each email an Add Tag step adds "nurture - email 1" … "nurture - email 8".
  Filter contacts by these tags to see where everyone is. The 184 bulk-added on Oct 4 already passed Email 1, so they
  start collecting tags at "nurture - email 2".
- Verified 6:10 PM PDT Oct 4: test contact "Test Nurture" (c.broad.1+test@hotmail.com) was created with no email, then had an
  email added. It entered Email Nurture through the "email added" trigger, got Email 1 and the stage tag, and is now on the 2-day wait.
  So anyone who gives the bot an email gets the info by email, even if the chat ends there.
  [ ] Remove the test contact from the workflow (or tag it "purchased feel great system").

## Oct 8–10, 2026 — GHL bot gating, prompt fixes, follow-ups (updated Oct 10)
Repo moved: now github.com/wholehearted-live/wholehearted-live (old cbroadlnc URL redirects). This PC's `git push` has no GitHub auth; edits were made through the GitHub web editor.
- **Chat widget:** GHL widget id swapped to `6ac80de00e60a54e32d925a1` in `SRC/layouts/BaseLayout.astro` and `ProtocolLayout.astro` (live on / and /protocol). Old id was `69dc1df59f3b6f8188df315e`.
- **Metabolic Coach prompt (edited in GHL, not in repo):** ask for email ONCE (optional); if given, say info is on its way to that email; if declined/skipped, send the VIDEO link https://www.youtube.com/watch?v=uVgkgXNbbuo in the next reply; order link https://ufeelgreat.com/c/wholehearted at buying signals / after video interest. Never re-ask email after a "yes". Inbound-link "do not respond" rule kept. Original sections saved only in a session scratchpad (lost) — the earlier prompt backup is `ghl/metabolic-coach-prompt-ORIGINAL-2026-10-04.txt`.
- **Agent settings:** "Reactivate bot after" 720 -> 60 minutes. Max messages per conversation still 20 (consider ~40). Actions: Tag sent link (order link -> A.I. Sent Link), Video follow-up (video link -> PPP Video Follow Up), plus Contact Info actions.
- **Channel gates (Deploy tab, Include tags):** Instagram = `ig comment lead`; Facebook = `fb comment lead`; TikTok = `tiktok dm lead` only. SMS, WhatsApp, Live chat, Chat widget are open (no tag filter). SMS is approved/authorized but not yet gated or used; WhatsApp: no action.
- **Gotcha:** a gate silences anyone without the tag. An incident Oct 8 11:29 PM–Oct 9 11:36 AM left typed-reply leads unanswered because the tag was added after the first DM. Fix: tag + activate bot BEFORE the first DM in the workflows. Contacts created before the tagging system are untagged and ignored if they message without commenting again.
- **Workflows (folder "1.0 PPP Automations"):**
  - `IG - PPP Comment -> DM -> AI`: trigger keyword filter (Contains phrase): PROTOCOL, INFO, START, LINK, CODE, RESET, ENERGY, WEIGHT, CRAVINGS, SUGAR, TEA, METABOLIC. Adds tag `ig comment lead` + Update Conversation AI bot (Metabolic Coach, Active) before the Instagram DM.
  - `FB - PPP Comment -> DM -> AI`: adds tag `fb comment lead` + activates bot after Create Opportunity, before the Messenger DM. [x] Keyword filter applied Nov 20 (see below).
  - `TikTok DM - Tag Lead` (new, published): trigger Customer replied, Reply channel = TikTok -> Add Tag `tiktok dm lead` -> activate Metabolic Coach. Re-entry OFF. Not yet tested with a live TikTok DM. Existing contact Metabolicreboot is untagged (first message read "undefined").
  - `PPP Video Follow Up` (new, published, no trigger; started by the bot's "Video follow-up" action): tag `sent video` -> wait 3h -> if purchased (`purchased feel great system`) stop; else IG or FB DM "what did you think of the video?" -> wait 17h -> DM with order link. Re-entry OFF, stop on response ON.
  - `PPP No Purchase Follow Up`: still published, but its NOT PURCHASED branch ends with no DMs; superseded by the video follow-up. Left as is.
- **Cleanup candidates:** empty draft "New Workflow 1785788185018"; test contact "Test Nurture" still in Email Nurture; junk addresses in the nurture list; PPP Loom Follow Up (draft, 269 enrolled); TikTok Comment Reminder (draft).
- **Open:** FB keyword filter; live TikTok test; SMS opt-in tag + gate + approved follow-up copy; bot on/off for leads Molly is answering by hand (Susan, Kent, Deborah); Alice Servina reply draft.

### Oct 10 (later) — bot prompt v2, do-not-contact, Zoom call
- **Prompt (live in GHL, 1774/2000 words):** standard ask once interest shows: "Would you like me to send you more info on what my family and I use? If so, what's the best email for me to send it to? (Totally optional!)" — never offer "here or email"; after an email: "on its way" + video, no choices. Then one optional SMS/phone ask with consent wording. Order: VIDEO first (explains the science), ORDER LINK last (after they react to the video or ask how to buy). Keywords CODE/PROTOCOL/LINK/RESET/INFO/START start email-then-video, not the order link. Added objection replies (doctor, already know, "just making money", fine), "many people use it as part of their routine" + "everyone's experience is different", and a STOP REQUESTS rule. Pre-trim backup: `ghl/metabolic-coach-prompt-2026-10-10-before-trim.txt`.
- **Do not contact:** workflow "Do Not Contact - Stop Request" (no trigger; adds tag `do not contact`, bot Inactive) runs from the agent action "Do not contact". Eugene S Roth set manually (tag + bot Inactive, auto-reactivate off). Caveat: IG/FB comment workflows set the bot Active again if he comments; fix = exclude `do not contact` in each Deploy-tab channel filter. [ ] Not done.
- **Science & Stories Zoom call:** live every **Tuesday 9 PM ET**. The Zoom link was removed from the bot prompt on purpose — it is for EMAIL only. [ ] Add a weekly "Join me live Tuesday 9 pm ET" line + link to the Email Nurture series (not checked whether current emails mention it).
- **Results/testimonials:** Chris has video testimonials (links to come). Plan: add approved testimonial links to the prompt with a matching rule (concern -> one testimonial, with the results-vary line, distributor flagged). Photos alternative: KB text file + picture-sending workflows (not built).
- **Still open:** third follow-up after the order link (ask email/phone if missing); FB comment keyword filter; live TikTok DM test; SMS gating.
- **Testimonials (live in prompt, 1997/2000 words):** after concern + how long the bot asks "Would you like to see a short story from someone who uses the protocol and had a similar situation?" -> sends ONE matching link (20 videos grouped: Amish default for weight/fatty liver/cholesterol/cravings; Type 2 x5; Type 1 x3; neuropathy; kidney x2; gut x4; autoimmune/hormonal x3 incl. Andrya = distributor; memory) + "That's one person's experience. Individual results vary." Never describes the video; max 2 per chat. Then standard email ask -> video -> phone ask -> order link last. Declining the story goes straight to the email ask. Tested in the agent practice chat (weight, Type 2, no-thanks paths). Prompt is full: any addition needs an equal trim. [ ] Watch real conversations for a few days.

### Nov 9, 2026 — conversation review + prompt fixes
- Review of live threads (Oct 24-Nov 9): replies ~1 min; flow works (story -> email ask -> video -> follow-up). Problems found: (1) story offer looped 3x for one lead (Jerry, Oct 24) even after "Please"; (2) "where can I buy it" got a permission question instead of the order link; (3) a story offer named a disease; (4) bot gave personal opinions ("I love how clean it feels"). Also IG reel-sharers (Sonjasaroni 59 msgs, Daddysthatlove 24) get no bot reply because of the inbound-link rule — reply by hand.
- Prompt fixes saved: story offer asked ONCE; any non-"no" reply counts as yes; never name a disease in the offer; buying/where-to-buy questions get the order link in the same reply; no personal opinions about taste/feel. Practice-chat tests passed (Please -> story; unclear reply -> no loop; buy question -> link).
- Editor word limit is now 8000 (was 2000). Instagram comment trigger now includes keyword DRINK (Oct 23).
- **Nov 9 (later):** KB gap "Circulatory Health Support" answered (plain wording, study NOT cited unless the lead asks for the paper: Horton et al., Am J Physiol Heart Circ Physiol 2025, doi 10.1152/ajpheart.00826.2024). Paper PDF intentionally NOT uploaded (too long/confusing). Prompt now says: 5th-grade reading level, plain words, caring acknowledgment of the person's concern. ~16 other KB gaps still open (chronic conditions 226x, ED 96x, nutrition 72x, symptoms 65x, country availability 37x). Draft/answer text: ghl/kb-circulation-answer.md.
### Nov 20, 2026 — FB comment keyword filter applied
- `FB - PPP Comment -> DM -> AI` trigger now matches IG: Contains phrase = PROTOCOL, INFO, START, LINK, CODE, RESET, ENERGY, WEIGHT, CRAVINGS, SUGAR, TEA, METABOLIC, DRINK; Page is Metabolic Molly; Post type is Published post; first-level comments only. Saved, still Published, verified after reload.
- Effect: FB comments WITHOUT one of these words no longer get the auto-reply/DM/bot (before, every first-level comment did). Add new keywords to BOTH IG and FB triggers.
- **Human handoff (built Nov 20 AM):** bot action "Needs Molly" (prompt section NEEDS MOLLY: asks for Molly/a call, unanswerable question, medication/pregnancy/serious health, upset, ordered/needs help starting, outside US, business/income) -> workflow "Needs Molly - Alert": tag `needs-molly` -> assign to Molly -> in-app notification "Needs Molly: <name>" (opens Conversation) -> email to Molly -> bot Inactive. "Customer ordered" also fires Needs Molly.
  - [x] Tested Nov 20 11:21 AM PST via "Test workflow" on contact Test Nurture: all 6 steps Executed/Success (tag added, owner = Molly, both notifications, bot step). `needs-molly` tag removed from the test contact afterward. [ ] Confirm with Molly that the app notification and email arrived.
  - The bot-Inactive step shows "Reactivate after" checked with a BLANK value; it still logged Success, but how long the bot stays off is unknown. Consider setting a value (e.g., 24 hours) or unchecking it.
  - The real trigger (the bot deciding to fire "Needs Molly" in a live chat) is not yet tested.
  - Nov 20: added step "Task for Molly" (after Assign to user): task "Reply personally to <name>", assigned to Molly, due in 1 day (lands as midnight PST the next day; units are days only). Re-tested 11:38 AM: task created correctly; test task marked done and tag removed.
  - Trust Center (Nov 20): A2P Brand Approved, Campaign Approved; SHAKEN/STIR + CNAM Approved; opt-out "Reply STOP to unsubscribe." / sender "Thanks, MetabolicMolly" set. So only the phone number is missing (released? held by A.I.M.?). Ask A.I.M. before buying one; any new number must be attached to the approved campaign.
  - Toll-free verification pages (Nov 20, not yet deployed): `/privacy`, `/sms-terms`, `/sms-opt-in` (ProtocolLayout, shared `SRC/components/LegalArticle.astro`), linked in the protocol footer. netlify.toml serves them directly on metabolicmolly.com (200, no redirect) above the catch-all. Form answers: `ghl/toll-free-verification.md`. [x] Bot SMS consent wording updated in GHL to match `/sms-opt-in` exactly (+ "Use this wording exactly."), and `metabolicmolly.com/sms-terms` added to APPROVED OUTBOUND LINKS. Practice-chat test passed (exact wording sent; it arrived in the same reply as the video, not as a separate message). Prompt now 2603/8000 words; repo copy `ghl/metabolic-coach-prompt.txt` is outdated. [ ] Confirm the business name matches the GHL Business Profile. [ ] Add an opt-in confirmation text workflow once a number exists.
  - **Nov 20 — unread inbox cleanup:** 508 unread conversations older than 48h marked read (517 → 9). Nothing deleted. Seema Ds (Nov 18) got no bot reply (old untagged-contact gate issue).
  - **Nov 20 — Metabolic Molly KB cleanup:** deleted the 4 Aug-11 rich-text articles (old "link-first, don't name the product" instructions that conflicted with the prompt; summary in `ghl/kb-archive-2026-11-20.md`); deleted files doctor-leave-behind (clinician trial claims), glp-1 dark duplicate, ulabsfaqeng (distributor/business language). Added FAQ "How do I use Balance and Unimate…" (Unimate morning + lunch; Balance right before biggest meal, per ufeelgreat.com How to use; safety → doctor). Rexall FAQ now matches the prompt's exact reply; privacy FAQ links metabolicmolly.com/privacy (also added to prompt APPROVED OUTBOUND LINKS, 2615/8000 words). Order page re-crawled + weekly auto-refresh on. Live page confirms $159 sub with free shipping + free Discovery Kit on first order, $169 one-time, 90-day guarantee. Practice chat checks passed (Rexall, Balance timing + meds → doctor, privacy link).
  - The account now shows a toll-free number "Molly's number" +1 888-634-0608 in the dialer (toll-free verification pending).
  - SMS alert to Molly NOT possible yet: the account has no phone number (Settings → Phone System shows none; only a verified caller ID +1 513-268-6062, which is for calls). Options: buy an LC Phone number + A2P registration (cost), or use the LeadConnector mobile app push notifications (free; the in-app notification step already exists). Molly's user phone is set (+1 937…).
  - Not covered: messages the bot ignores (links/reel shares), untagged contacts outside the channel gates, email replies (GHL Conversations only). Molly removes `needs-molly` by hand when done.
- Gotcha: the FB trigger editor loads its saved filters as blank boxes (seen Oct and Nov). Re-enter all filters before saving, or it may overwrite them.

- **Nov 9 (KB gaps):** all 17 "Knowledge gaps" in the Metabolic Molly KB answered (0 open): circulation, chronic conditions, nutrition, symptoms, sexual health, respiratory/smoking, musculoskeletal, sleep, pricing, product identification (Unicity; not sold in stores), regional availability ("check order page / I'll ask my team"), store hours (online only), provider search, advertising, privacy, referral credits, gibberish. Health answers: plain language, no medical advice, see doctor, "everyone's experience is different", offer story. Practice-chat checks passed (shipping, sleep, Rexall/store hours). Open: the "I can ask my team" promise has no follow-up mechanism (nobody is notified); check the KB gaps tab again in a week for new questions.

### Dec 10, 2026 — new first link: multilingual insulin resistance video
- **Short link** `metabolicmolly.com/video` (also www. and `wholehearted.live/video`) → 302 to
  `makelifebetter.info/video?uid=wholehearted&lang=en&shop=https%3A%2F%2Fufeelgreat.com%2Fc%2Fwholehearted`
  ("What is Insulin Resistance?", 17 languages, Molly's shop link built in). Set in `netlify.toml`; change the target there only.
- **Bot prompt (live in GHL):** APPROVED OUTBOUND LINKS "Video:" line and the VIDEO message now use metabolicmolly.com/video
  ("Start with this short video. It explains insulin resistance in a simple way, and you can pick your language: …"). Order link still sent with it.
  Practice chat passed (INFO → email ask → "no thanks" → new VIDEO message). Repo `ghl/metabolic-coach-prompt.txt` is still outdated.
- **Video follow-up action** condition now: "Every time I send the video link https://metabolicmolly.com/video in a message."
  [ ] Practice chat can't show actions — confirm on the next real lead that `sent video` gets tagged / PPP Video Follow Up runs.
- **Email Nurture Email 1** (live + repo): "Start with this short video: https://metabolicmolly.com/video" + insulin-resistance description.
  Email 4 deliberately still uses the YouTube explainer (it's about the 2-step routine).
- [ ] Confirm with Unicity/A.I.M. that `uid=wholehearted` credits Molly on makelifebetter.info.

### Dec 10, 2026 (later) — more email sign-ups (bot only)
- EMAIL COLLECTION question is now: "Want me to keep you in the loop? I'll email you simple tips, real stories, and updates when I go live. What's the best email? (Totally optional!)"
  (Promise matches the existing nurture series: tips = Email 2, stories = Email 5, live = Email 7. Don't promise a weekly email or the Zoom link unless the emails send them.)
- Skip/decline no longer means "never ask again": one SECOND EMAIL ASK is allowed. It lives in AFTER THE VIDEO ("EMAIL REMINDER (required)")
  because the rule under EMAIL COLLECTION alone was ignored in testing. Max 2 email asks per conversation; never after a 2nd no, a stop request, or an email.
- Practice chat passed: INFO → new question → "no thanks" → video + order link → "thanks, I'll watch it tonight" → reply ends with the email reminder.
- Seen in testing, not changed: the SMS offer did not appear after the decline, and "thanks" got a short reply instead of the ORDERING message.
- [ ] In a week or two, compare how many new contacts have an email vs. before.

### Dec 10, 2026 (evening) — bot review + fixes A–F
Reviewed 8 real conversations (Dec 10 IG leads + Nov "sent link" threads). Main leak: the story message ended on the email ask,
so leads who didn't want to give email stopped and never got the video or order link (Molly sent the video by hand 3x today).
Also: story offer repeated (Victor 3x, David 2x), a "which drink?" buying signal answered then stalled, a reply with no question
(Anthony), and the Video follow-up action fired on a story link (Victor). Facebook/IG block messages 7 days after the lead's last one.
Changes in the live prompt (10 paragraphs edited; no other text touched):
- **A. Story step:** story reply now ends with "Want the short video that explains what's going on behind [concern]? 💛", never the email ask.
  Any reply but a clear no → VIDEO message.
- **Email ask moved:** the standard email question now ends the VIDEO message (replaces "Just let me know once you've ordered!" when no email is saved).
  Keywords (INFO, CODE…) now go straight to the VIDEO message. 2nd ask = EMAIL REMINDER in the first reply after the video, only if they ignored the question.
- **B. Buying signals:** story offer asked once ever; product/price/"which drink" questions get the answer + VIDEO message in the same reply.
- **C. NO DEAD ENDS:** every reply ends with one question until the VIDEO message is sent.
- **E. NOT METABOLIC** (pain, injury, sleep, mental health): no story; doctor line once, offer the general video once; any non-no reply → VIDEO message.
- **F.** SMS offer marked REQUIRED right after an email or a decline; thanks / ok / I'll watch / emoji count as positive → ORDERING message.
- **D. Video follow-up** condition: "Only when my outgoing message contains the exact text metabolicmolly.com/video. Do NOT trigger for story links (youtube.com, youtu.be, tiktok.com) or any other link."
Practice chat passed: (1) weight → 25 yrs → yes → story + video question → sure → video + order + email question → thanks → order link + email reminder;
(2) low energy → few years → "which drink?" → Unimate answer + video + order + email question → no email → SMS offer;
(3) knee pain → doctor + video offer → "10 years" → video + order + email question.
- [ ] Check a few real threads in 2–3 days: do more leads reach the video, and does `sent video` only appear after metabolicmolly.com/video?
