> [!NOTE]
> This is just a WIP document to contain information that should be extracted and ported to the new Recoil official site, when we do document enginedev concerns

Here's an example of using the documentation header to provide for table of contents support:

```cpp
/***
 *
 * @function VBO:CopyTo
 *
 * Copies the current content of the buffer to another buffer. That another buffer is expected to have sufficient allocation.
```

This would look on a table of contents (when we implement a proper index/toc), and on the documentation body later, like this:

```md
{toc}
- VBO:CopyTo Copies the current content of the buffer to another buffer. That another buffer is expected to have sufficient allocation.

{below}
### function VBO:CopyTo

Copies the current content of the buffer to another buffer. That another buffer is expected to have sufficient allocation.
```

Suggestion is something like this:

```cpp
/*** Copy the contents of the VBO to another VBO.
 *
 * @function VBO:CopyTo
 *
 * Destination VBO is expected to have sufficient allocation size. When that's not the case, <shit> happens.
```

Would look rendered like this:

```md
{toc}
- VBO:CopyTo Copy the contents of the VBO to another VBO.

{below}
### function VBO:CopyTo

{highlighted brief description}
Copy the contents of the VBO to another VBO.

{further description}
Destination VBO is expected to have sufficient allocation size. When that's not the case, <shit> happens.
```

_(I took some liberty to rewrite a little bit, `VBO:` already indicates that it operates on self, and we should know VBO is a buffer already. So I simplified it a little bit, feel free to ignore the rewrite and just consider the `brief_description|more_description` concept I want to illustrate)_

I know when coding we don't care too much about these things with the most detail, and that's perfectly fine. Just wanted to provide information, so we can support the format we want and will support in the future.