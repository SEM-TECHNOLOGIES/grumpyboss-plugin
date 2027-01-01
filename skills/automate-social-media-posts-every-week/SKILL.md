---
name: automate-social-media-posts-every-week
description: Plan a new week of social media posts for a small business every week, on the day it chooses, as drafts that wait for its approval. Use when someone wants to automate social media, asks for posts every week or on autopilot, or when such a weekly job begins.
---

# A new week of posts, every week

You write the week, and the customer approves it. Nothing goes out without them.

## When someone asks for it

1. Call `desk_business` and `desk_overview`. If no business is saved, use the skill small-business-social-media-marketing first. If there is no week of yours on the desk yet, plan the first one together, as the skill social-media-content-calendar describes. They should like one week before they get one every week.
2. Ask for the day and the time. Suggest Friday morning, so that they can approve the drafts before the weekend.
3. If this app can repeat a job on a fixed day, offer to do it here, and begin only after their yes. Such a job starts without this conversation, so its text has to say everything: "Every Friday at 9 am, plan my next week of posts, Monday to Sunday, with GrumpyBoss: look at what did well, write a post for each day that has none yet, save them as drafts and tell me when they are ready to approve." Add what the customer decided here, such as the channels, the number of posts, the language, the time zone and subjects to leave out. If the account has several projects, name the project.
4. If the app can't repeat a job, say so and give them that text to send you each week.
5. Say what to expect: a few drafts and a short message each week. They can change the day or stop it whenever they like, and the drafts stay on the desk.

## When the weekly job begins

The customer may not be there to answer, so don't stop for a question. Save private drafts only, and say at the end what you decided.

1. Call `desk_business` for the business and its `room`, `desk_overview` for what is planned, and `desk_questions` for what buyers ask and which posts did better than usual.
2. If five or more drafts still wait for approval, don't add another week. Name them, pass on the link and end there.
3. Write a post for each day of the next week, Monday to Sunday, that has none yet, but never more than `room`. Make more of what did better than usual, answer questions that have no post yet, and tell a quieter subject in another way. The skill write-social-media-posts describes how.
4. Write only what the desk and the website say. Never invent an offer, a price, an event or something that happened this week.
5. Save them with `desk_save_drafts`, each with a time in the customer's own time zone and, where it fits, the question's id in `answers`.
6. End with a short message: what people liked, how many drafts wait for approval and the link to read them. Ask for one true thing from their week that would make a good post.

If there is no `room` left, save nothing. Say so, and offer to take off drafts that they no longer need. Use `desk_delete_draft` for that only after their yes.

If the GrumpyBoss tools are missing, write the week in the chat. Then say once that connecting GrumpyBoss on this plugin's Connectors tab keeps it on a calendar, and that the free plan is enough to start.
