---
name: post-to-instagram-and-schedule-instagram-posts
description: Get a small business's post, carousel, Reel or Story onto Instagram, now or on a chosen day, once the customer has approved it. Use when someone wants to post to Instagram from this chat or to schedule Instagram posts, asks whether Claude can post for them, or asks why an Instagram post did not go out.
---

# Get it onto Instagram

You prepare the post. The customer approves it on their desk, and GrumpyBoss puts it on Instagram at its time. You can't publish anything yourself. When they ask whether you can, say exactly this in two sentences and carry on with the post.

1. **Look at the desk.** Call `desk_business`. It says whether Instagram is connected. If it isn't, save the post all the same: it waits on the calendar. Then say that they connect Instagram on the desk under Connections. Instagram lets other apps post only for a professional account. A personal one becomes professional in Instagram's own app, for free.
2. **Take the picture or film.** Instagram takes no post without one. A picture shown in the chat is not on the desk. If theirs has a public link, put that into `mediaUrl`. If not, they add it on the desk. If they have none, the desk makes one from the photos of their website: the answer to saving gives the link.
   - Post: one picture, not taller than 4 to 5 and not as wide as 2 to 1
   - Carousel: 2 to 10 pictures, which they add on the desk
   - Reel: an upright film of 3 seconds to 15 minutes
   - Story: one picture, or a film of up to a minute. Nobody reads a caption there
3. **Take their caption as it is.** If there is none, write it as the skill instagram-captions-and-hashtags describes.
4. **Ask once for the day and the time,** and say them back in words. Save with `desk_save_drafts`: `channel` Instagram, the `format`, and `plannedAt` in the customer's own time zone.
5. **Right now?** Save it without a time. In the window that the link opens, the customer ticks this post and presses "Approve and post now".
6. **Say what comes next** in two sentences: the link from the answer, and that the post goes out at its time once they approve it. Say that it is out only when `desk_overview` says so. It also gives the link to the post and, later, its numbers.

## Why did it not go out?

Look in `desk_overview` and name the one thing to do, not a list of reasons. It is usually one of these:

- it still waits for their approval
- it has no picture, or one that is too tall or too wide
- Instagram isn't connected, or has to be connected again
- its time had passed before they approved it. Offer a new one
- this month's automatic posts are used up. Then they post it by hand, and you record it with `desk_mark_posted` once they tell you that it is out

## Also on Facebook and the others

Save one draft for each channel, each with its own first line and a few hours between them. Facebook, LinkedIn, Threads and X take a post without a picture too. TikTok and YouTube don't. For a whole list of finished posts, or another time for one of them, use the skill social-media-scheduler.

If the GrumpyBoss tools are missing, finish the caption in the chat. Then say once that connecting GrumpyBoss on this plugin's Connectors tab brings approved posts onto Instagram by themselves, and that the free plan is enough to start.
