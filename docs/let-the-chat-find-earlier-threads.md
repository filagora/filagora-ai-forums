---
title: Let the chat find earlier threads
weight: 10
description: Build the thread vector index, fill it for a small trial and then in full, and switch it on so the chat can cite earlier forum threads.
doc_type: how-to
---

You end up with answered threads embedded in an index of their own, kept up to date as threads change, and a chat that offers the closest ones as sources.

## Before you start

- `filagora/filagora-ai-forums` installed, with `filagora-ai`, `filagora-forums` and `filagora-search` already working.
- [Embeddings turned on](/docs/packages/ai/turn-on-the-chat/) and a search engine that can store vectors.
- A queue worker, because threads are indexed as they change.

## Steps

1. Publish the config:

   ```bash
   php artisan vendor:publish --tag=filagora-ai-forums-config
   ```

2. Create the index in the search engine. The package keeps one vector for each thread that is approved, in an active forum and answered, in a vector-only index called `thread_vectors`, apart from the keyword index of the same threads:

   ```bash
   php artisan filagora:search:sync-settings --index=thread_vectors
   ```

3. See where things stand. The command is read-only and says what to run next:

   ```bash
   php artisan thread-vectors:status
   ```

4. Try a small run first. It prints the tokens and the cost, so you can see what the full run will spend:

   ```bash
   php artisan thread-vectors:backfill --limit=500
   ```

   The backfill checks the provider and the engine before it spends anything and stops at the first failure. Running it again is safe, because it overwrites, but do not run two at once.

5. Fill the rest:

   ```bash
   php artisan thread-vectors:backfill
   ```

6. Switch the index on and restart the queue workers. Until you do, threads are not indexed as they change and the chat does not search them:

   ```dotenv
   AI_THREAD_VECTORS_ENABLED=true
   ```

   After that a thread's vector is kept current when the thread or its opening post changes, or when it gains or loses an answer. A new reply that changes neither does not cause a new embedding.

7. Tune what is embedded with `thread_vectors.first_post_limit` in `config/filagora-ai-forums.php`. It caps how much of the opening post goes into the vector.

## Check it worked

`thread-vectors:status` shows the index with documents in it. Ask the chat a question an old, answered thread covers: the reply links to that thread, with the question and the replies most likely to hold the answer. A thread in a forum the person cannot open is never offered to them.

## Related

- [Offer thread assist to staff](/docs/packages/ai-forums/offer-thread-assist-to-staff/)
- [Add a retrieval source](/docs/packages/ai/add-a-retrieval-source/)
- [AI for forums package reference](/docs/packages/ai-forums/)
