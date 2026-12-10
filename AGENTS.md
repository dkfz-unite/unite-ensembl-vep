# UNITE repository instructions

Before changing this repository, read the shared UNITE instructions and
relevant project documentation maintained in
[dkfz-unite/.github](https://github.com/dkfz-unite/.github/blob/main/README.md).

1. Prefer the local shared checkout: `../unite-meta/AGENTS.md`, relative to this
   repository root. A sibling `.github/AGENTS.md` or a user-provided path is also
   valid. Resolve its document links relative to that shared checkout.
2. Read the shared `AGENTS.md`, project overview, repository map, and topic
   documents relevant to the task, following the shared README's task index.
3. If no shared checkout is accessible, use the GitHub versions beginning with
   [shared AGENTS.md](https://github.com/dkfz-unite/.github/blob/main/AGENTS.md).
   If those are unavailable too, report the missing context and proceed only
   with what local documentation/code establishes; do not invent shared rules.
4. Read this repository's README and relevant local docs; inspect Git status.
   More specific instructions here supplement the shared guidance.

Keep common rules in `.github`; keep component details in this repository.

## Build

The project targets .NET 11 (`net11.0`). The Dockerfile publishes it
self-contained with the `sdk:11.0` image (`RID` build argument, `linux-x64` or
`linux-arm64`) and copies it onto the `ensemblorg/ensembl-vep` image, so no
ASP.NET runtime image is involved; the VEP image (Ubuntu 22.04) only has to
meet .NET's native requirements. Local builds need the .NET 11 SDK:

```sh
dotnet build Ensembl.Vep.slnx
```
