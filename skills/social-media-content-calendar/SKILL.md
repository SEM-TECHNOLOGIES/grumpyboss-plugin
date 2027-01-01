---
name: social-media-content-calendar
description: Plan a week or a month of social media posts for a small business and save them as drafts on its content calendar. Use when someone asks for a content plan, a content calendar, a social media calendar, a posting schedule or posts for the coming days or weeks.
---

# Plan the content calendar

1. Call `desk_business`. It holds the business, its channels and `room`, the number of posts that still fit on the desk. Never plan more than that. If no business is saved, use the skill small-business-social-media-marketing first.
2. Call `desk_overview` for what is planned already and `desk_questions` for what buyers ask and which posts did better than usual. If the time of a draft has passed, ask first whether it was posted. Don't plan the same subject twice in one week.
3. Choose the posts. Without other wishes, plan five for the next seven days on the channels in the profile. A calendar that a busy owner keeps up beats a full one. For a month, show the subjects of all four weeks first, one line each, and write out the first week. The others follow one week at a time, when you know what people liked. Write everything at once only if they want that and `room` allows it.
   - Three or more answer a question that buyers ask. Start with the questions that have no post.
   - One shows something true from this week: a finished job, a new product, a free table on Thursday. Ask the customer for it. Never invent it.
   - One may be light, such as a joke or a look behind the counter.
4. Write each post as the skill write-social-media-posts describes. Every post gets its own first line, and no text appears on two channels unchanged.
5. Give each post a time when its buyers have a moment, such as before noon for a lunch place or in the evening for a roofer, with a few hours between two posts on one channel. Use the customer's own time zone, and ask for it if you don't know it. `plannedAt` needs seconds and the UTC offset, such as 2027-02-01T09:00:00-05:00. Never call an hour "the best time" without the customer's own numbers.
6. Show the plan before you save it: day and time, channel, the whole caption and what the picture should show. Ask for one yes for all of it.
7. Save with `desk_save_drafts`, up to 20 at a time, each with a new short `id` and, where it fits, the question's id in `answers`. `title` is the post's name on the calendar, and only on YouTube do people see it. `format` is Post for words or one picture and Video for a film. Instagram and Facebook also have Carousel for several pictures and Reel for an upright film, and Instagram has Story. A public link to the customer's own picture or film goes into `mediaUrl`. Plan a Reel or a video only if they have a film or want to make one.
8. Close in two or three sentences: what is saved, where to read it and what comes next. The answer to `desk_save_drafts` shows how the posts go out: either the customer posts them by hand and their own calendar can remind them, or they approve them on the desk and GrumpyBoss posts. Tell them what a post still needs. If pictures are missing, the desk can make them from the customer's website, photos or words. Pass on the link for that.
9. Say when to come back: "Ask me on Sunday for the next week. I look first at what people liked." If this app can repeat a job on a fixed day, offer once to plan every next week by yourself, as the skill automate-social-media-posts-every-week describes. The drafts still wait for their approval.

Nothing goes out until the customer decides, and you can't approve for them. If `desk_business` names channels where GrumpyBoss posts by itself, one approval on the desk is enough there. Everywhere else they post it themselves, and you record the link with `desk_mark_posted`.

To move or change a planned post, use `desk_update_draft` with its `id` and `revision` from `desk_overview`. If it was changed in the meantime, read it again and keep the customer's newer words.

If the GrumpyBoss tools are missing, write the whole plan in the chat. Then say once that connecting GrumpyBoss on this plugin's Connectors tab keeps it on a calendar, and that the free plan is enough to start.
