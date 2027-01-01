---
name: social-media-scheduler
description: Schedule social media posts for a small business, move or cancel them, and show what goes out next. Use when someone wants a post to go out on a certain day and time, has finished posts for the calendar, wants to change or take back a planned post, or asks what is planned and what still waits for their approval.
---

# Schedule the posts

A post goes out by itself when its channel is connected and it has a time, the customer's approval on the desk and, where the channel asks for one, a picture or film. You give it the time. The approval is always theirs.

Call `desk_business` first. It says on which channels GrumpyBoss posts by itself and whether each one is connected. Then call `desk_overview` for what is planned already.

- **A new post.** Take the customer's text as it is, or write it as the skill write-social-media-posts describes. Ask once for what is missing: the channel, the day, the time. Say the day and time back in words, such as "Friday 5 March, 9 am", so that "next Friday" means the same to both of you. Then save it with `desk_save_drafts`. `plannedAt` takes the customer's own time zone, with seconds and the UTC offset, such as 2027-03-05T09:00:00-05:00. That saves a draft. Say that it goes out at its time once they approve it on the desk, and pass on the link from the answer. Call it scheduled only when `desk_overview` says booked.
- **Posts that are written already.** A list or a whole week from this chat, a file or another app. Take the words as they are and save one draft for each post and channel, up to 20 at a time. Show the day, the time and the channel of all of them first and ask for one yes. If no business is saved yet, save the posts all the same and ask for the website afterwards.
- **Right now.** You can't post it. Save it without a time and pass on the link. In the window that opens the customer ticks only this post and presses "Approve and post now".
- **The same every week.** The desk doesn't repeat a post. Save one draft for each week, a month ahead at most, each with a first line of its own. For a new plan every week, use the skill automate-social-media-posts-every-week.
- **One post on several channels.** Save one draft for each channel, each with its own first line and a few hours between them.
- **Another time.** Use `desk_update_draft` with the post's `id` and `revision` from `desk_overview`, and send only the new `plannedAt`. When a whole week moves, show the new plan at the end.
- **Take it back.** Send `plannedAt` as null: the draft stays on the desk without a time. Remove it for good with `desk_delete_draft` only after asking.
- **Already booked.** An approved post can't be changed from the chat. The customer takes it off the schedule on the desk first, and then you can change it.

## What goes out next?

Answer from `desk_overview`, day by day and in the customer's time zone, because the times there are in UTC. For each post give the time, the channel, the first line and where it stands: booked, waiting for their approval, to be posted by hand, or what it still needs. Begin with the next post that needs something from them, and pass on the link that comes with the answer.

A draft whose time has passed did not go out by itself. Ask whether they posted it by hand, or offer a new time.

## Stay with what you know

- Never call an hour "the best time" without the customer's own numbers.
- Never say that a post is out before `desk_overview` says so.
- Where `desk_overview` says to post it by hand, the time is only a reminder. That happens on connected channels too, for example when the month's automatic posts are used up. Record it with `desk_mark_posted` once they tell you that it is out.

If the GrumpyBoss tools are missing, write the plan in the chat as a short list with day, time, channel and text. Then say once that connecting GrumpyBoss on this plugin's Connectors tab keeps it on a calendar, and that the free plan is enough to start.
