# Context
This repos has been forked to ensure binary integrity on the `op-fast` released packaged.

## Motivation
The `op-fast` tool manages secret & as such is on the critical path of supply chain attacks.  Hence the need to own the released package & code from a TobogganLabs standpoint.

## Challenge
- Create a new GH action release workflow, that would only keep the github release package production for MacOS ARM and exclude the other artifacts, like homebrew package or other platforms.

## Constraints
- Warn on untrusted external package usage required for the build.
- Warn on any suspicious secret management routines.
- Keep the project up-datable from upstream by working out of new configs instead of replacing/modifying current ones.