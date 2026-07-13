# Example: File Upload (Avatar)

An avatar upload with a server-enforced size limit, byte-level content-type
validation, a generated safe name, and storage outside the web root. Client-declared
type and filename are never trusted.

## Folder tree

```
src/routes/(app)/account/avatar/
├── +page.svelte          # multipart form, single file input
└── +page.server.ts       # default action: validate size + magic bytes, store
src/lib/server/
├── storage.ts            # putObject to object storage / non-served dir
└── images.ts             # sniffImageType (magic-number check)
```

## Markup

```svelte
<!-- src/routes/(app)/account/avatar/+page.svelte -->
<script lang="ts">
  import type { ActionData } from './$types';
  let { form }: { form: ActionData } = $props();
</script>

<!-- enctype is required for file inputs to submit the bytes -->
<form method="POST" enctype="multipart/form-data">
  {#if form?.success}<p role="status">Avatar updated.</p>{/if}
  <label for="avatar">Avatar (PNG or JPEG, up to 2 MB)</label>
  <input id="avatar" name="avatar" type="file" accept="image/png,image/jpeg" required
         aria-invalid={form?.error ? 'true' : undefined}
         aria-describedby={form?.error ? 'avatar-error' : undefined} />
  {#if form?.error}<p id="avatar-error" class="error">{form.error}</p>{/if}
  <button>Upload</button>
</form>
```

`accept` is a UX hint only. The real checks are on the server.

## Action

```ts
// src/routes/(app)/account/avatar/+page.server.ts
import { fail } from '@sveltejs/kit';
import type { Actions } from './$types';
import { sniffImageType } from '$lib/server/images';
import { putObject } from '$lib/server/storage';
import { randomUUID } from 'node:crypto';

const MAX_BYTES = 2 * 1024 * 1024;

export const actions: Actions = {
  default: async ({ request, locals }) => {
    const data = await request.formData();
    const file = data.get('avatar');

    if (!(file instanceof File) || file.size === 0) {
      return fail(400, { error: 'Choose a file to upload.' });
    }
    if (file.size > MAX_BYTES) {
      return fail(400, { error: 'File is larger than 2 MB.' });
    }

    const bytes = new Uint8Array(await file.arrayBuffer());
    const kind = sniffImageType(bytes);   // inspects magic numbers, not file.type
    if (kind !== 'png' && kind !== 'jpeg') {
      return fail(400, { error: 'Upload a PNG or JPEG image.' });
    }

    // Generate the storage name. Never use file.name as a path (traversal risk).
    const key = `avatars/${locals.user.id}/${randomUUID()}.${kind}`;
    await putObject(key, bytes, kind === 'png' ? 'image/png' : 'image/jpeg');
    await locals.services.users.setAvatar(locals.user.id, key);

    return { success: true };
  }
};
```

## sniffImageType (magic numbers)

```ts
// src/lib/server/images.ts
export function sniffImageType(bytes: Uint8Array): 'png' | 'jpeg' | 'unknown' {
  // PNG: 89 50 4E 47 0D 0A 1A 0A
  if (bytes.length > 8 && bytes[0] === 0x89 && bytes[1] === 0x50 && bytes[2] === 0x4e && bytes[3] === 0x47) {
    return 'png';
  }
  // JPEG: FF D8 FF
  if (bytes.length > 3 && bytes[0] === 0xff && bytes[1] === 0xd8 && bytes[2] === 0xff) {
    return 'jpeg';
  }
  return 'unknown';
}
```

## Why this shape
- `enctype="multipart/form-data"` is required for the file bytes to reach the action.
- Size is checked against actual bytes, not a client claim. Also set a body-size
  limit at the adapter or reverse proxy so oversized requests are rejected before
  buffering. Read the whole file into memory only after the size check passes; for
  large files, prefer streaming to storage.
- Content type is determined by inspecting magic numbers, not `file.type` or the
  extension, which a client controls.
- The storage key is generated and namespaced by user; the client filename is never
  used as a path, avoiding traversal.
- Objects are stored outside the served static directory, so an uploaded file cannot
  be served back and executed as active content.

## Related references
- `references/security-checklist.md` (upload restrictions)
- `references/anti-patterns.md` (unrestricted file uploads)
