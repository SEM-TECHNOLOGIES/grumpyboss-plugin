---
name: what-to-post-next
description: Read how a small business's social media posts did and choose what to post next. Use when someone asks which posts worked, what to post next or how their page is doing, or gives the link or the numbers of a post they published.
---

# Learn from what went out

1. If the customer gives a link or numbers, record them first with `desk_mark_posted`: the post's own link, the day it went out in `postedAt`, and only the counts they named. Leave out the others. Unknown is not zero. A post that isn't on the desk is saved first with `desk_save_drafts`, in its own words and without a time. Ask in one message for what is missing, such as the link or the text.
2. Call `desk_questions`. It compares each post with the usual post on the same channel, says when it is too early to tell, and puts the best question to answer next first. `desk_overview` has the link and the numbers of each post. If nothing has gone out yet, there is nothing to compare. Say so in half a sentence and go on with the skill content-calendar.
3. Say in two or three sentences what did better than usual, what was quieter and what you would do next. Speak plainly: "Your post about gluten got twice the usual views."
   - Compare only within one channel. A view on YouTube and a view on Instagram are not the same thing.
   - When it is too early, say so and name what is missing, such as the latest views of a post.
   - Don't explain a number with a cause that you can't see.
4. Suggest the next three posts: more of what did better, one question that has no post yet, and a quieter subject told in another way. Write them as the skill social-media-posts describes.
5. After one yes, save them with `desk_save_drafts`, each with a time and the question's id in `answers`.

If the GrumpyBoss tools are missing, work with the numbers the customer gives you in the chat, and compare only posts on the same channel. If they have none, ask what they sell and suggest three posts for this week.
