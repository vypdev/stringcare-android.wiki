Some known limitations:

- Obfuscation fails when there are comments on XML files `<!-- ... -->`
- Compiled **published** libraries (i.e. `jcenter()`) with obfuscated strings won't work properly; the original fingerprint is needed.
