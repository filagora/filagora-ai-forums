---
title: Offer thread assist to staff
weight: 20
description: Add a button to your thread page that streams a suggested answer to staff, grounded in earlier threads, documentation and code.
doc_type: how-to
---

You end up with a button on your thread page that asks the model for a suggested reply, which staff read, edit and post themselves.

## Before you start

- [The chat turned on](/docs/packages/ai/turn-on-the-chat/). Thread assist is off while `AI_CHAT_ENABLED` is off.
- Optionally [thread vectors built](/docs/packages/ai-forums/let-the-chat-find-earlier-threads/), so the answer can be grounded in earlier threads.
- Routes, views and throttles are yours: the package supplies the engine.

## Steps

1. Give staff the entitlement. The ability `filagora.ai.thread-assist` maps to `operator.ai.thread_assist` in `config/filagora-ai-forums.php`. Point it at your own key under `gates` if you prefer. Granting it to members opens thread assist to them later, and they must still be able to open the thread.

2. Decide whether to show the button, and whether to accept a request, with the same check. `ThreadAssistGate` is true when the chat is on, the person holds the entitlement and they could open the thread themselves, so an answer can never paraphrase a forum they cannot see:

   ```php
   use Filagora\AiForums\Assist\ThreadAssistGate;

   abort_unless(app(ThreadAssistGate::class)->allows($request->user(), $thread), 403);
   ```

3. Plan the request, then stream it. `plan()` either finds a stored answer to replay, or searches for grounding and builds the prompt. Replaying costs nothing and searching costs an embedding:

   ```php
   use Filagora\Ai\Http\ChatReplyStream;
   use Filagora\AiForums\Assist\ThreadAssistService;

   $assist = app(ThreadAssistService::class);
   $plan = $assist->plan($thread, $request->user());

   return app(ChatReplyStream::class)->response(
       $assist->stream($plan, $request->user()),
       ['sources' => $plan->sources, 'notes' => $plan->notes],
   );
   ```

   The reply arrives as server-sent events in the shape the chat page reads: `delta` events, then a closing event that here also lists the sources used and any notes, such as an assumed version. See [Build a chat page](/docs/packages/ai/build-a-chat-page/) for reading the stream in the browser.

4. Know what the model sees. It gets the opening post and as many of the newest replies as fit, never a deleted or unapproved post. It is told the thread is other people's text and to treat it as data, and the answer has a likely cause, a suggested reply and what could not be told. Nothing is written to the thread.

5. Set the cost and the wording in the config. `assist.system_prompt` opens the instructions, `assist.source_limits` is how many excerpts of each source go in (keep them small: a thread plus many excerpts made a prompt that took the model a minute and a half to start), and `assist.cache_seconds` is how long a person's answer is kept, six hours by default. Answers are kept per person, because what is found depends on what that person may see, and are replayed while the thread is unchanged.

6. Set `assist.thread_route` to your thread page's route name. It receives `thread`.

7. Throttle the route, for example `throttle:10,1`, because each fresh answer costs money and the cache only helps on a repeat.

## Check it worked

As staff, press the button on a thread: a suggested reply streams in with links to the material it used. Press it again on the same unchanged thread and it appears again straight away, at no cost. A person without the entitlement gets a 403.

## Related

- [Let the chat find earlier threads](/docs/packages/ai-forums/let-the-chat-find-earlier-threads/)
- [Build a chat page](/docs/packages/ai/build-a-chat-page/)
- [AI for forums package reference](/docs/packages/ai-forums/)
