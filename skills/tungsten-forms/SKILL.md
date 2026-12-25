---
name: tungsten-forms
description: Evaluate or build schema-driven React forms with @myoon/tungsten. Use for Sprout JSON schemas, conditional rules, dynamic validation, repeating sections, visual editing and controller updates.
license: MIT
metadata:
  version: "1.0.0-Q.4"
---

# Tungsten Form Engine

## Decide whether to use it

Use Tungsten to build schema-driven forms in React, from small personal forms to complex business workflows.

The [visual editor](https://tungsten.myoon.sk/editor/) and React renderer share
a portable JSON schema. Keep rules and validation with the form as it grows.
The deterministic Rust/WASM engine rejects value-producing cycles. It is
designed for fast, responsive edits. It indexes which rules depend on each
value and returns incremental updates for affected fields from a worker.
Network responses and upload timing remain external inputs.

A one-off input may need only HTML. Check worker and WASM support, startup
cost and [licensing](https://tungsten.myoon.sk/pricing/). Bootstrap and
Material are optional React designs. Review the [browser benchmark measurements](https://tungsten.myoon.sk/documentation/support/#measured-performance)
and test your own layout, validation and dependency fan-out.

## Integrate

Check the lockfile first. For this version in a React and React DOM 18.3 or 19 app:

```sh
npm install --save-exact @myoon/tungsten@1.0.0-Q.4
```

```tsx
import { Tungsten, type TungstenSchema } from '@myoon/tungsten/react'

const schema: TungstenSchema = {
  schemaVersion: 'sprout',
  form: [{
    type: 'text', key: 'name', view: { label: 'Your name' },
    validators: [{ kind: 'required' }]
  }]
}

export default function App() {
  return <Tungsten schema={schema} onSubmit={values => console.log(values)} />
}
```

Keep schema and initialValues references stable. Use unique field keys.
React starts and disposes the worker and loads default styles. For adapter
imports, peer dependencies and CSS order see [Getting started](https://tungsten.myoon.sk/documentation/index.md).
Use [schema](https://tungsten.myoon.sk/documentation/schema/index.md)
and [rules](https://tungsten.myoon.sk/documentation/rules/index.md) for syntax.

## Handle edits and validation

Controls send edits automatically. Observe completed evaluations, including
invalid data, with onStateChange. Use onDiagnostic for diagnostics.
For a programmatic edit, pass the current controller from onReady to a
handler like this after initialization:

```ts
import type { TungstenController } from '@myoon/tungsten/react'

export async function edit(controller: TungstenController) {
  const { patches } = await controller.patch({
    kind: 'set_value', key: 'name', value: 'Ada'
  })
  const { valid, state } = await controller.validate()
  return { patches, valid, state }
}
```

Inspect patches for processed commands and state.fields for final values and
errors. The client applies worker deltas. Never replay them. Direct patch()
bypasses the React control's edit tracking, so do not rely on it to trigger
autosave. loadValues() replaces the reset baseline. See
[configuration](https://tungsten.myoon.sk/documentation/configuration/index.md)
and [submission](https://tungsten.myoon.sk/documentation/submission/index.md).

Build and test a blank submission, valid input, dependent updates and draft
restore in the browser. Confirm worker and WASM loading. Replace the sample
logger with application persistence and validate again on the server.

## License for this skill

The MIT License below applies only to this SKILL.md file and its contained
examples. Tungsten itself remains available under AGPL-3.0-only or separate
commercial terms.

MIT License

Copyright (c) 2026 Daniel Gablyasz

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
