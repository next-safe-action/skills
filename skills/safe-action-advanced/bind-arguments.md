# Bind Arguments

## What Are Bind Arguments?

Bind arguments let you pass extra validated arguments to an action using `.bind()`. This is useful for passing resource IDs, configuration, or other data that isn't part of the form input.

## Bind Args Are Untrusted

**Bind args are not a security boundary.** Next.js sends bound values to the browser in plain text and the browser sends them back with every call, even when a Server Component binds them. Next.js encrypts only the variables captured by an inline `"use server"` closure, not `.bind()` values. A user can replace a bound ID with any other valid ID.

- `.bindArgsSchemas()` checks the shape of the value, not the right to use it. Always check ownership or permissions against the session.
- Never bind a secret, or a value the user must not change (price, role, plan). Read it on the server inside the action.

## Defining Bind Args

```ts
// src/app/actions.ts
"use server";

import { z } from "zod";
import { authActionClient } from "@/lib/safe-action";

export const updatePost = authActionClient
  .bindArgsSchemas([
    z.string().uuid(),  // postId — first bind arg
  ])
  .inputSchema(
    z.object({
      title: z.string().min(1),
      content: z.string(),
    })
  )
  .useValidated(async ({ bindArgsParsedInputs: [postId], ctx, next }) => {
    // postId comes from the client: check that this user can edit the post
    const post = await db.post.findById(postId);
    if (post?.authorId !== ctx.userId) throw new Error("Not your post");
    return next();
  })
  .action(async ({ parsedInput, bindArgsParsedInputs: [postId] }) => {
    await db.post.update(postId, {
      title: parsedInput.title,
      content: parsedInput.content,
    });
    return { success: true };
  });
```

## Using Bind Args on the Client

Call `.bind(null, ...args)` to create a bound version of the action:

```tsx
"use client";

import { useAction } from "next-safe-action/hooks";
import { updatePost } from "@/app/actions";

export function EditPostForm({ postId }: { postId: string }) {
  // Bind the postId as the first argument
  const boundAction = updatePost.bind(null, postId);
  const { execute, isPending } = useAction(boundAction);

  return (
    <form onSubmit={(e) => {
      e.preventDefault();
      const fd = new FormData(e.currentTarget);
      execute({
        title: fd.get("title") as string,
        content: fd.get("content") as string,
      });
    }}>
      <input name="title" />
      <textarea name="content" />
      <button disabled={isPending}>Save</button>
    </form>
  );
}
```

## Multiple Bind Args

```ts
export const transferItem = authActionClient
  .bindArgsSchemas([
    z.string().uuid(),  // fromWarehouseId
    z.string().uuid(),  // toWarehouseId
  ])
  .inputSchema(z.object({ itemId: z.string().uuid(), quantity: z.number().int().positive() }))
  .action(async ({ parsedInput, bindArgsParsedInputs: [fromId, toId], ctx }) => {
    // Both IDs come from the client: check access to each one
    await assertCanManageWarehouses(ctx.userId, [fromId, toId]);

    await db.transfer.create({
      fromWarehouseId: fromId,
      toWarehouseId: toId,
      itemId: parsedInput.itemId,
      quantity: parsedInput.quantity,
    });
    return { success: true };
  });

// Client:
const bound = transferItem.bind(null, warehouse1.id, warehouse2.id);
```

## Bind Args Validation Errors

If bind args fail validation, `ActionBindArgsValidationError` is thrown. It is caught by `handleServerError` and returned as `result.serverError`.

## Bind Args in Middleware

Middleware receives `bindArgsClientInputs` (raw, unvalidated):

```ts
.use(async ({ next, bindArgsClientInputs }) => {
  // bindArgsClientInputs is unknown[] — raw client inputs
  console.log("Bind args:", bindArgsClientInputs);
  return next({ ctx: {} });
})
```

Validated bind args (`bindArgsParsedInputs`) are available in `.useValidated()` middleware and in the server code function. In `.use()` middleware (pre-validation), only `bindArgsClientInputs` (raw) is available.
