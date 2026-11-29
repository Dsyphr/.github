# Governance

Dsyphr is maintained by **Animesh Pathak** (`@animeshpthk`), with design and
testing help from Aarav. The project is an individual effort based in India.

## Decisions

- Day-to-day changes are proposed as pull requests and merged by a maintainer.
- Larger changes (schema, auth, translation model, distribution) start as an
  issue with a short design note.
- Maintainers may close proposals that do not fit the closed-beta scope.
- Security and legal fixes can be shipped ahead of the normal review queue.

## Releases

`main` is always releasable. Releases are cut from `main` with a version tag,
built by the release workflow, and distributed as signed APKs to invited
testers. `main` is protected: pull requests, passing CI and resolved
conversations are required. Force pushes and branch deletion are blocked.

## Moderating contributions

Maintainers follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and may edit, hide or
remove contributions that break it. Repeated or serious violations can lead to a
ban.

## Changing this document

Open a pull request. Governance changes need maintainer approval and a note in the
pull request explaining the reason.
